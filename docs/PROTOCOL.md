# Experiment protocol • draft 1

## Before the countdown

Choose the prompt, time rule, allowed aids, quality threshold and rubric before anyone sees the task. Send only the prompt to the competitors. Keep the rubric and example answers out of the model context. Use a fresh conversation. Disable outside tools and paste for the first unaided trials and document any exceptions.

Record the challenge version, language, participant alias, input method, model identifier, quantization, backend version, hardware, sampling settings, seed if supported, reasoning and output limits, warm-up state and any system instructions. Use null for unknowns. Keep identifiers and private endpoints out of public exports.

## Three different races

| Mode | Rule | Main comparison |
| --- | --- | --- |
| Open | Both submit independently. Declare a safety timeout in advance. | Time to a satisfactory answer and final quality |
| Deadline | Freeze both visible answers at the same instant, for example 60 seconds. Ignore later chunks and edits. | Quality at the deadline |
| Rate limited | Specify the unit and where the limit operates. Record the achieved rate. | How the constraint changes results |

Delaying text in the UI only changes when people see it. Label this as paced playback. A true generation limit requires backend support. Record whether it covers reasoning tokens. Never infer a generation cap from the speed of a scrolling display.

## Clock and measurements

Use one coordinator clock. Start at the scheduled reveal. Record prompt display and request dispatch separately so start skew is visible. Include prompt processing and waiting in total time. Flag a stalled UI, disconnect or interrupted run. Preserve incomplete runs separately from successful ones.

| Measurement | Definition |
| --- | --- |
| First visible response | First non-whitespace answer text observed on that side |
| First correct claim | Earliest replay point where a reviewer can identify a complete correct claim for a specific rubric item |
| Retained claim | Earliest point from which that claim remains supported through submission |
| Completion | Time from zero to submission or stream completion. Report deadline, failure and cancellation separately. |
| Visible throughput | Final whitespace-separated words divided by elapsed minutes for English prose. Show raw counts too. |
| Typing-test WPM | Final character count including spaces divided by five, divided by elapsed minutes. Declare the character-counting convention. |
| Model throughput | Use provider token counts and the provider's stated timing interval. Keep reasoning, visible and total counts separate where available. |

A stream chunk can contain many tokens. The rough conversion of 72.49 tokens/s to 3,262 English words/min assumes 0.75 words per token. Count the actual answer for a race. Never score a silent interval as evidence of a particular thought.

## Review

1. Strip identifying metadata and randomize A/B. Preserve the wording and formatting. Have an independent reviewer score each criterion 0 or 1. A self-review is unblinded. Record it as such.
2. Lock the scores, then review the timeline for first and retained claims. Mark missing claims as null. Record disagreements and evidence alongside the recording.
3. For the starter set, require all three points for a satisfactory answer. Report ties, failures and timeouts. Avoid rewarding extra words.
4. For repeated trials, use fresh matched prompts, randomize order and report sample size, median times and pass rates. Keep practice runs separate. A single race describes one encounter.
