---
name: speech-to-text-transcript-cleanup
description: Clean speech-to-text transcripts with speaker labels, punctuation restoration, and domain vocabulary correction.
---

# Speech To Text Transcript Cleanup

Clean speech-to-text transcripts with speaker labels, punctuation restoration, and domain vocabulary correction.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- Meeting or interview transcripts are unreadable
- Names and terms are mangled
- Quotes need accuracy

## Workflow
1. **Keep raw transcript.** Preserve original ASR output and timestamps; cleanup is a derived layer.
   - Note the inputs and assumptions used here before moving on.
2. **Add speaker diarization.** Label speakers, verify turns at overlaps and quiet speakers.
   - Save the evidence for this step where a reviewer can find it.
3. **Restore punctuation/casing.** Sentence breaks by prosody/model; check numbers, dates, currency formatting.
   - If this step fails, stop and fix it rather than working around it.
4. **Fix domain vocabulary.** Custom dictionary of names, products, acronyms; search common mishearings.
   - Compare the output against the previous step for unexplained jumps.
5. **Flag low-confidence spans.** Mark uncertain words with timestamps for audio spot-checks instead of guessing.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Choose cleanup level.** Verbatim for legal/research, readable for summaries; state which was produced.
   - Flag anything surprising here instead of smoothing it over.
7. **Verify quotes.** Any quoted passage checked against audio before publication.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] Quotes verified against audio.
- [ ] Speakers labelled and checked at overlaps.
- [ ] Names/terms use domain dictionary.
- [ ] Uncertain spans flagged, not invented.

## Pitfalls
- Silently smoothing meaning-changing errors.
- Removing filler in verbatim-required contexts.
- Guessing inaudible words.
- Publishing names never verified.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.
