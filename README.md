# Flux

Flux is a planned serving engine for live video. The goal is to let one GPU watch more camera streams with a vision-language model: a model that looks at video frames and answers questions about them in text.

**Status: planning. There is no code to install or run yet, and nothing has been benchmarked.**

## The problem

A warehouse has 50 cameras, and you want a model to tell you when someone falls. Every few seconds, the model must look at the newest video from every camera.

One GPU struggles to keep up. It processes much of the same video again and again, its memory fills with saved state for each camera, and all the cameras compete for it. In [one study](https://arxiv.org/html/2604.06036v4), setups with one or two GPUs kept up with only 2 or 3 streams when they did not reuse earlier work.

## The idea

Think of a restaurant kitchen. The GPU is the chef, and the cameras are tables that never stop ordering. Flux would be the manager who decides:

- which camera gets the GPU next
- which one can wait, because nothing has changed
- what stays in GPU memory, and what moves to cheaper storage
- when to say "we are full" instead of being late for everyone

Flux would use existing models and build on an existing model server.

## What comes next

The first step is a test, not a product: can smarter scheduling serve clearly more streams than a well-tuned existing server? If not, the project stops or changes direction.

[PROJECT.md](PROJECT.md) has the full brief, the test and the open questions. [AGENTS.md](AGENTS.md) has the working rules for AI agents.
