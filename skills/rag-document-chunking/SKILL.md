---
name: rag-document-chunking
description: Split documents for retrieval so answers cite the right passage.
---

# RAG Document Chunking

Split documents for retrieval so answers cite the right passage.

Use this skill to do the work carefully, show your evidence, and keep a human accountable for the final call. Disclose AI assistance where your audience or policy expects it, and never present generated or estimated material as verified fact.

## When to use

- A chatbot answers from documents but cites wrong sections
- Long PDFs retrieve poorly
- Tables and headings break naive splitting

## Workflow

1. Clean documents first: remove headers, footers, duplicated boilerplate
2. Chunk by structure (headings, sections) before fixed sizes
3. Keep overlap modest; too much duplicates and confuses ranking
4. Preserve metadata: title, section, page, date, permissions
5. Treat tables as units with their headers attached
6. Evaluate retrieval with real questions and known answer passages
7. Tune chunk size by measured recall, not folklore

## Quality checks

- [ ] Every chunk traces to a source location for citation
- [ ] Access-controlled documents stay access-controlled in retrieval
- [ ] Recall on a question set is measured before launch
- [ ] Stale document versions are replaced, not accumulated

## Pitfalls

- Chunking mid-sentence across unrelated topics
- Embedding documents users have no right to see
- No evaluation set, only vibes
- Citations pointing to chunks that do not support the claim

## Ethics and disclosure

- Use only data you have the right to use; minimise personal data and keep it in approved systems.
- State methods, limits, and uncertainty plainly so others can challenge the result.
- Do not use this workflow to deceive customers, patients, students, or colleagues.
- Keep a human owner who can explain, correct, or stop the output.
