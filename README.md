# Human vs LLM

**Same prompt. Same clock. Two answers you can rewind.**

What happens if a human finds the bug in ten seconds, but the model finishes writing the explanation first? This project aims to let you replay that race, inspect revisions and compare the answers without knowing who wrote them.

**Status** • Design and example data. No runnable app yet.

## Start here

- [GENESIS.md](GENESIS.md) describes the first race and what to build first.
- [Experiment protocol](docs/PROTOCOL.md) defines timing, scoring and the different ways to race.
- [Starter challenges](examples/challenges.json) contains three prompts with separate scoring criteria. Treat these public examples as practice.
- [Replay format](docs/REPLAY.md) explains how to reconstruct the [synthetic race](examples/race.jsonl).

## A round in miniature

A counter starts at zero and increases by two after each click. What should the display show after three clicks?

| Time | Human editor | Model answer |
| --- | --- | --- |
| 0.0 s | Empty | Empty |
| 1.0 s | Empty | 6 |
| 2.5 s | 7 | 6 because 3 × 2 = 6. |
| 3.0 s | 6 | 6 because 3 × 2 = 6. |
| 5.0 s | 6. Three pairs. | 6 because 3 × 2 = 6. |

These are snapshots from the fixture. The timings are invented to test replay. The correction at three seconds is exactly the kind of detail that disappears if we only save final answers.
