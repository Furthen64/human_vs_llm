# Replay format • draft 1

Use UTF-8 JSON Lines. Each line contains one event. The file is append-only. Save reviewer scores separately so a second review cannot change the race.

## Common fields

- `seq` is an integer starting at zero and increasing by one. It breaks timestamp ties.
- `ms` is integer milliseconds since the coordinator's start signal. Values never decrease. Stamp events when observed, before disk writes.
- `side` is `race`, `human` or `model`.
- `type` selects the payload below.

| Type | Side | Payload and effect |
| --- | --- | --- |
| start | race | First event at zero. Include version 1, prompt, challenge ID, mode and settings. Initialize two empty strings. |
| reveal | human | Prompt displayed. |
| dispatch | model | Request handed to the client. |
| edit | human | Replace the whole editor state with `text`. Capture each committed input change including deletion, replacement and undo. |
| chunk | model | Append the visible `text` delta exactly as received. Preserve whitespace. |
| finish | human or model | Freeze that side. Use status submitted, complete, deadline, cancelled or error. Optional usage contains provider counts. |

A full editor snapshot simplifies Unicode and cursor edits for short answers. It shows text changes but cannot recover individual physical keys. Never record input outside the response editor. Store only visible model text and optional reported usage totals.

## Playback contract

Apply events in sequence through and including the playhead time. Rebuild from the beginning when seeking backward. Do not interpolate a chunk into invented keystrokes. Finish events leave the visible text intact. Reject an unknown version, invalid payload, duplicate start, sequence gap, decreasing timestamp or event after that side finishes. If the file ends before both sides finish, flag it as incomplete and allow replay of the valid prefix.

## Fixture checks

In [race.jsonl](../examples/race.jsonl), at 999 ms both answers are empty. At 1,000 ms the model shows only `6`. At 2,500 ms the human shows `7`. At 3,000 ms that becomes `6`. Both sides finish by 5,000 ms. Seeking back to 2,500 ms restores the typo even after both submissions.
