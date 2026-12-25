# Design principles

How Flux should behave when goals conflict. Use these to choose between options that both work. If a principle is wrong for a case, say so and log the change.

**Status: starting draft.** Nothing here has been tested. Review it in the phase 1 design talk.

Example used below: a warehouse with 50 cameras and the question "did someone fall in aisle 3?"

1. **Say "full" instead of answering everyone late.** If one GPU can serve 10 cameras on time, refuse the 11th and report it. *Why:* a fall alert that comes a minute late is of little use, and 11 late cameras are worse than 10 good ones.
2. **The deadline decides what runs next, not arrival order.** *Why:* the oldest request is not always the most urgent one.
3. **Never skip work silently.** Count every skipped frame and dropped window, and report them per stream. *Why:* skipping makes any system look fast, and it can miss the fall.
4. **One stream cannot hurt the others.** A camera that sends too much, disconnects or sends broken video affects only itself. *Why:* the other 49 cameras still matter.
5. **Saved state can always be rebuilt.** Treat a stream's state in GPU memory as a cache, so it is safe to drop. *Why:* memory will run out, and recovery is simpler when nothing in the cache is the only copy.
6. **Measure before adding a part.** Each new part (memory tiers, more GPUs) must fix a limit that a measurement showed. *Why:* a part added on a guess costs time and hides the real limit.

The matching rules for code are in `AGENTS.md`. The product scope is in `PROJECT.md`.
