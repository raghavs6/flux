# Flux

**One sentence:** a planned serving engine that lets one GPU watch more live video streams, by choosing which stream runs next and what to keep in GPU memory.

**Status (December 2026):** direction chosen, nothing built or measured. All numbers below come from other people's work. Agent rules are in `AGENTS.md`.

## Problem

A warehouse has 50 cameras. You want a model to watch them all and tell you "someone fell in aisle 3". A vision-language model (VLM) can do this: it takes video frames and a question, and answers in text. Every few seconds it looks at the latest stretch of video, called a window.

Live video is harder to serve than normal requests. A stream never ends, every window has a deadline, and each stream holds GPU memory while it waits. Three things go wrong:

- **Repeated work.** If the model checks the last 40 seconds every 8 seconds, 32 of those seconds are video it has already seen.
- **Limited memory.** The model's saved state for each stream (its KV cache) fills the GPU as streams are added.
- **Missed deadlines.** All streams compete for one GPU, and an alert that comes a minute late is of little use.

The [CodecSight paper](https://arxiv.org/html/2604.06036v4) measured this. With 40-second windows that move 8 seconds at a time, about 80% of the visual tokens (the pieces an image is split into for the model) were already in the previous window. Without reuse, its three test setups kept up with only 2 or 3 streams. With the paper's method they reached 6 to 10. Two setups used one GPU and one used two.

## Who it could be for

Teams that run vision-language models on live cameras: safety monitoring, traffic, sports, robots. This is a guess. We have not talked to any users yet.

## What exists, and what looks open

| Part | What exists | What looks open |
| --- | --- | --- |
| Decoding video | Hardware decoding in existing servers | Little. Reuse it. |
| Reuse within one stream | [CodecSight](https://arxiv.org/html/2604.06036v4), [Spool](https://arxiv.org/html/2611.23228) | A maintained open implementation |
| Long sessions | vLLM [proposal](https://github.com/vllm-project/vllm/issues/51948) and [draft code](https://github.com/vllm-project/vllm/pull/53879), as seen in September 2026 | A published benchmark with many sessions |
| **Many streams on one GPU** | [NVIDIA's reference system](https://docs.nvidia.com/vss/latest/performance-rt-vlm.html) reports 33 captioning or 51 alerting streams on an H100, with its own model and settings | Which stream runs next, which can skip frames, and which to refuse when full |
| **State beyond GPU memory** | Active work for text-only models | When to keep a stream's state, move it to CPU memory or disk, or compute it again |

The bold rows are our focus. "Open" means one round of research found no solution, not that none exists. The stream counts use different models and hardware, so they cannot be compared with each other.

## Scope

**In, to start:** one GPU, many streams, existing open models, scheduling across streams, and a benchmark that shows whether it helps.

**Out, for now:** training models, new video decoders, a new model server from scratch, many GPUs, and a camera management product or dashboard.

## How it could grow

Each step starts only if the one before it shows a real gain.

1. **One GPU.** A benchmark, and a scheduler that knows each stream's deadline.
2. **Memory tiers.** Move the state of paused or low-priority streams between GPU memory, CPU memory and disk.
3. **Many GPUs.** Place and move streams, and scale decoding, vision and language work separately.
4. **Shared video engine.** Use the same reuse for video search and captioning.

## First test (proposed, not started)

**Question:** does scheduling across streams let one GPU serve clearly more live video than a well-tuned existing server?

1. Replay public videos as live streams into an open model on one rented GPU.
2. Add streams until answers miss their deadline. Record the time spent in decoding, vision and language work, and the GPU memory used.
3. Repeat with the best existing setup we can tune.
4. Add a simple policy: serve the closest deadline first, and skip unchanged frames when overloaded. Check answer quality too.
5. Ask three to five people who run live video models what limits them.

**Continue if** the simple policy serves at least 1.3 times more streams than the best existing setup at similar answer quality, and at least two of those people describe this problem. The 1.3 is our own proposed line, not a standard.

**Stop or change direction if** tuning alone closes the gap, one stage leaves nothing to schedule, or vLLM's work already covers it.

## Open questions

1. Which model, server and GPU type for the first test? GPU time comes from Modal, and the plan is to stay inside its free monthly credit ($30 as of December 2026).
2. What deadline is realistic, and how do we score answer quality?
3. Which language? This depends on how much must live inside the model server.
4. How far has vLLM's session work moved since September 2026?
5. Which open-source license?

## Background

This project began as FluxIO, an idea for a data loader that feeds recorded video to training jobs. Research in December 2026 found that well-configured loaders already kept the GPU busy in most cases it looked at, so the direction changed to live video serving. The training loader is no longer the plan.
