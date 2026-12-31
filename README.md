# qwen3-cpuInfer

Running Qwen3-0.6B on a CPU with a small C++ engine, written from scratch.

This is a learning build. It follows [How AI Inference Works, part 1](https://youtu.be/ASsL_czEuLA) by Rivaan Ranawat
([his code](https://github.com/RivaanRanawat/cpuinfer)).

## Goal
Understand every step from a model file on disk to the next word on the screen.

## Done when
- Every Level 1 skill is done (the list is in `docs/notes.md`).
- The engine's output matches a trusted reference.

Due: 31 Jan 2027.

Not in this repo: KV cache, SIMD and threads. Part 1 of the video stops before them.

## Folders
| Folder | What goes in it |
|---|---|
| `include/cpuinfer/` | Header files (`.hpp`): what each part offers |
| `src/` | Source files (`.cpp`): the code that does the work |
| `cmake/` | CMake helper files that download libraries |
| `tests/` | Small checks for each part |
| `bench/` | Programs that measure the CPU and memory |
| `analysis/` | Python scripts, with their own uv environment |
| `results/` | Measured numbers |
| `docs/notes.md` | Notes for each video section |
| `models/` | Model files, only on this machine (git ignores them) |
