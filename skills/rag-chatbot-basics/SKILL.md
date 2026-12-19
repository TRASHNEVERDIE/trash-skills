---
name: rag-chatbot-basics
description: Build a retrieval-augmented chatbot that answers from your documents with citations.
---

# RAG Chatbot Basics

## When to use

- Answering questions from manuals, help centres, or internal docs.
- Grounding an LLM in private or frequently updated content.
- Reducing hallucinations by retrieving sources before generating.
- Adding citations so users can verify answers.
- Evaluating retrieval and answer quality separately.

## Workflow

1. Collect source documents and record metadata for each chunk: title, URL or file, section, and last-updated date.
2. Split documents into chunks of roughly 300–800 tokens with small overlap, respecting headings and paragraph boundaries.
3. Embed chunks with an embedding model and store vectors plus metadata in a vector database (pgvector, Qdrant, Chroma, or similar).
4. At query time, embed the question, retrieve the top-k most similar chunks, and optionally rerank or filter by metadata/permissions.
5. Enforce access control during retrieval: a user must only receive chunks from documents they are allowed to see.
6. Build the prompt with retrieved chunks as clearly delimited context and instruct the model to answer only from that context, citing sources.
7. If retrieval scores are low or context is empty, say you do not know and offer a fallback (search link, human support) instead of guessing.
8. Return citations (document title + link/section) alongside the answer in the UI.
9. Evaluate with a set of real questions: check whether the right chunks were retrieved and whether answers are faithful to them.
10. Re-index on document changes with a scheduled or triggered pipeline; delete stale chunks when sources are removed.

```python
import os
from openai import OpenAI

client = OpenAI(api_key=os.environ["OPENAI_API_KEY"])

def answer(question: str, retriever) -> dict:
    chunks = retriever.search(question, top_k=5)
    if not chunks or chunks[0].score < 0.35:
        return {"answer": "I don't have information about that.",
                "sources": []}

    context = "\n\n".join(
        f"[{i + 1}] {c.title}\n{c.text}" for i, c in enumerate(chunks)
    )
    response = client.chat.completions.create(
        model="gpt-4o-mini",
        temperature=0,
        messages=[
            {"role": "system", "content":
             "Answer using only the context below. "
             "Cite sources like [1]. If the context does not "
             "contain the answer, say so."},
            {"role": "user", "content":
             f"Context:\n{context}\n\nQuestion: {question}"},
        ],
    )
    return {
        "answer": response.choices[0].message.content,
        "sources": [{"title": c.title, "url": c.url} for c in chunks],
    }
```

## Quality checks

- [ ] Answers cite sources that actually support the claims made.
- [ ] "I don't know" is returned when retrieval finds nothing relevant.
- [ ] Permission filtering happens in retrieval, not just in the UI.
- [ ] Eval questions measure retrieval recall and answer faithfulness.
- [ ] Index is refreshed when documents change; stale chunks are removed.
- [ ] API keys are server-side environment variables only.

## Pitfalls

- Chunking mid-sentence or so large that relevant text is diluted.
- Retrieving too many chunks, burying the answer and inflating cost.
- Letting the model answer from memory when context is missing.
- Ignoring permissions, leaking restricted documents through answers.
- Evaluating only final answers, never whether retrieval found the right text.
- Indexing once and never updating as documents change.
