# What we built

Pulsar 1.3.1 is Splash 1.7.6's engine with GPU changes: 1.3.1 adds more GPU kernel and drafting changes on top of
1.3.0's four below. Compared with Splash 1.7.6, the engine's `runtime/` folder has **84 files changed, 24,999 lines
added and 883 removed** (1.3.0: 20 files, 590 lines added, 166 removed).

- The model weights, the draft models and the rule that the full model checks every token stay the same.
- Each change gives the same output bits as Splash 1.7.6's path. On Qwen4-35B-A3B the engine wrote the same tokens with
  1.3.0's four on and all four off, at every one of 288 steps, in chat and in code.

## Pulsar 1.3.1 in a coding agent

Replaying an OpenCode session with Qwen4-35B-A3B (the agent's 5 requests with tools, 4 passes a run, back to back on
an M5 Max, 2026-12-05), Pulsar 1.3.1 is **1.11×** as fast as Splash 1.7.6 per request (95% range 1.07–1.16×).
Per request: [BENCHMARKS.md](BENCHMARKS.md#pulsar-131-vs-splash-176-qwen4-35b-a3b-in-a-coding-agent).

## How the engine writes an answer

The engine writes an answer in steps. A token is a word or part of a word.

1. A small draft model guesses the next few tokens. Guesses can also come straight from your prompt, when the answer
   repeats it.
2. The full model checks all the guesses at once and keeps the ones it agrees with.
3. The CPU hands this work to the GPU as GPU jobs (kernels: small programs that run on the GPU).

Speed is in tok/s: tokens written per second. Every gain below was measured on an M5 Max (40-core GPU) with the engine
running each step twice, change on and change off, in turns
(see [BENCHMARKS.md](BENCHMARKS.md#pulsar-130-vs-splash-176-qwen4-35b-a3b)).

## 1.3.0's four together, Qwen4-35B-A3B

| Prompt | Splash 1.7.6 | Pulsar 1.3.0 | Pulsar is |
|---|---:|---:|---:|
| Chat | 197 tok/s | 205 tok/s | **1.04×** |
| Code | 283 tok/s | 290 tok/s | **1.03×** |

On Qwen3.8-27B they take 1.5% off each decode step.

## 1.3.0's four changes

1. **Qwen4's mixes run inside the next kernels** (`SPLASH_Q4_FOLD`). Qwen4-35B-A3B adds up its experts' outputs and
   mixes its four hyper-connection streams twice a layer. Those sums now run inside the neighbouring kernels (the
   expert combine and the next norm) instead of as GPU jobs of their own: 80 fewer GPU jobs a forward pass.
2. **GDN heads in four parts** (`SPLASH_GDN_PARTS`). The linear-attention (GDN) layers keep a running state instead of
   looking back at every token. For one request, each value head's state update now runs over four GPU threadgroups,
   a quarter of the state each: 0.19 to 0.33 ms saved a step on Qwen4-35B-A3B.
3. **Expert inputs straight into the multiply** (`SPLASH_COOP_RHS_MOE`). In MoE models with MLX 4-bit experts, the
   expert kernels' 8- and 16-row passes read their inputs straight into the matrix multiply, with no copy through
   threadgroup memory and no wait for it: 0.20 ms saved a step on Qwen4-35B-A3B.
4. **Wide norms staged** (`SPLASH_STAGED_NORM_WIDE`). bf16 RMS norms of decode rows up to 5,120 wide (Qwen3.8-27B's
   width) stage their row in GPU threadgroup memory.

## Earlier versions

Pulsar 1.0 to 1.2 ran on Splash 1.3.0 to 1.6.0 with other parts: prompt lookup with wide checks, drafting ahead, a
smaller draft vocabulary and more
([WHATS-INSIDE.md at v1.2.2](https://github.com/loopai-hq/pulsar/blob/v1.2.2/docs/WHATS-INSIDE.md)).
Splash 1.7 brought its own prompt lookup and draft trees, which kept more tokens a step than Pulsar 1.2.2 in our tests
([BENCHMARKS.md](BENCHMARKS.md#pulsar-122-vs-splash-176-the-engine-under-pulsar-130)), so 1.3.0 uses Splash's.

## Switches

Every change above has a switch. [SWITCHES.md](SWITCHES.md) lists them, with their defaults.
