# Genesis • Human vs LLM

A fast typist reaches 91 WPM. A local model reports 72 tokens per second. Give both the same bug report. Who spots the cause first? Who explains it clearly enough for somebody else to fix it?

The interesting part of the race might be a sentence the human deletes halfway through. It might be the model reaching the right diagnosis early, then adding a wrong recommendation. Keep the sequence of events so a reviewer can see both happen.

## The first playable race

1. Choose a challenge and a model. Check connectivity with a separate throwaway prompt. Record whether the model was warmed up. Keep the actual challenge hidden from both sides.
2. Show the participant what will be recorded, including deleted text. Start a three-second countdown after they agree.
3. At zero, reveal the prompt, focus the editor and dispatch the model request. Record each action separately on one monotonic clock. Include reading, prompt processing and any reasoning in elapsed time.
4. Give the human a plain text editor and a Submit button. Hide the opponent's text, progress and finish status until both sides finish. A fast model should never pressure a human into submitting.
5. Freeze each answer independently. Show anonymized plain text answers in randomized order to a separate reviewer. Save scores before revealing identities or timing.
6. Replay both answers side by side. At any point, pause, scrub backward or step one event at a time. Show the actual edits and arriving text, including long silences. Let the reviewer mark when each scoring criterion first appeared.

## What counts as winning?

Report quality and elapsed time separately. For a diagnostic challenge, compare the earliest correct statement that survives to submission, then check whether the final advice is useful. A wrong answer delivered instantly is still wrong. If neither answer meets the rubric, record that outcome.

A timestamp can establish when a claim appeared on screen. It cannot tell us when someone first understood the problem. A model's first visible word can also arrive well after computation begins.

## Build in this order

| Milestone | Demonstration |
| --- | --- |
| 1. Replay | Load the [sample recording](examples/race.jsonl). Seek to 2.5 seconds and see the human's typo. Seek to 3 seconds and see the correction. Rewind and repeat. |
| 2. Local race | Run a countdown, record editor changes and a scripted opponent, then reload the saved race offline. The final answers must match exactly. |
| 3. Live opponent | Stream from a configurable OpenAI-compatible chat endpoint such as llama-server. Preserve arrival times. Handle cancellation, partial streams and disconnects. |
| 4. Review | Score anonymous answers against a prewritten rubric, reveal the identities and export the results alongside the original recording. |
| 5. Experiments | Add fixed deadlines, controlled generation rates and repeated trials with fresh prompts. |

Start with one local application, one human and one endpoint. Keep the recorder independent of the UI so the same format can later support human vs human, model vs model and external analysis tools. Language, UI framework and storage engine are open decisions.

## First implementation task

Build the replay reader and a minimal two-pane viewer. It should work without a GPU, network, model or API key. Derive both panes from the same playhead. Test the fixture at every event boundary, including jumping straight to the end and back to zero. Reject malformed or out-of-order events with a line number. Keep source recordings immutable.

## Data boundaries

Record only the race editor while the round is active. Never install a global keyboard hook. Stop recording immediately on submission or cancellation. Keep recordings local by default and provide review and deletion before sharing. A recording can contain sensitive text even when the final answer looks clean. Never write credentials, authorization headers or raw provider payloads to a recording.

## Questions worth revisiting

- Does the first correct explanation survive revision?
- How often does more writing lower the final score?
- When a model spends longer before replying, does the answer improve?
- How does a deadline change the number of correct claims per answer?
- Would the result change if the human could dictate instead of type?

See the [experiment protocol](docs/PROTOCOL.md) and [recording format](docs/REPLAY.md) for what to measure.
