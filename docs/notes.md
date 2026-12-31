# Notes: How AI Inference Works, part 1

One heading per video section, in my own words. "Covers" lists the matching Level 1 skills.
Tick the real boxes in HQ: `kb/skills/inference.md`.

## 1. What an LLM does
Covers 1.1: inference vs training · logits, softmax, probabilities · the generation loop · prefill vs decode · TTFT vs TPOT

## 2. Setup, model download and CMake
Covers 1.11: CMake basics
Files: `CMakeLists.txt`, `cmake/`

## 3. Bits, floats and the GGUF file by hand
Covers 1.2: bits, bytes, hex · integer types · endianness · float32 layout · why 16777216 + 1 does not change · FP16 vs BF16 · model size
Covers 1.4: GGUF layout · safetensors vs GGUF · tensor shape, row-major order, strides
Covers 1.3: alignment

## 4. mmap and the GGUF reader
Covers 1.3: virtual memory and pages · `mmap`, lazy loading, page faults
Covers 1.4: read the model settings · find a tensor by name
Files: `mapped_bytes.hpp`, `gguf.hpp`, `gguf.cpp`

## 5. Tokenizer
Covers 1.5: UTF-8 · BPE · vocabulary, token IDs, special tokens · encode and decode
Covers 1.3: stack vs heap
Files: `tokenizer.hpp`, `tokenizer.cpp`

## 6. Transformer ideas
Covers 1.6: embedding · RMSNorm · linear layer and FLOPs · Q, K, V and heads · attention and √d · causal mask · softmax · RoPE · GQA · QK-norm · residual connections · SwiGLU · LM head and tied embeddings · counting parameters

## 7. Engine code
Covers 1.6: the same ideas, now built
Covers 1.7: greedy decoding
Covers 1.9: profiler
Files: `model`, `backend.hpp`, `backend_scalar.cpp`, `profiler.hpp`, `engine`, `main.cpp`

## 8. Is it correct?
Covers 1.8: compare logits with a reference · why float results differ slightly
Files: `analysis/reference.py`, `analysis/compare.py`

## 9. Why it is slow: CPU and memory
Covers 1.9: ms per token, tokens per second · which operation takes the most time
Covers 1.10: latency vs throughput, dependency chains · L1, L2, RAM · cache lines · memory-bound vs compute-bound
Files: `bench/probe.cpp`

## 10. KV cache design (Level 2 preview)
Ideas only. The code comes in part 2.
Covers 1.10: cache sets and associativity

## Extra: Level 1 skills the video does not seem to cover
- 1.4: PyTorch `.bin` files
- 1.5: chat template
- 1.7: temperature · top-k and top-p · repetition penalty · seeds
- 1.8: unit tests for each operation
- 1.11: sanitizers · godbolt
