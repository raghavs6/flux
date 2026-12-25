# AGENTS.md

Rules for AI agents in this repo. Each rule says why it exists. If a rule is wrong for the task, say so instead of quietly breaking it.

## The project

Flux is a planned serving engine for live video: many camera streams share one GPU, and a vision-language model (a model that reads images and text, and answers in text) watches each one. Flux decides which stream runs next, which can wait, and what stays in GPU memory. The brief is `PROJECT.md`; the design principles are in `docs/DESIGN.md`; every decision and its reasons are in the decision log (below).

**Status: no product code yet.** The workflow below is settled (D-003), but Raghav has not said to start building. Do not write product code, run benchmarks or rent a GPU before Raghav says to start. When that happens, remove this paragraph in the same PR.

## Who you work with

Raghav, a CS student who is strong in distributed systems, Go, Postgres and protocol reasoning (TLA+ work on HBase and CORFU). Raghav builds this to learn, and wants a real bottleneck that can grow into a big project. Explain GPU, model-serving and benchmarking details more than general concurrency.

Write in plain English: short sentences, active voice, a term defined once when it first appears, a small example (the default is a warehouse with 50 cameras and the question "did someone fall in aisle 3?"), and a diagram when more than two parts move. Diagrams are real images (PNG or SVG, rendered and checked by eye), never ASCII art. *Why:* ASCII diagrams are hard to read. In a teaching brief, use an interactive page when movement matters, such as a scheduler you can step through.

## How a phase runs

1. **Say what the phase must prove.** Write down the question, the measurement that answers it, the best existing setup to compare with, the target number (such as "1.3 times more streams on time"), and the result that means "stop". Agree on these before any run. *Why:* the bottleneck is not proven yet, and a limit chosen after the results proves nothing.
2. **Decide up front, together.** Before code, bring every real choice for the phase. For each option, say how it works, then its pros and cons, then your lean. Also show the data shapes and interfaces between parts (file formats, types that cross modules), because those are the costliest to change later. Raghav picks. *Why:* Raghav learns the design by choosing it, and the build then needs no stops.
3. **Build the whole phase on its branch** (`phase-N-name`, from the latest `main`, one writer at a time). Take the baseline measurement first. Commit often and push. *Why:* small commits are easy to read back, and pushed work is not lost.
4. **Fix bugs test-first.** Write a test that fails because of the bug, then fix the cause, not the symptom.
5. **Attack the diff and the numbers once before the PR.** Look for ways to break the code (overload, a stream that drops, running out of GPU memory, cancellation) and for ways the benchmark could be measuring the wrong thing. Keep only findings that a test or a run proves.
6. **One PR per phase,** reviewed by CodeRabbit (`.coderabbit.yaml`). When the PR is ready for review, comment `@coderabbitai review` on it, and again once after each round of fixes. The free plan allows about one review an hour, so push all fixes together. "Review limit reached" means the PR was not reviewed: wait for the reset and ask again. Fix each real finding, and answer the others with a reason. *Why:* CodeRabbit does not start by itself on public repos with fewer than 10 stars. The PR says why, lists the D-numbers, and says how each part was verified. If the stop condition was met, the PR says so plainly.
7. **Write a teaching brief** at the end: how the parts work and why, one diagram at a time, what would break with another choice, with links to the D-entries. *Why:* Raghav learns the design from the brief, not by reading every line. The brief and its images go only in the project files (`/mnt/project-files/phaseN/`), never in the repo. *Why:* it is learning material, not part of the product.

A new choice found while building: make it, log it, and point it out in the brief.

## Checks before a PR

- **Verify with one command.** The first thing phase 1 builds is a `verify` skill (`.claude/skills/verify/SKILL.md`) and the command it runs. The command replays the same recorded streams, then reports how many streams met their deadline, how late the answers were, and the answer quality. It has two modes: a simulated GPU for scheduler logic, and a real GPU for measurements. *Why:* an agent can only fix what it can check, and the same input makes two runs comparable.
- **Work toward the target.** Run `verify`, change one thing, and run it again until the phase reaches its target or its stop condition. Do not change the target after seeing results.
- **Review your own diff.** Run `/code-review medium` during step 5, before the PR is marked ready. *Why:* bugs are cheaper to fix before the PR reviewer sees them.

## Records

- **Log every decision in the decision log**, `DECISIONS.md` in the project files (`/mnt/project-files/DECISIONS.md`), not in the repo. Use the template at its top, and write the entry when the work is done. A decision is any choice between real options (language, model, dependency, scheduling policy, test method, scope cut). Never rewrite an entry; add one that says "Supersedes D-NNN" and change only the old one's status line. *Why:* it is how Raghav looks back and learns.
- **Every commit ends with** `Co-Authored-By: Raghav <206020275+raghavs6@users.noreply.github.com>`.
- If a decision changes a fact in `PROJECT.md` or a rule here, update that file in the same PR.

## Direction (argue in a new D-entry if it is wrong)

**Chosen by Raghav:** live video model serving (D-001).

**Starting assumptions, to confirm in the phase 1 design talk:**

- Use existing open models. Do not train one. *Why:* the problem is running models, not making them.
- Build on an existing server (vLLM or SGLang) and existing video decoders. *Why:* decoding is well covered, and a new server would take the time meant for scheduling.
- Start with one GPU. Add memory tiers, then more GPUs, only when a measurement shows the need.

**GPU access:** Modal, which rents GPUs by the second, on its free Starter plan (D-004). Use it only for real measurements; the budget rule below still applies.

**Not decided:** language, model, server, GPU type, metrics and deadlines. Do not treat any of them as settled.

## Code rules

- New dependencies need a reason, Raghav's OK in the up-front talk, and a D-entry. *Why:* each one is code Raghav has to understand.
- Every queue has a limit. When Flux is full, it refuses or skips work openly and counts it. *Why:* a camera never stops sending, so an unlimited queue makes every answer late.
- Every stream and background task has an owner and a way to stop, and frees its GPU memory when it ends. *Why:* a leak from one stream takes capacity from all the others.
- One bad stream (corrupt video, a disconnect) returns an error for that stream only. *Why:* the other cameras must keep working.
- Ports, timeouts, deadlines, model names and paths are flags or config.
- Simplest code that works. No abstractions for one use, no options nobody asked for. Touch only what the task needs.

## Tests and benchmarks

- Performance claims come from a real model on a real GPU. A fake model is fine for testing scheduler logic, with injected time instead of real sleeps, but never for a speed claim. *Why:* a fake hides the GPU limits we want to study.
- Compare with the best existing setup we can tune, not with default settings. *Why:* beating a badly tuned server proves nothing.
- Report answer quality next to speed. *Why:* skipping frames is always faster, and it can miss the person who fell.
- 5 runs per configuration; report average and range. A difference counts only if the ranges do not overlap.
- Every result names the GPU, model, resolution, frame rate, window, deadline and software versions. *Why:* stream counts from different setups cannot be compared.
- Say who measured a number. Never present a paper's or vendor's figure as ours.
- Use public or synthetic video, and record its source and license. No private camera footage in the repo. *Why:* the repo is public and real footage shows real people.
- Prove claims about tools with a short experiment or a link to their docs. Check the current state of vLLM and SGLang before relying on it. *Why:* both change quickly.
- GPU time costs money. Give the expected cost and get Raghav's OK before renting, and shut the machine down after.

## Where things live

`README.md` (short introduction), `PROJECT.md` (brief), `.coderabbit.yaml` (when the PR reviewer runs and what it skips), the decision log and teaching briefs (project files, not git). `CLAUDE.md` only loads this file.
