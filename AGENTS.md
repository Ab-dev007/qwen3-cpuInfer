# AGENTS.md: qwen3-cpuInfer

Learning build for HQ task I1 (Level 1: how an LLM runs). Follows the CPU inference video, part 1. Due 31 Jan 2027.

## Who does what
- **Abhi writes all the code himself**, following the video. This overrides the "Claude writes code" rule in HQ.
- Claude explains and clears doubts. Do not create or edit code, CMake or test files unless Abhi asks for it.
- Stuck on a bug: help find the cause, explain it simply, and let Abhi make the fix.
- Level 1 only: no KV cache, SIMD or threads here.

## Answering doubts from the video
- Transcript: `transcript/Video_transcript.md` (local only, never commit it or paste long parts into the repo).
- It is one very long line with no timestamps. Never Read it whole. Split it into sentences in a temp folder, then search:
  `perl -pe 's/([.?!]) +(?=[A-Z])/$1\n/g' transcript/Video_transcript.md > <temp>/s.txt`, then `grep -n` and `sed -n`.
- The transcript has speech-to-text mistakes in code and names. Check code against the author's repo:
  https://github.com/RivaanRanawat/cpuinfer (no licence: compare with it, do not copy it in).

## Tools
- C++: Apple clang, CMake, Ninja. The video builds with `cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release`,
  then `cmake --build build`.
- Python: uv only, inside `analysis/`. The video uses pip and `tools/`; here, run from the repo root:

| Video | Here |
|---|---|
| `python3 -m venv .venv`, `activate` | not needed |
| `pip install <package>` | `uv add --project analysis <package>` |
| `python tools/x.py` | `uv run --project analysis python analysis/x.py` |

- Ask Abhi before downloading any model file; state its source and size.

## Learned
-
