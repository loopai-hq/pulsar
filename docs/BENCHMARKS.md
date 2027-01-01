# Benchmarks

Unless otherwise credited, we measured these numbers on our own Macs. The tests use Qwen3.8-27B (4-bit), plus runs with Qwen4-35B-A3B,
Muse Glimmer 1.5, Qwen3.6-35B-A3B and Inkling 2 Mini.

## How to read the numbers

| Term | What it means |
|---|---|
| tok/s | Tokens per second: how fast the answer is written (the decode speed). A token is a word or part of a word. |
| Sampled | The model picks each token at random, weighted by its own probabilities (temperature 1). |
| Greedy | The model always picks its most likely next token. |
| Draft model | A small model that guesses the next few tokens. The full model checks every guess before it keeps it. |
| Context | The most text the model can hold at once: your prompt plus its answer. |

Most M5 Max tests use the same 6 prompts. They cover chat, math, code, a code file, a long agent task and Portuguese.
Some tables call the Portuguese prompt "multilingual". The Splash 1.3.0 tests add 4 more chat prompts and 2
long-context prompts, 12 in all. Where available, a test's fine print, such as seeds and builds, is in its "Details" fold. A 95%
confidence interval, written [low, high], is the range the true average falls in, with 95% confidence.

## M5 Max (40-core GPU, 128 GB)

### Pulsar 1.6.0, Pulsar 1.5.0 and Splash 1.9.2

Pulsar 1.6.3 is a release of fixes, and no speed change is claimed for it: the numbers on this page are of the versions named beside
them. On Qwen3.6, a step took about 2 percent longer than in 1.6.2 with one request at a time in our measurements; with more requests the difference was too small to tell from chance. Pulsar 1.6.2 has 1.6.1's GPU code and the same speed settings; we did not time it again. Pulsar 1.6.1 is the same engine as 1.6.0, with its GPU code built by another version of Apple's compiler. Both versions ran in turns on 27 December
2026, 48 texts at 1, 2, 4 and 8 requests at once. Against 1.6.0, Qwen4-35B-A3B writes 1.03, 1.03, 1.02 and 1.00× as fast and reads 8K tokens
1.00× as fast, each within 1 to 3%. Muse Glimmer 1.5 writes 0.99, 0.99, 0.98 and 1.00× as fast and reads 1.10× as fast.

MacBook Pro with M5 Max (40 cores, 128 GB), 26 and 27 December 2026, engine build `src-30b302cbaa82a7e86ff5eb8b5d4c7b827a30914e8f50812cf6e386f58a2e1f2e`. The same model files, each program with
its default settings, `--max-concurrent-requests 8` (the default is 4) and no disk cache. Measured with Splash's own tool,
`dev/benchmarks/speed.py` of 1.9.2: 16 coding prompts, greedy, up to 1,024 tokens an answer, and an 8K-token prompt to
read. Averages of two starts each, in tok/s. For 2 and more requests the number counts all of them together, reading
included.

**Qwen4-35B-A3B**, MLX 4-bit, thinking off:

| | Pulsar 1.5.0 | Pulsar 1.6.0 | Against 1.5.0 | Splash 1.9.2 |
|---|---:|---:|---:|---:|
| 1 request | 497 | 473 | 0.95× | 437 |
| 2 requests | 569 | 614 | 1.08× | 589 |
| 4 requests | 730 | 786 | 1.08× | 762 |
| 8 requests | 831 | 999 | 1.20× | 935 |
| Reading 8K tokens | 4,222 | 6,044 | 1.43× | 8,241 |

With 8 requests at once we ran the same test three more times on 27 December, while other programs were busy on the Mac: 866, 877, 890
tok/s with Pulsar 1.6.0, 907, 925, 872 with Splash 1.9.2 and 742, 705, 621 with Pulsar 1.5.0. Every run asks the prompts behind
a tag of its own, so the answers differ, and with them how many guesses fit. Averages of all five runs: 926 for Pulsar 1.6.0, 915
for Splash 1.9.2, which is about level, and 746 for Pulsar 1.5.0.

**Muse Glimmer 1.5**, Meta's INT4 files with Meta's INT4 draft, reasoning effort low:

| | Pulsar 1.5.0 | Pulsar 1.6.0 | Against 1.5.0 | Splash 1.9.2 |
|---|---:|---:|---:|---:|
| 1 request | 247 | 222 | 0.90× | 227 |
| 2 requests | 216 | 230 | 1.07× | 231 |
| 4 requests | 260 | 354 | 1.36× | 328 |
| 8 requests | 258 | 407 | 1.58× | 424 |
| Reading 8K tokens | 761 | 1,391 | 1.83× | 1,441 |

**The other models**, Pulsar 1.5.0, Pulsar 1.6.0 and the ratio, averages of two starts each:

| | Qwen3.8-27B | Qwen3.6-35B-A3B | Inkling 2 Mini |
|---|---:|---:|---:|
| 1 request | 234, 237, 1.01× | 703, 689, 0.98× | 183, 197, 1.08× |
| 2 requests | 281, 300, 1.07× | 760, 807, 1.06× | 236, 254, 1.08× |
| 4 requests | 357, 384, 1.08× | 915, 1,013, 1.11× | 312, 354, 1.13× |
| 8 requests | 338, 383, 1.13× | 988, 1,106, 1.12× | 382, 458, 1.20× |
| Reading 8K tokens | 1,279, 1,598, 1.25× | 7,281, 10,182, 1.40× | 2,056, 2,902, 1.41× |

**Qwen4-35B-A3B by kind of text**

130 texts, one at a time at temperature 0, up to 180 tokens an answer, in turns, 26 December 2026. The last two rows are
four chats at once, two of them at temperature 0 and two at temperature 1. The numbers are tok/s of one answer:

| Kind | Texts | 1.5.0, table on the SSD | 1.6.0, table on the SSD | 1.5.0, table in memory | 1.6.0, table in memory |
|---|---:|---:|---:|---:|---:|
| Chat | 81 | 277 | 284 | 302 | 288 |
| Code | 18 | 306 | 310 | 325 | 317 |
| Edits of a given text | 12 | 316 | 332 | 350 | 342 |
| Tool calls | 19 | 386 | 396 | 397 | 393 |
| Four chats at once, temperature 0, each | 24 | 141 | 158 | 154 | 160 |
| Four chats at once, temperature 1, each | 24 | 144 | 153 | 154 | 155 |

Qwen4 looks words up in a table of 11.5 GB on the SSD. After its start, 1.6.0 has macOS load the table into free memory,
which 1.5.0 does not do. The columns name where the table was before the start:
six starts of each version with none of it in memory, and two with all of it in memory.
1.5.0 has it in memory only right after its very first start. At every later start it reads the table from the SSD.

**Muse Glimmer 1.5 by kind of text**

93 texts, one at a time at temperature 0, reasoning effort low, up to 180 tokens an answer, two starts of each version in turns,
27 December 2026, tok/s:

| Kind | Texts | 1.5.0 | 1.6.0 |
|---|---:|---:|---:|
| Chat | 59 | 92 | 96 |
| Code | 12 | 97 | 99 |
| Edits of a given text | 4 | 111 | 104 |
| Tool calls | 18 | 181 | 174 |

**Many different requests at once**

Qwen4-35B-A3B with Pulsar 1.6.0 and `--max-concurrent-requests 64`, 27 December 2026: 128 different requests (32 chats, 34 code,
29 edits, 33 tool calls), greedy, up to 440 tokens an answer, thinking off, averages of two starts. The total counts every token
written, over the whole time, reading and waiting included:

| Requests at once | Tok/s in total | Tok/s of one answer | First token |
|---|---:|---:|---:|
| 16 | 689 | 68 | 0.15 s |
| 32 | 769 | 41 | 0.26 s |
| 64 | 822 | 23 | 0.92 s |

**With the memory of a 24 GB Mac**

Qwen4-35B-A3B with Pulsar 1.6.0 on the same M5 Max, but with `--max-memory 16G`, about what macOS gives the GPU on a 24 GB Mac.
The parts that do not fit are read from the SSD, and the context is 65,521 tokens. One start, 27 December 2026, the same coding
prompts: 302 tok/s with 1 request, 379, 465 and 475 in total with 2, 4 and 8. A Mac with 24 GB has a smaller GPU than an M5 Max.

#### Qwen4's guessing model: Prexon's against Inco's

Pulsar downloads Prexon's draft model for Qwen4-35B-A3B, Splash downloads Inco's. Both on the engine of Splash 1.9.2 with
the same settings, in turns, on 104 texts at 1, 2, 4 and 8 requests at once (26 December 2026). The number is the speed of
a request with Prexon's against Inco's, and its standard error:

| Kind | Texts | Prexon's against Inco's |
|---|---:|---:|
| Chat | 41 | 1.01× ± 0.01 |
| Code | 18 | 1.04× ± 0.01 |
| Edits of a given text | 12 | 1.05× ± 0.02 |
| Tool calls | 33 | 1.12× ± 0.02 |
| All | 104 | **1.06× ± 0.01** |

#### 16 or 8 bits while Qwen4 reads

Pulsar calculates in 16 bits with Qwen4-35B-A3B, as its earlier versions did. Splash rounds parts of long prompts to 8
bits, which `--activations auto` does in Pulsar too.

| | Reads 8K tokens at | Distance to 16 bits everywhere |
|---|---:|---:|
| Pulsar's default | 5,389 tok/s | 0.0113 |
| `--activations auto` | 7,487 tok/s | 0.0149 |
| The same 16-bit sums added in another order | | 0.0126 |

The distance is the mean difference (KL, in nats) of the chances for the next token, at 15,408 places behind texts of 2K
to 32K tokens. The last row is the size of ordinary rounding.

### Pulsar 1.5.0 vs Pulsar 1.4.0

MacBook Pro with M5 Max (40 cores, 128 GB), 25 December 2026, engine build `src-3e1728ef`.
Eight prompts of 128 to 16K tokens, up to 512 tokens an answer, run in the order old, new, new, old (at each width,
each prompt ran eight times a version on Qwen4 and twice on the other models, so the others spread more).
Each used its own verification-row and activation defaults, with `--max-cache-disk 0`, `--max-concurrent-requests` set
to each run's highest width (8 for Qwen4, Glimmer and Qwen3.8; 4 for Qwen3.6 and Inkling; the shipped default is 4),
and other apps open as on any Mac.

**Qwen4-35B-A3B and Muse Glimmer 1.5**

Total tokens a second across all active requests. Qwen4 in 1.5.0 uses the new draft model from Prexon.

| Requests at once | Qwen4 1.4.0 | Qwen4 1.5.0 | Qwen4 speedup | Glimmer 1.4.0 | Glimmer 1.5.0 | Glimmer speedup |
|---|---:|---:|---:|---:|---:|---:|
| 1 | 280 | 348 | 1.24× | 103 | 114 | 1.10× |
| 2 | 390 | 485 | 1.24× | 142 | 178 | 1.25× |
| 4 | 578 | 680 | 1.18× | 121 | 233 | 1.93× |
| 8 | 716 | 838 | 1.17× | 137 | 280 | 2.05× |

Differences under about 10% may be run-to-run spread.

**One request at a time, by task**

Total tokens divided by total decode time across the prompts of each kind (128 to 16K tokens for chat and code edit; 128 and 2K for coding agent).

| Task | Qwen4 1.4.0 | Qwen4 1.5.0 | Glimmer 1.4.0 | Glimmer 1.5.0 |
|---|---:|---:|---:|---:|
| Chat | 247 | 297 | 79 | 91 |
| Code edit | 331 | 411 | 99 | 115 |
| Coding agent | 248 | 324 | 146 | 142 |

Glimmer with one coding-agent request writes 142 tokens a second against 146 on 1.4.0 because the two versions wrote
different answers to the 2K-token prompt: 1.5.0 took 12% less time a step there (38.9 against 44.1 ms), but kept 5.3
tokens a step against 6.8. Differences under about 10% may be run-to-run spread.

**Other models**

Total tokens a second across active requests. Qwen3.6-35B-A3B and Inkling 2 Mini were timed at 1 and 4 requests.
Qwen3.6-35B-A3B is about 8% faster (1.09× at 1 request and 1.08× at 4; steps are 7% to 8% faster in the same run).
Qwen3.8-27B and Inkling 2 Mini are as fast as 1.4.0.

| Model | Requests at once | 1.4.0 | 1.5.0 |
|---|---:|---:|---:|
| Qwen3.8-27B | 1 | 98 | 99 |
| Qwen3.8-27B | 2 | 154 | 154 |
| Qwen3.8-27B | 4 | 212 | 232 |
| Qwen3.8-27B | 8 | 303 | 301 |
| Qwen3.6-35B-A3B | 1 | 385 | 421 |
| Qwen3.6-35B-A3B | 4 | 689 | 747 |
| Inkling 2 Mini | 1 | 145 | 151 |
| Inkling 2 Mini | 4 | 275 | 276 |

Differences under about 10% may be run-to-run spread.

#### Answers

All five timed models passed the pinned answer and teacher-forced parity checks at every tested concurrency.

On Qwen4-35B-A3B, we checked 107,663 places across replies to 81 new questions, with four requests running at once,
where both versions picked on the same texts (one reply from each version per question). A full-precision reference
rated 1,731 picks of 1.4.0 and 1,739 picks of 1.5.0 as clearly less likely (more than 1 nat), a ratio of 1.005 (95%
range 0.952 to 1.061). On those 81 questions, checked at the same places, both versions found each set of replies
equally hard (811 vs 816 on 1.4.0's texts; 920 vs 923 on 1.5.0's texts).

In a separate free-reply run on 173 different Qwen4 questions (not part of the 81-question same-place check), 1.5.0
wrote 1,839 such words out of 126,504 and 1.4.0 wrote 1,655 out of 127,139 (12% more per word).

#### Other Macs

M3, M4 and M6 Macs run 1.4.0's engine with the new Qwen4 draft. Nothing of 1.5.0 was timed on them. On an M5,
Qwen3.8-Flash-Next, Qwen3.5-122B / Ornith-1.5-122B and Flint also run 1.4.0's engine.

### Pulsar 1.4.0, Muse Glimmer 1.5

Pulsar 1.4.0 with Meta's INT4 model and DFlash2 draft, 16 verification rows including the anchor (2026-12-19, the
installed download, greedy, reasoning effort xhigh, one run per cell, tok/s from first token to done):

| Context | Chat | Code edit | Agent with tools | Meta's published M5 Max figure |
|---|---:|---:|---:|---:|
| 128 tokens | 71.7 | 145.3 | 97.4 | 55.6 |
| 2K | 120.9 | 151.0 | 348.3¹ | 50.0 |
| 16K | 98.5 | 156.4 | 169.7 | 50.0 at 8K, 49.8 at 32K |

¹ In this cell the model's reasoning repeats its 2K-token prompt almost word for word (97% of the output), which
the draft guesses easily, so it is not a typical speed. Meta's figures: batch size 1, DFlash2 with acceptance rates
averaged from reasoning and agent benchmark traces, 8 tokens checked a step on the M5 Max (Muse Glimmer 1.5
announcement); not a run on these prompts. On chat, code and tool-call prompts, the
final answers, tool names and arguments match Hugging Face Transformers' greedy output word for word.

### Pulsar 1.5.0 and Splash 1.9.2

The same M5 Max (40 GPU cores, 128 GB), 25 December 2026, the same model files, each program with its default settings.
Measured with Splash's own tool, `dev/benchmarks/speed.py` of 1.9.2: 16 coding prompts, greedy, up to 1,024 tokens an
answer, and an 8K-token prompt to read. Averages of 2 to 4 starts, in tok/s. Two starts of one program differ by up to
18%, most at 8 requests. For 2 and more requests the number counts all of them together, reading included.

| | Qwen4, Pulsar | Qwen4, Splash | Glimmer, Pulsar | Glimmer, Splash |
|---|---:|---:|---:|---:|
| 1 request | **450** | 426 | **223** | 214 |
| 2 requests | 546 | **580** | 194 | **217** |
| 4 requests | 682 | **750** | 253 | **334** |
| 8 requests | 787 | **967** | 256 | **404** |
| Reading 8K tokens | 3,899 | **7,487** | 786 | **1,220** |

Qwen4-35B-A3B in MLX 4-bit, thinking off, each program with its own draft model. Muse Glimmer 1.5 in Meta's INT4 files
with Meta's INT4 draft for both, reasoning effort low. Splash rounds to 8 bits while it reads prompts, and with Glimmer
also while it writes; Pulsar 1.5.0 calculates in 16 bits.

The README's video is one chat answer with Qwen4 on 26 December 2026: Pulsar 257 tok/s, Splash 227, MLX-LM
0.32.3.dev27 57 (the median of three runs each, first 400 tokens).

### Engine comparison summary (Qwen and Inkling, Pulsar 1.1.5 to 1.3.1)

Summary across the M5 Max sessions below (2026-10-10 to 2026-12-05):

| Model | Engine | Its tok/s | Pulsar's tok/s | Pulsar is |
|---|---|---:|---:|---:|
| Qwen4-35B-A3B, coding agent | Splash 1.7.6 | 299 | 333 | **1.11×** |
| Qwen4-35B-A3B, chat | Splash 1.7.6 | 197 | 205 | **1.04×** |
| Qwen4-35B-A3B, code | Splash 1.7.6 | 283 | 290 | **1.03×** |
| Qwen3.8-27B | lithos-metal 0.1.2 | 81.6 | 115.2 | **1.42×** |
| Qwen3.8-27B | Splash 1.3.0 | 86.5 | 98.6 | **1.13×** |
| Qwen3.8-27B | MTPLX | 64.9 | 125.0 | **1.93×** |
| Qwen3.8-27B | AX Engine | 38.3 | 123.2 | **3.22×** |
| Qwen3.8-27B | MLX-LM | 31.4 | 129.5 | **4.12×** |
| Qwen3.8-27B | llama.cpp | 27.5 | 122.3 | **4.45×** |
| Inkling 2 Mini, code | MTPLX 2.13.1 | 81.9 | 104.3 | **1.27×** |

Coding agent row: Pulsar 1.3.1 in the OpenCode session below (2026-12-05), each engine's mean tok/s per request, the
geometric mean over the 5 requests. Qwen4 chat and code rows: Pulsar 1.3.0 against the same engine with Pulsar's
changes off (Splash 1.7.6), step by step in one process, with identical tokens (2026-12-05). The other rows ran earlier
Pulsar versions (1.1.5 to 1.2.0), each engine on its own prompts, so compare within a row; Splash 1.7.6, the engine
Pulsar 1.3 is built on, writes code 1.39× as fast as Pulsar 1.2.2 on Qwen3.8-27B and 1.29× on Inkling 2 Mini
(2026-12-04).

### Pulsar 1.3.1 vs Splash 1.7.6, Qwen4-35B-A3B in a coding agent

An OpenCode session with Qwen4-35B-A3B, replayed on each engine: the agent's 5 requests with tools, sent in order,
4 passes a run, each run with its own fixed seeds. Pulsar 1.3.1 ran twice (8 passes) and Splash 1.7.6 once (4
passes), back to back on the same M5 Max, 2026-12-05 14:30 to 15:01. A request's ratio is Pulsar's mean tok/s over
its passes (both runs) over Splash's; the result is the geometric mean of the 5 ratios.

| Request | Pulsar 1.3.1 vs Splash 1.7.6 |
|---|---:|
| 1 | 1.092× |
| 2 | 1.209× |
| 3 | 0.985× |
| 4 | 1.175× |
| 5 | 1.127× |
| All 5 (geometric mean) | **1.11×** (95% range 1.07–1.16×) |

On request 3, Pulsar is about even with Splash (0.985×). Over the whole session (every pass's output tokens over its
decode time), Pulsar wrote 316.2 and 367.5 tok/s in its two runs and Splash 305.6: 1.03× and 1.20×. That total swings
with answer length: request 1 ran 95 to 10,370 tokens a pass.

| Median per decode step | Pulsar 1.3.1, run 1 / run 2 | Splash 1.7.6 |
|---|---:|---:|
| Tokens a step | 3.70 / 4.25 | 3.95 |
| ms a step | 14.39 / 14.80 | 14.74 |

Both engines keep the model's own answers: the full model checks every guessed token (exact speculative decoding).

### Pulsar 1.3.1 vs Splash 1.7.6, Qwen4-35B-A3B, several requests at once

Total tok/s with Qwen4-35B-A3B, Pulsar 1.3.1 vs Splash 1.7.6:

| | 1 at a time | 2 at once | 4 at once | 8 at once |
|---|---:|---:|---:|---:|
| Writing code | 283 vs 208 (**1.36×**) | 400 vs 307 (**1.30×**) | 516 vs 436 (**1.18×**) | 651 vs 575 (**1.13×**) |
| Editing a pasted file | 370 vs 309 (**1.20×**) | | 602 vs 554 (**1.09×**) | |
| Coding agent | 223 vs 213 (**1.05×**) | | | 437 vs 411 (**1.06×**) |

Each engine as served with `--max-concurrent-requests 8` (the default is 4) and Qwen's defaults (temperature 1.0,
top_p 0.95, top_k 20, thinking on), writing its own answers; total tok/s is all output tokens over all wall time, the
median of 2 runs (coding agent 1 at a time: 1 run), the two engines in separate runs 15 minutes apart (2026-12-05). The
code row in the 1.3.0 section below (1.03×) times both engines on identical tokens, so it shows the kernels alone; this
table runs each engine as served, its own answers and drafting included: writing code one request at a time, Pulsar
kept 3.64 tokens a step at 12.8 ms a step, Splash 3.46 at 16.5 ms.

Full per-run breakdown, the same M5 Max, 2026-12-05: Pulsar 1.3.1 from 18:53 to
18:59, then Splash 1.7.6 from 19:14 to 19:20, one engine at a time. Both served mlx-community/Qwen4-35B-A3B-4bit-text
with the RadixArk/Qwen4-35B-A3B-Dflash2 draft, `--language-only` and `--max-concurrent-requests 8` (the default is 4,
so 8 requests run at once), at Qwen's defaults (temperature 1.0, top_p 0.95, top_k 20, thinking on), each engine
writing its own answers.

- **Writing code:** 8 different coding prompts (37 to 50 prompt tokens), each capped at 1,024 tokens, sent in groups of
  N until all 8 are answered, so every N does the same work.
- **Editing a pasted file:** the README's edit prompt (a 210-line Python file, 1,835 prompt tokens), 4 copies capped at
  2,048 tokens, one at a time and all 4 at once.
- **Coding agent:** OpenCode's first request of a session (its system prompt and 13 tools, 23,236 to 23,249 prompt
  tokens) with each of the 8 coding prompts as the user turn, capped at 1,024 tokens, one at a time and 8 at once, as an
  agent starts subagents.

A row's total tok/s is its output tokens over its wall time, each group of N timed from its start to its last answer.
Each run did every row twice (coding agent 1 at a time once); a cell is the median of the runs.

| Prompt | At once | Pulsar 1.3.1, runs | Splash 1.7.6, runs | Pulsar | Splash | Pulsar is |
|---|---:|---|---|---:|---:|---:|
| Writing code | 1 | 282.2, 283.7 | 205.6, 211.3 | 283 | 208 | **1.36×** |
| Writing code | 2 | 403.6, 395.7 | 325.0, 288.2 | 400 | 307 | **1.30×** |
| Writing code | 4 | 522.0, 510.7 | 466.2, 406.6 | 516 | 436 | **1.18×** |
| Writing code | 8 | 640.0, 662.7 | 603.3, 547.0 | 651 | 575 | **1.13×** |
| Editing a pasted file | 1 | 327.3, 412.7 | 326.4, 290.8 | 370 | 309 | **1.20×** |
| Editing a pasted file | 4 | 578.9, 624.5 | 641.4, 466.0 | 602 | 554 | **1.09×** |
| Coding agent | 1 | 222.6 | 212.6 | 223 | 213 | **1.05×** |
| Coding agent | 8 | 335.7, 539.1 | 316.2, 505.6 | 437 | 411 | **1.06×** |

Tokens and ms a decode step, from each server's log line for every answer (its output, tok/s and tokens a step): a
row's output tokens over its decode steps, and its decode time over the same steps, both runs together.

| Prompt | At once | Tokens a step, Pulsar / Splash | ms a step, Pulsar / Splash |
|---|---:|---:|---:|
| Writing code | 1 | 3.64 / 3.46 | 12.8 / 16.5 |
| Writing code | 2 | 3.45 / 3.39 | 16.5 / 21.1 |
| Writing code | 4 | 3.33 / 3.50 | 22.4 / 27.9 |
| Writing code | 8 | 3.35 / 3.34 | 34.0 / 38.5 |
| Editing a pasted file | 1 | 5.61 / 5.47 | 15.2 / 17.6 |
| Editing a pasted file | 4 | 4.63 / 5.03 | 25.3 / 29.4 |
| Coding agent | 1 | 3.29 / 3.30 | 14.7 / 15.4 |
| Coding agent | 8 | 3.09 / 3.10 | 33.3 / 34.1 |

The Qwen4 code row of "Pulsar 1.3.0 vs Splash 1.7.6" below times both engines on identical tokens, so it shows the
kernels alone (1.03×); this table runs each engine as served, its own answers and drafting included.

### Pulsar 1.3.0 vs MLX-LM, Qwen4-35B-A3B, served

The published Pulsar 1.3.0 package (`pulsar serve`, its defaults, the RadixArk DFlash2 draft) and MLX-LM 0.32.3.dev27
(git 7b35ab5, mlx 0.32.5, `mlx_lm server`, no draft model, its default; seeded requests take its single-request path,
the faster of its two for one user), one request at a time on the same M5 Max, 2026-12-05 04:24 to 04:41. Each engine
alone in memory and alone on the GPU, AC power, High Power mode, greedy, thinking off, 3 runs a prompt, each started
at thermal nominal. mlx-community/Qwen4-35B-A3B-4bit-text for both. Decode tok/s = (tokens − 1) / (last token − first
token); each engine writes its own answer.

| Prompt | Pulsar 1.3.0 tok/s (3 runs) | MLX-LM tok/s (3 runs) | Pulsar is (medians) |
|---|---:|---:|---:|
| Edit a pasted 210-line Python file | 707.2, 697.6, 682.7 | 57.9, 56.3, 59.9 | **12.0×** |
| Write a Python CLI todo app | 347.3, 382.2, 376.9 | 59.2, 69.6, 71.5 | **5.4×** |

By medians (2026-12-05): **698 tok/s editing code** with Qwen4-35B-A3B: **12× MLX-LM** on the same prompt (58 tok/s),
**5.4×** writing an app (377 vs 70 tok/s). The Qwen4 videos below replay one run of each engine.

### Pulsar 1.3.0 vs Splash 1.7.6, Qwen4-35B-A3B

One process on the same M5 Max, 2026-12-05 03:29 to 03:41, with Pulsar 1.3.0's release settings. The engine's
profiling tool ran each decode step twice, once with Pulsar 1.3.0's four changes on and once with all four off (Splash
1.7.6's path), taking turns step by step, 288 steps a prompt, with every draft row checked (`--verify-rows all`). Both
ways wrote the same tokens at every step (288 of 288). mlx-community/Qwen4-35B-A3B-4bit-text with the
RadixArk/Qwen4-35B-A3B-Dflash2 draft, greedy, a chat prompt and a code prompt.

| Prompt | Splash 1.7.6, ms a step | Pulsar 1.3.0, ms a step | Tokens a step | Splash 1.7.6 tok/s | Pulsar 1.3.0 tok/s | Pulsar is |
|---|---:|---:|---:|---:|---:|---:|
| Chat | 15.40 | 14.75 | 3.04 | 197 | 205 | **1.04×** |
| Code | 12.98 | 12.66 | 3.67 | 283 | 290 | **1.03×** |

Step times are medians; tok/s is all tokens over all step time. On Qwen4-35B-A3B, 1.3.0's four kernel changes take
4.2% off each step in chat and 2.5% in code with the same tokens. GPU time saved a step (mean, 95% confidence
interval): chat 0.55 ms [0.53, 0.57], code 0.32 ms [0.30, 0.34]. Measured inside the engine, without the server,
while the Mac also ran other work during the chat prompt. An earlier run on a quieter Mac (02:52 to 03:02, with a
fifth change that 1.3.0 leaves off by default) read 219 → 227 tok/s in chat and 285 → 294 writing code.

Stock MLX-LM 0.32.3.dev27 (git 7b35ab5, mlx 0.32.5, `mlx_lm.generate`, greedy, 512 tokens, 2026-12-04) decodes the same code prompt at
65.5 and 68.2 tok/s and the chat prompt at 66.8 and 70.2 tok/s: Pulsar 1.3.0's 290 tok/s writing code is 4.3× its
average.

Each change alone, same tool and model (2026-12-05, GPU time saved a step, every run with the same tokens both ways):

| Change | Chat | Code |
|---|---:|---:|
| GDN heads in four parts (`SPLASH_GDN_PARTS`), 2 runs | 0.19, 0.33 ms | 0.31, 0.32 ms |

Expert inputs straight into the multiply (`SPLASH_COOP_RHS_MOE`) saved 0.20 ms a step [0.13, 0.27] in one run over
both prompts together (128 prompt tokens each).

### Pulsar 1.2.2 vs Splash 1.7.6, the engine under Pulsar 1.3.0

One session on the same M5 Max, 2026-12-04 23:07 to 23:33. The two servers took turns (Pulsar, Splash, Splash, Pulsar),
6 runs an engine for each prompt and temperature, 512 tokens, a chat prompt and a code prompt of 32 to 97 tokens. The
same mlx-community 4-bit models. On Qwen3.8-27B and Qwen3.6-35B-A3B both engines ran Inco AI's DFlash2 draft; on
Inkling 2 Mini each ran its own default draft, Pulsar 1.2.2 thinkingmachines' `mtp.safetensors` and Splash 1.7.6
incoai/Inkling-2-Mini-DFlash2. Median tok/s (lowest to highest of 6):

| Model | Temperature | Prompt | Pulsar 1.2.2 | Splash 1.7.6 | Splash / Pulsar | Tokens a step, Pulsar / Splash |
|---|---:|---|---:|---:|---:|---|
| Qwen3.8-27B | 0 | chat | 78.8 (77.1-79.3) | 97.2 (94.1-104.9) | **1.23×** | 3.0 / 4.2 |
| Qwen3.8-27B | 0 | code | 99.6 (98.0-100.4) | 138.8 (110.6-142.5) | **1.39×** | 3.8 / 5.8 |
| Qwen3.8-27B | 1 | chat | 84.8 (76.3-97.2) | 85.1 (82.9-90.7) | 1.00× | 3.2 / 3.5 |
| Qwen3.8-27B | 1 | code | 95.7 (93.8-114.7) | 100.1 (87.6-118.0) | 1.05× | 3.7 / 4.2 |
| Qwen3.6-35B-A3B | 0 | chat | 289.2 (277.6-296.3) | 286.6 (268.8-297.0) | 0.99× | 3.3 / 3.9 |
| Qwen3.6-35B-A3B | 0 | code | 375.5 (348.2-401.9) | 368.2 (332.0-384.4) | 0.98× | 4.5 / 5.2 |
| Qwen3.6-35B-A3B | 1 | chat | 270.2 (238.1-295.8) | 266.9 (261.0-268.2) | 0.99× | 3.1 / 3.3 |
| Qwen3.6-35B-A3B | 1 | code | 344.8 (328.2-360.7) | 357.7 (324.1-388.9) | 1.04× | 4.2 / 4.8 |
| Inkling 2 Mini | 0 | chat | 91.0 (84.7-95.9) | 112.9 (108.3-125.1) | **1.24×** | 2.0 / 3.0 |
| Inkling 2 Mini | 0 | code | 111.1 (108.6-132.5) | 143.0 (132.4-146.5) | **1.29×** | 2.8 / 3.8 |
| Inkling 2 Mini | 1 | chat | 84.7 (79.3-99.9) | 111.4 (103.1-118.2) | **1.32×** | 2.0 / 2.5 |
| Inkling 2 Mini | 1 | code | 113.8 (108.6-126.1) | 143.4 (130.5-171.8) | **1.26×** | 2.9 / 3.6 |

Splash 1.7.6 keeps more tokens a step on every model. On Qwen3.6-35B-A3B the ranges overlap in every row. Pulsar 1.3.0
adds its four changes to this engine; on Qwen3.8-27B the staged wide norm takes a further 1.5% off each decode step
(1.00 and 1.03 ms of a 64-66 ms step, lockstep as above, identical text 288/288, 2026-12-05).

### Start times, Pulsar 1.2.2, Inkling 2 Mini

Seconds from the server's "Loading" line to "Ready" on the same M5 Max (macOS 27.3, on power), 2026-11-24.

| Start | Pulsar 1.2.1 | Pulsar 1.2.2 |
|---|---:|---:|
| First start after an update, Pulsar's GPU kernel cache empty | 53 s | **21 s** |
| Later starts, the two releases side by side, each started twice in turns | 6.5 s | 6.5 s |

Pulsar 1.2.2's first start is ready about 30 s after the serve command; later starts of both releases are ready 8 to 9 s
after it, and their first chat answers ran at 91 to 97 tok/s.

### Pulsar 1.2.1 vs Pulsar 1.2.0, Inkling 2 Mini

One session on the same M5 Max (macOS 27.3, on power), 2026-11-24 14:48 to 14:53. Both servers loaded at once, one
request at a time in a mirrored order. Greedy answers with a fixed verify budget (`SPLASH_VERIFY_FIXED=1`) on both
servers, so both versions do the same work: every 1.2.1 answer is byte-identical to 1.2.0's. Pulsar 1.2.0 runs with
`SPLASH_PROMPT_LOOKUP=1`, as its README says; Pulsar 1.2.1 with its defaults. Chat tok/s is pooled over both prompts.

| Prompt | Pulsar 1.2.0 | Pulsar 1.2.1 | 1.2.1 / 1.2.0 |
|---|---:|---:|---|
| Chat: h-chat-1, 1,024 tokens | 82.3 tok/s | 87.7 tok/s | 1.066× |
| Chat: ultrachat-0 | 298.0 tok/s | 305.7 tok/s | 1.026× |
| Chat, both prompts pooled | | | **1.056×** |
| Code: magicoder-1, 2,169 tokens | 152.4 tok/s | 153.0 tok/s | 1.004× |

At the default settings (the verify budget learned as it runs, nothing sent for sampling) the same session read chat
1.065× and code 1.011×. magicoder-0 ran at GPU clock states 0.36 apart and is left out of the code reading.

Inkling 2 Mini's first start after the update is ready in about a minute on this Mac (68 s; 1.2.0 spent 192 s
preparing its kernels), and later starts in 7 to 9 s. Qwen's first start prepares 3 more small kernels than in 1.2.0
(0.12 s in all).

### Pulsar 1.2.0 vs MTPLX 2.13.1, Inkling 2 Mini

One session on the same M5 Max (macOS 27.3, on power), 2026-11-24 04:12 to 04:25. Both servers loaded at once, one
request at a time in a mirrored order (A B B A, then B A A B), 28 answers back to back after a 185 s rest with the GPU
idle. Pulsar 1.2.0 runs `mlx-community/Inkling-2-Mini-4bit` text only, with the `mtp.safetensors` draft of
`thinkingmachines/Inkling-2-Mini` and `SPLASH_PROMPT_LOOKUP=1`. MTPLX 2.13.1 runs its own 4-bit pack,
`Youssofal/Inkling-2-Mini-MTPLX-Bare-Speed`, at its defaults. The requests set no sampling or effort, so each server
uses its own defaults. tok/s is the tokens over the seconds of whole answers, pooled by kind.

| Kind | Answers | MTPLX 2.13.1 | Pulsar 1.2.0 | Pulsar is |
|---|---:|---:|---:|---|
| Code: 3 prompts, up to 4,096 tokens | 12 | 81.9 tok/s | 104.3 tok/s | **1.27×** |
| Chat: 2 prompts, up to 1,024 tokens | 16 | 66.7 tok/s | 68.0 tok/s | **1.02×** |

By prompt, Pulsar / MTPLX: magicoder-0 1.38×, magicoder-1 1.35×, "html flappy bird" 1.20×, h-chat-1 1.03×,
ultrachat-0 1.01×. Tokens kept per step: code 3.41 against 3.10, chat 1.99 against 1.76. Time to the first token:
0.07 to 0.19 s on Pulsar, 0.07 to 0.41 s on MTPLX. Other work ran on the Mac beside this session (2 to 6 CPU cores
busy); both servers shared it, taking turns.

### Pulsar 1.2.0 vs Pulsar 1.1.9, Qwen

Both servers running at once on the same M5 Max (macOS 27.3, on power), one request at a time with the order
alternating, Neural Engine off on both (2026-11-24). 12 prompts with 3 seeds each, 36 pairs per row (6 seeds, 72 pairs,
for Qwen3.6-35B-A3B sampled). Both serve the MLX 4-bit models. Ratios are 1.2.0 / 1.1.9 with 95% confidence intervals.

| Model | Measure | Pulsar 1.1.9 | Pulsar 1.2.0 | 1.2.0 / 1.1.9 |
|---|---|---:|---:|---|
| Qwen3.6-35B-A3B | sampled | 312.5 tok/s | 315.4 tok/s | **1.009×** [0.989, 1.028] |
| Qwen3.6-35B-A3B | greedy | 328.9 tok/s | 326.1 tok/s | 0.993× [0.975, 1.013] |
| Qwen3.8-27B | sampled | 81.6 tok/s | 81.8 tok/s | **1.002×** [0.999, 1.004] |
| Qwen3.8-27B | greedy | 100.2 tok/s | 100.1 tok/s | 0.999× [0.998, 1.001] |
| Qwen3.6-35B-A3B | GPU energy per token, sampled | 0.125 J | 0.123 J | 2% less |
| Qwen3.8-27B | GPU energy per token, sampled | 0.309 J | 0.310 J | the same |

Qwen3.8-27B's greedy answers are identical to 1.1.9's on all 12 prompts. Qwen3.6-35B-A3B picks its number of draft
rows as it runs, so its greedy text varies from run to run in both versions: two 1.1.9 servers side by side gave the
same text on 0 of 12 prompts, as did two 1.2.0 servers, and those same-version pairs measured 0.993× and 1.014× against
each other, the spread of a 36-pair row. These runs shared the Mac with other work, so the tok/s are below the
2026-11-10 table; compare the ratios.

### Start times, Pulsar 1.2.0

Seconds from the serve command to ready on the same M5 Max (2026-11-24), from the release download in a new folder,
with Pulsar's GPU kernel cache empty at the start. A model's first start prepares Pulsar's GPU kernels for this Mac
and macOS version; later starts read them back.

| Start | Ready in |
|---|---:|
| Inkling 2 Mini, first start, with its 17.3 GB download and 0.6 GB draft (kernels prepared in 192 s) | 498 s |
| Inkling 2 Mini, next start | 8 s |
| Qwen3.6-35B-A3B, first start (model downloaded before) | 175 s |
| Inkling 2 Mini after Qwen3.6-35B-A3B | 9 s |
| Qwen3.6-35B-A3B after Inkling 2 Mini | 8 s |
| Qwen3.8-27B, first start (model downloaded before) | 120 s |
| Qwen3.8-27B, next start | 20 s |

In the same session, Inkling 2 Mini's first chat answer (688 tokens) ran at 95.3 tok/s with its first token after
0.09 s, and its tool call returned `get_weather({"city":"Paris"})`.

### Pulsar 1.1.9 vs Pulsar 1.1.8

Both servers running at once on the same M5 Max (macOS 27.3, on power), one request at a time with the order
alternating, Neural Engine off on both (2026-11-10). 12 prompts with 6 seeds each, 72 pairs per row. Pulsar 1.1.9
serves the MLX 4-bit models, Pulsar 1.1.8 its `incoai/...-Splash` packages. Ratios are
1.1.9 / 1.1.8 with 95% confidence intervals.

| Model | Measure | Pulsar 1.1.8 | Pulsar 1.1.9 | 1.1.9 / 1.1.8 |
|---|---|---:|---:|---|
| Qwen3.6-35B-A3B | sampled | 273.7 tok/s | 309.5 tok/s | **1.126×** [1.098, 1.153] |
| Qwen3.6-35B-A3B | greedy | 305.6 tok/s | 326.3 tok/s | **1.068×** [1.050, 1.083] |
| Qwen3.8-27B | sampled | 101.4 tok/s | 104.1 tok/s | **1.026×** [1.008, 1.046] |
| Qwen3.8-27B | greedy | 108.9 tok/s | 112.0 tok/s | **1.028×** [1.017, 1.039] |
| Qwen3.6-35B-A3B | GPU energy per token, sampled / greedy | 0.138 / 0.141 J | 0.121 / 0.131 J | 12% / 7% less |
| Qwen3.8-27B | GPU energy per token, sampled / greedy | 0.410 / 0.438 J | 0.405 / 0.427 J | 1% / 3% less |

Greedy answers match Splash 1.6.0 exactly below 8,000 tokens of history. Qwen3.6-35B-A3B picks its number of
draft rows as it runs, so its greedy text can vary from run to run.

### Pulsar 1.1.8 vs Pulsar 1.1.7

Both servers running at once on the same M5 Max (macOS 27.2, on power), one request at a time with the order
alternating, same model packages and guesser token list on both sides, Neural Engine off on both (2026-11-06).
Ratios are 1.1.8 / 1.1.7 with 95% confidence intervals. Every answer matched between the two versions: 24 of 24
sampled and 24 of 24 greedy per model, and every answer in the multi-request runs.

| Model | Measure | Pulsar 1.1.7 | Pulsar 1.1.8 | 1.1.8 / 1.1.7 |
|---|---|---:|---:|---|
| Qwen3.6-35B-A3B | greedy, 12 prompts | 310.9 tok/s | 331.5 tok/s | **1.077×** [1.055, 1.095] |
| Qwen3.6-35B-A3B | sampled, 12 prompts | 269.7 tok/s | 277.0 tok/s | **1.026×** [1.018, 1.031] |
| Qwen3.6-35B-A3B | 2 / 3 / 4 requests at once, greedy | 347.1 / 419.6 / 496.3 tok/s | 391.1 / 463.2 / 543.8 tok/s | **1.127× / 1.104× / 1.096×** |
| Qwen3.6-35B-A3B | first token, new prompt, 12 prompts | | | **1.141×** sooner [1.074, 1.228] |
| Qwen3.8-27B | sampled, 12 prompts | 98.9 tok/s | 98.1 tok/s | 0.993× [0.987, 0.997]; whole-answer time 0.998× [0.993, 1.001] |
| Qwen3.8-27B | first token, new prompt, 12 prompts | | | **1.126×** sooner [1.067, 1.195] |
| Qwen3.8-27B | 2 / 3 / 4 requests at once, greedy | 134.2 / 160.0 / 205.8 tok/s | 133.9 / 160.1 / 203.9 tok/s | 1.00× (same speed) |

35B greedy by kind of prompt: chat 1.099×, multilingual 1.112×, math 1.085×, code files 1.072×, agent 1.076×, code demo
1.061×, editing 1.039×. Fastest single answers: Qwen3.6-35B-A3B 554.7 tok/s greedy and 407.3 tok/s sampled, Qwen3.8-27B
167.4 tok/s sampled. These runs shared the Mac with other work, so the tok/s are below the October tables; compare the
ratios.


### Pulsar vs lithos-metal, greedy, 10 prompts

On our 128 GB M5 Max running macOS 27.2, Pulsar delivered 1.30–1.46× the client-observed decode throughput of
lithos-metal in every session we ran, and was faster on every prompt in every session (geometric mean over 10 prompts;
each one ABBA session, greedy decoding, thinking off, output capped at 1,024 tokens).

| Session | Pulsar | lithos-metal | Pulsar tok/s | lithos-metal tok/s | Pulsar is (95% range) |
|---|---|---|---:|---:|---|
| 1: 2026-10-09 03:42 | 1.1.3 | main 236475f, built from source | 108.5 | 80.2 | **1.36×** (1.26–1.48×) |
| 2: 2026-10-09 14:27 | 1.1.4 | 0.1.2, official release | 95.6 | 74.7 | **1.30×** (1.23–1.38×) |
| 3: 2026-10-09 15:37 | 1.1.4 | 0.1.2, official release | 105.8 | 73.3 | **1.46×** (1.36–1.56×) |
| 4: 2026-10-10 00:12 | 1.1.5 | 0.1.2, official release | 108.3 | 75.7 | **1.44×** (1.35–1.53×) |
| 5: 2026-10-14 05:32 | 1.1.7 | 0.1.2, official release | 115.2 | 81.6 | **1.42×** (1.33–1.51×) |

tok/s is the mean of the 10 prompts' means; "Pulsar is" is the geometric mean of the per-run ratios, and its 95% range
is a bootstrap over the 10 prompts within that session. The sessions differ in lithos-metal's build and warm-up (see
Settings below). Median time to first token in session 5: 0.22 s on Pulsar, 0.36 s on lithos-metal.

Per prompt, decode tok/s as lithos-metal / Pulsar (ratio), mean of two runs per prompt:

| Prompt | Session 1 | Session 2 | Session 3 | Session 4 | Session 5 |
|---|---:|---:|---:|---:|---:|
| lithos-metal's launch-video prompt (tip calculator) | 105.2 / 136.0 (1.29×) | 96.6 / 116.0 (1.20×) | 100.6 / 130.1 (1.29×) | 104.2 / 131.8 (1.26×) | 111.2 / 142.3 (1.28×) |
| code | 144.3 / 180.8 (1.25×) | 140.3 / 159.8 (1.14×) | 136.8 / 173.0 (1.26×) | 137.9 / 182.9 (1.33×) | 143.8 / 191.9 (1.33×) |
| math | 116.3 / 166.0 (1.43×) | 112.6 / 147.2 (1.31×) | 96.4 / 163.7 (1.71×) | 104.8 / 168.6 (1.61×) | 114.9 / 180.1 (1.57×) |
| code file, 2,247 tokens | 84.8 / 101.8 (1.20×) | 79.7 / 99.1 (1.24×) | 78.5 / 107.4 (1.37×) | 79.4 / 106.2 (1.34×) | 86.2 / 107.6 (1.25×) |
| chat 1 | 67.0 / 85.0 (1.27×) | 57.6 / 75.1 (1.30×) | 56.4 / 82.4 (1.46×) | 57.0 / 84.7 (1.49×) | 64.1 / 92.1 (1.44×) |
| chat 2 | 61.3 / 80.4 (1.31×) | 55.8 / 70.0 (1.25×) | 54.8 / 77.3 (1.41×) | 57.0 / 78.3 (1.37×) | 62.8 / 84.4 (1.34×) |
| chat 3 | 56.3 / 91.4 (1.62×) | 52.4 / 78.0 (1.49×) | 53.2 / 88.2 (1.66×) | 54.0 / 89.3 (1.65×) | 59.4 / 96.3 (1.62×) |
| chat 4 | 55.7 / 88.8 (1.60×) | 52.8 / 74.7 (1.41×) | 54.9 / 85.3 (1.55×) | 56.5 / 86.5 (1.53×) | 60.4 / 92.9 (1.54×) |
| chat 5 | 55.7 / 92.4 (1.66×) | 51.7 / 79.5 (1.54×) | 53.8 / 88.6 (1.65×) | 55.8 / 91.0 (1.63×) | 59.6 / 97.0 (1.63×) |
| multilingual | 55.1 / 62.2 (1.13×) | 47.5 / 56.9 (1.20×) | 48.0 / 62.0 (1.29×) | 50.2 / 63.7 (1.27×) | 53.8 / 67.9 (1.26×) |

Decode tok/s = (completion tokens − 1) / (last − first streamed chunk).

<details>
<summary>Settings and limits</summary>

- **Machine:** M5 Max (40-core GPU, 128 GB), macOS 27.2, thermal state nominal, AC power (session 5: battery, High
  Power mode). No other model server was running.
- **Order:** one server at a time: Pulsar, lithos-metal, lithos-metal, Pulsar. Each block ran at least 120 s of
  warm-up requests, then the 10 prompts.
- **Pulsar:** the release package (1.1.3, 1.1.4, 1.1.5, then 1.1.7), `SPLASH_DRAFT_HEAD_IDS=$PWD/data/head-ranked.u32
  ./pulsar serve --model incoai/Qwen3.8-27B-Splash`, plus `--port` and `--max-context 40K`. 1.1.4 runs the same GPU
  code as 1.1.3 (identical metallib).
- **lithos-metal, session 1:** main 236475f (14 commits after the v0.1.2 tag), built from source, `lithos-metal serve
  --model nvidia/Qwen3.8-27B-NVFP4` plus `--port` and `--max-context 34816` (its default is 32,768). Its warm-up was 2
  requests per block.
- **lithos-metal, sessions 2 to 5:** the official v0.1.2 prebuilt, installed like its Homebrew formula, at its
  default context, with at least 6 warm-up requests per block. lithos-metal compiles one session per sampling seed; in
  session 2 each warm-up request used its own seed, and in sessions 3 and 4 every warm-up request used the seed then
  measured, with a ~2.5K-token prompt every third request (session 5 likewise).
- **Checkpoints:** lithos-metal runs NVIDIA's checkpoint (revision 482ca0f) with its DSpark draft head
  (LithosAI/Qwen3.8-27B-DSpark-NVFP4, b169bc4). That checkpoint is NVFP4 in the MLP and LM head and FP8 in the attention
  and linear-attention projections, so it has a 17.6 GB logical target-weight payload per verification pass, against
  14.4 GB for the 4-bit package Pulsar runs (mlx-community/Qwen3.8-27B-4bit, packed by Inco AI) with DFlash 2.
- **lithos-metal on this Mac:** its own round benchmark (v0.1.2) measured 48.04 ms per round at 128 tokens, against the
  42.6 ms its authors published for a 48 GB M5 Max on macOS 26.5.1. In session 2 its serving rounds (48–56 ms) matched
  that tool.
- **Requests:** greedy (temperature 0), reasoning_effort "none" (lithos-metal serves without thinking), streamed, at most
  1,024 tokens. Four prompts reach the cap on both engines, including the tip calculator, so this measures decode
  speed over a bounded answer, not time to a finished answer.
- **Prompts:** the 12-prompt Splash 1.3.0 set without its three long prompts, plus the prompt from lithos-metal's launch
  video. Answers differ in length and content between the engines, so this compares delivered throughput, not
  identical work. Answer quality was not compared.

</details>

### Pulsar 1.1.7 vs AX Engine, MLX-LM and llama.cpp

Same protocol as the 1.1.5 runs below: both servers ran together and took turns on each prompt, the 6 standard
prompts sampled (5 of them greedy for AX Engine), 2 seeds, same engine versions. Splash 1.3.0 and MTPLX keep their
Pulsar 1.1.5 rows.

| Engine | Answers | Its tok/s | Pulsar 1.1.7 tok/s | Pulsar 1.1.7 is |
|---|---|---:|---:|---|
| AX Engine 7.5.7 (MXFP4 + MTP) | greedy | 38.3 | 123.2 | **3.22× faster** (95% range 2.85–3.64×) |
| MLX-LM 0.31.3 (4-bit) | sampled | 31.4 | 129.5 | **4.12× faster** (95% range 3.23–5.01×) |
| llama.cpp 0.5.0 (Q4_K_M GGUF) | sampled | 27.5 | 122.3 | **4.45× faster** (95% range 3.53–5.38×) |

Conditions: 2026-10-14, 18:09–19:03 IST, on AC power, thermal state nominal for 59 of 68 requests ("fair" for the
rest). Pulsar 1.1.7: the release package (sha256 0023b768…) with the Quick start flags.

<details>
<summary>Per prompt</summary>

In tok/s (Pulsar 1.1.7 / the other engine, mean of 2 seeds):

| Prompt | vs AX Engine | vs MLX-LM | vs llama.cpp |
|---|---:|---:|---:|
| chat | 81.2 / 32.1 | 84.0 / 31.9 | 80.8 / 28.2 |
| math | 156.4 / 50.8 | 182.2 / 32.3 | 170.8 / 28.0 |
| code | 157.0 / 49.7 | 172.8 / 32.3 | 162.8 / 28.7 |
| code file | 137.7 / 34.8 | 135.3 / 31.4 | 120.1 / 27.1 |
| agent (32K prompt) | | 102.6 / 28.4 | 97.7 / 24.2 |
| multilingual | 83.5 / 24.1 | 100.4 / 32.1 | 101.5 / 28.7 |

</details>

### Pulsar 1.1.5 vs Splash 1.3.0, MTPLX, AX Engine, MLX-LM and llama.cpp

Each engine ran against the Pulsar 1.1.5 release package, one pair per session, with the same prompts, seeds, settings
and engine versions as the Pulsar 1.1.0 runs below. Against Splash 1.3.0, one server ran at a time in alternating blocks
(ABBA, 8 blocks, the 12 prompts). Against the others, both servers ran together and took turns on each prompt: the 6
standard prompts sampled, or 5 of them greedy for AX Engine.

| Engine | Answers | Its tok/s | Pulsar 1.1.5 tok/s | Pulsar 1.1.5 is |
|---|---|---:|---:|---|
| Splash 1.3.0 (DFlash 2) | sampled, 12 prompts | 86.5 | 98.6 | **1.13× faster** (95% range 1.09–1.17×) |
| MTPLX 2.12.0 (Bare-Speed 4-bit + MTP) | sampled | 64.9 | 125.0 | **1.93× faster** (95% range 1.70–2.10×) |
| AX Engine 7.5.7 (MXFP4 + MTP) | greedy | 40.1 | 131.0 | **3.27× faster** (95% range 2.91–3.67×) |
| MLX-LM 0.31.3 (4-bit) | sampled | 30.0 | 115.0 | **3.84× faster** (95% range 3.04–4.63×) |
| llama.cpp 0.5.0 (Q4_K_M GGUF) | sampled | 27.1 | 121.7 | **4.49× faster** (95% range 3.53–5.40×) |

Conditions: 2026-10-10, 03:59–06:28 IST, on AC power. Every block started with the Mac at thermal state "nominal".
In chat, Pulsar 1.1.5 writes 74.9 tok/s, 1.13× Splash 1.3.0's 66.4.

<details>
<summary>Details</summary>

- Splash row: mean of per-prompt means; the ratio is the geometric mean of matched prompt-and-seed pairs, with a 95%
  range clustered by seed block. Other rows: mean of per-request client decode speeds, ratio of those means, with a
  95% bootstrap range over prompts.
- Pulsar 1.1.5: the release package (sha256 6a01d6c4…) with the Quick start flags.

Per prompt, in tok/s (Pulsar 1.1.5 / the other engine, mean of 2 seeds):

| Prompt | vs MTPLX | vs AX Engine | vs MLX-LM | vs llama.cpp |
|---|---:|---:|---:|---:|
| chat | 77.5 / 49.7 | 85.6 / 33.0 | 74.7 / 30.4 | 77.3 / 27.2 |
| math | 173.9 / 79.0 | 169.6 / 54.9 | 163.6 / 31.1 | 169.8 / 28.4 |
| code | 167.5 / 79.4 | 168.6 / 52.5 | 146.4 / 30.8 | 158.4 / 28.1 |
| code file | 140.2 / 70.3 | 136.0 / 34.4 | 122.9 / 30.0 | 137.8 / 27.7 |
| agent (32K prompt) | 91.2 / 47.5 | | 90.4 / 26.0 | 89.8 / 23.5 |
| multilingual | 99.7 / 63.7 | 95.3 / 25.5 | 91.7 / 31.4 | 96.8 / 27.7 |

</details>

### Sampled answers: Pulsar 1.1.0 vs Splash 1.3.0 and Pulsar 1.0.0, 12 prompts

Pulsar 1.1.0 (historical release, built on Splash 1.3.0). All three servers ran at the same time, taking turns on each
prompt.

| Engine | tok/s | |
|---|---:|---|
| **Pulsar 1.1.0** | **99.2** | |
| Pulsar 1.0.0 | 100.8 | same speed: 0.98× (95% range 0.96–1.00×) |
| Splash 1.3.0 | 89.0 | Pulsar 1.1.0 is **1.11× faster** (95% range 1.07–1.14×) |

| | Pulsar 1.1.0 | Pulsar 1.0.0 | Splash 1.3.0 |
|---|---:|---:|---:|
| Chat (5 prompts), tok/s | **76.7** | 79.0 | 68.5 |

Time to first token, for each prompt's first request in the run (nothing cached), in seconds:

| Prompt | Pulsar 1.1.0 | Pulsar 1.0.0 | Splash 1.3.0 |
|---|---:|---:|---:|
| code file, 2,247 tokens | 3.1 | 3.2 | 2.7 |
| long context 2, 4,702 tokens | 6.3 | 6.5 | 5.4 |
| long context 1, 6,645 tokens | 8.5 | 8.8 | 7.7 |
| agent, 32,678 tokens | 45.8 | 46.3 | 40.1 |
| code file again (second request, prompt cache) | 0.1 | 0.4 | 0.1 |

Each prompt runs twice, and the second request can reuse the first one's prompt cache, so the first four rows take
the first request of each prompt, and the last row the code file's second request.

Conditions: 2026-10-07, 03:39–04:01 IST, on AC power, Chrome open.

<details>
<summary>Details</summary>

- Settings: temperature 1, top-p 0.95, top-k 20, up to 1,024 tokens, reasoning effort medium, seeds 20261501 and
  20261502. The engines took turns on each prompt, and the client timed each answer.
- tok/s is the mean over prompts of each prompt's mean. A ratio is the geometric mean of the per-prompt ratios, and
  its 95% range is a bootstrap over prompts. In chat, Pulsar 1.1.0 is 1.12× Splash 1.3.0
  and 0.97× Pulsar 1.0.0.
- Pulsar 1.1.0: a release-candidate build with the same GPU kernels as the release, with the official `incoai/Qwen3.8-27B-Splash` package and the Quick
  start flags (`SPLASH_DRAFT_HEAD_IDS`). Neural Engine prefill was on, its default; its startup timing on this Mac kept prefill on the GPU alone, where no split was faster.
- Pulsar 1.0.0: the release package with the same model and flags.
- Splash 1.3.0: the release package, running `mlx-community/Qwen3.8-27B-4bit` (revision 3e6447f) with its DFlash 2
  draft, the same weights as the Splash package. Its defaults stayed on, including the Neural Engine prefill split and
  int8 K/V.
- Each server had a 40K-token context and a 40 GB memory limit.

Per prompt, in tok/s:

| Prompt | Pulsar 1.1.0 | Pulsar 1.0.0 | Splash 1.3.0 |
|---|---:|---:|---:|
| chat 1 | 74.7 | 78.6 | 65.1 |
| chat 2 | 75.6 | 74.8 | 65.8 |
| chat 3 | 77.0 | 81.6 | 68.4 |
| chat 4 | 77.3 | 78.8 | 70.1 |
| chat 5 | 78.8 | 81.4 | 73.2 |
| math | 166.4 | 164.9 | 145.9 |
| code | 153.9 | 150.0 | 127.5 |
| code file | 125.4 | 133.5 | 115.6 |
| agent (32K prompt) | 81.5 | 87.6 | 85.1 |
| multilingual | 92.7 | 90.4 | 82.9 |
| long context 1 | 88.9 | 88.4 | 82.4 |
| long context 2 | 97.7 | 99.7 | 86.0 |

</details>

### Sampled answers: Pulsar 1.0.0 vs Splash 1.3.0, 12 prompts

The same 12 prompts and settings, with the Pulsar 1.0.0 release package against Splash 1.3.0.

| Engine | tok/s | |
|---|---:|---|
| **Pulsar 1.0.0** | **92.5** | |
| Splash 1.3.0 | 82.6 | Pulsar 1.0.0 is **1.12× faster** (95% range 1.09–1.15×) |

In chat (5 prompts), Pulsar 1.0.0 writes 72.3 tok/s against 62.9, 1.15× faster. On the 6 prompts of the tests
below, it writes 109.4 against 97.8.

Conditions: 2026-10-06, 21:24–21:35 IST, on AC power, Chrome and other apps open.

<details>
<summary>Details</summary>

- Settings and the Splash 1.3.0 setup are as in the test above. Both servers ran at the same time, taking turns on
  each prompt.

Per prompt, in tok/s:

| Prompt | Pulsar 1.0.0 | Splash 1.3.0 |
|---|---:|---:|
| chat 1 | 76.7 | 61.8 |
| chat 2 | 69.0 | 60.4 |
| chat 3 | 72.1 | 62.4 |
| chat 4 | 70.1 | 63.3 |
| chat 5 | 73.8 | 66.6 |
| math | 153.4 | 138.4 |
| code | 138.9 | 120.0 |
| code file | 122.5 | 108.6 |
| agent (32K prompt) | 80.6 | 79.4 |
| multilingual | 84.0 | 78.4 |
| long context 1 | 79.3 | 74.6 |
| long context 2 | 90.2 | 77.7 |

</details>

### Pulsar 1.1.0 vs MTPLX, AX Engine, MLX-LM and llama.cpp

Each engine ran side by side with the Pulsar 1.1.0 release package, one pair per session, taking turns on each
prompt: the 6 standard prompts sampled, or 5 of them greedy for AX Engine (it takes prompts of up to 16K tokens, so the
agent task is left out).

| Engine | Answers | Its tok/s | Pulsar 1.1.0 tok/s | Pulsar 1.1.0 is |
|---|---|---:|---:|---|
| MTPLX 2.12.0 (Bare-Speed 4-bit + MTP) | sampled | 65.7 | 118.2 | **1.80× faster** (95% range 1.62–1.97×) |
| AX Engine 7.5.7 (MXFP4 + MTP) | greedy | 38.3 | 119.6 | **3.12× faster** (95% range 2.78–3.48×) |
| MLX-LM 0.31.3 (4-bit) | sampled | 30.9 | 114.9 | **3.72× faster** (95% range 2.93–4.51×) |
| llama.cpp 0.5.0 (Q4_K_M GGUF) | sampled | 26.7 | 110.7 | **4.14× faster** (95% range 3.23–5.07×) |

Conditions: 2026-10-07, 04:33–05:33 IST, on AC power, Chrome and LM Studio open. The Mac was warm ("fair") for most
requests.

<details>
<summary>Details</summary>

- Settings: tools/head2head's request body (temperature 1, top-p 0.95, top-k 20, up to 1,024 tokens, reasoning effort
  medium; temperature 0 for AX Engine), seeds 20261501 and 20261502, the engine order alternating by prompt and seed.
  tok/s is the mean of the per-request client decode speeds; the ratio is of those means, with a 95% bootstrap range.
- Pulsar 1.1.0: the release package, the official `incoai/Qwen3.8-27B-Splash` package and the Quick start flags.
- MTPLX 2.12.0: `Youssofal/Qwen3.8-27B-MTPLX-Bare-Speed`, its server's defaults (04:49–04:55; 22 of 24 requests warm).
- AX Engine 7.5.7: `AutomatosX/AX-Qwen3.8-27B-MLX-AXQ-MXFP4-MTP` with `--mlx-mtp-policy required --speculation-profile
  coding` (05:28–05:33; 20 of 20 requests warm).
- MLX-LM 0.31.3 with mlx 0.32.3: `mlx-community/Qwen3.8-27B-4bit`, the weights Pulsar's package was converted from
  (05:19–05:28; 17 of 24 requests warm).
- llama.cpp 0.5.0 (build 11146, Metal): `lmstudio-community/Qwen3.8-27B-GGUF` Q4_K_M, a 40,960-token context and one
  slot (04:33–04:42; 24 of 24 requests warm).

Per prompt, in tok/s (Pulsar 1.1.0 / the other engine, mean of 2 seeds):

| Prompt | vs MTPLX | vs AX Engine | vs MLX-LM | vs llama.cpp |
|---|---:|---:|---:|---:|
| chat | 78.8 / 50.2 | 77.4 / 32.2 | 78.1 / 30.9 | 70.2 / 27.3 |
| math | 167.7 / 80.1 | 155.4 / 52.0 | 165.0 / 32.4 | 158.1 / 27.5 |
| code | 154.4 / 77.2 | 156.8 / 49.8 | 151.9 / 31.9 | 148.8 / 27.6 |
| code file | 121.3 / 71.8 | 122.8 / 33.2 | 120.6 / 31.5 | 114.4 / 27.0 |
| agent (32K prompt) | 90.5 / 52.9 | | 86.0 / 27.5 | 83.7 / 23.4 |
| multilingual | 96.3 / 61.9 | 85.8 / 24.4 | 88.1 / 31.4 | 89.1 / 27.5 |

</details>

### Qwen3.6-35B-A3B: Pulsar 1.1.0 vs Splash 1.3.0, 6 prompts

| Answers | Pulsar 1.1.0 tok/s | Splash 1.3.0 tok/s | Ratio (95% range) |
|---|---:|---:|---|
| Sampled | 268.1 | 260.9 | 1.03× (1.00–1.05×) |
| Greedy | 299.6 | 276.1 | 1.09× (0.99–1.23×) |

Conditions: 2026-10-07, 05:33–05:36 IST, on AC power, Chrome and LM Studio open, the Mac warm ("fair").

<details>
<summary>Details</summary>

- Both servers ran the official `incoai/Qwen3.6-35B-A3B-Splash` package in one session, taking turns on each prompt,
  with the settings of the test above (temperature 1 and 0).

Per prompt, in tok/s (Pulsar 1.1.0 / Splash 1.3.0, mean of 2 seeds):

| Prompt | Sampled | Greedy |
|---|---:|---:|
| chat | 199.7 / 203.5 | 233.6 / 200.7 |
| math | 351.9 / 333.8 | 362.7 / 374.1 |
| code | 377.5 / 357.4 | 358.9 / 360.3 |
| code file | 270.3 / 262.8 | 385.4 / 275.5 |
| agent (32K prompt) | 166.1 / 168.1 | 192.3 / 185.0 |
| multilingual | 242.9 / 240.0 | 264.5 / 260.9 |

</details>

### Demo videos

Qwen4-35B-A3B videos (M5 Max, 40-core GPU, 2026-12-05; engines in a video ran in the same session, one at a time):

- **Chat ([qwen4-chat.mp4](media/qwen4-chat.mp4)):** Pulsar 1.3.1, Splash 1.7.6 and MLX-LM 0.32.3.dev27 in a chat (unique flavor
  combinations with grapes), one take each, greedy, each engine's own answer. Over the first 387 tokens (clip time and
  decode rate): Pulsar 1.3.1 1.95 s (203 decode tok/s) · Splash 1.7.6 2.30 s (170 decode tok/s) · MLX-LM 0.32.3.dev27
  7.01 s (59 decode tok/s).
- **OpenCode ([qwen4-opencode.mp4](media/qwen4-opencode.mp4)):** Pulsar 1.3.1 and Splash 1.7.6 run turns 3 to 6 of a captured
  OpenCode session (write 3 files, run the tests, run the tool, sum up), temperature 1 as OpenCode sends it. Each
  engine writes its own answers, so the lengths differ: in this pass Pulsar writes 3,154 tokens in 7.50 s wall time,
  Splash 3,489 in 9.51 s. Over all passes, Pulsar is 1.11× per request (95% 1.07–1.16×).
- **Python CLI todo app ([qwen4-app.mp4](media/qwen4-app.mp4)):** Pulsar 1.3.0 and MLX-LM 0.32.3.dev27, greedy. Over the first
  876 tokens of each engine's own answer (clip time and decode rate), Pulsar takes 2.35 s (376 decode tok/s), MLX-LM
  12.75 s (69 decode tok/s).

The two lithos-metal videos show Pulsar 1.1.7 and lithos-metal 0.1.2, each server alone, 3
runs per prompt in ABBA order, greedy (2026-10-14, 05:14–05:32 IST, battery in High Power mode, thermal state nominal at
each start). Tip calculator: 3,000 tokens, Pulsar 19.3 s (156.2 tok/s, the median run), lithos-metal 25.0 s (123.2
tok/s). File edit: each engine's first run, Pulsar 1,894 tokens in 7.1 s (347 tok/s, peak 477), lithos-metal 1,884
tokens in 16.9 s (150 tok/s).

The other videos replay measured token timings in real time. Each engine's server ran alone, one
after another, with greedy answers and 3 runs per prompt (2026-10-07, 04:57–05:14 IST, on AC power, the Mac cool
("nominal") for every run). The prompt for each video was picked by a rule fixed before any run.

| Video | Prompt | Pulsar 1.1.0 | Splash 1.3.0 | MLX-LM |
|---|---|---:|---:|---:|
| Same answer | a Python command-line todo app; all three engines write the same 708 tokens | 3.97 s (184.5 tok/s) | 4.07 s (179.7 tok/s) | 23.1 s (30.8 tok/s) |
| Galaxy app | a one-shot particle-galaxy web app | 3,124 tokens in 20.9 s (150.4 tok/s) | the same 3,124 tokens in 22.1 s (141.2 tok/s) | |
| Code edit | an edit to a pasted 210-line Python file | 8.2 s (315.6 tok/s) | 11.7 s (196.4 tok/s) | 64.5 s (30.9 tok/s) |

<details>
<summary>Details</summary>

- Same answer: the first of 4 prompts whose text matched on all three engines; the median-finish run of each.
- Galaxy app: Splash 1.3.0 reached the 3,500-token limit, so the video compares the time to the same token count. The
  two texts differ from about token 322.
- Code edit: each engine's first run, so no prompt cache was reused. The texts differ from line 4 (1,894 tokens for
  Pulsar 1.1.0, 1,884 for the others).
- Times are from the run each video shows; tok/s is each engine's median decode speed over its 3 runs.

</details>

The tests below ran Pulsar 1.0.0 and its pre-release builds, 2026-09-26 to 2026-09-30.

### Sampled answers vs Splash 1.1.0, 6 prompts

Splash 1.1.0 was the latest Splash on 2026-09-30, the day of this test. Both servers ran at the same time, taking turns
on each prompt, with other apps and servers closed. Pulsar is the released 1.0.0 package.

| Engine | tok/s | |
|---|---:|---|
| **Pulsar** | **123.2** | |
| Splash 1.1.0 | 93.8 | Pulsar is **1.31× faster** (95% range 1.28–1.35×) |

| Task | Pulsar | Splash 1.1.0 | Pulsar is |
|---|---:|---:|---:|
| chat | 80.6 | 57.2 | 1.41× |
| code | 158.8 | 116.8 | 1.36× |
| multilingual | 96.4 | 73.1 | 1.32× |
| math | 172.7 | 132.5 | 1.30× |
| code file | 140.0 | 110.4 | 1.27× |
| agent (32K prompt) | 90.8 | 72.9 | 1.25× |

- Settings: temperature 1, top-p 0.95, top-k 20, up to 1,024 tokens, seeds 20261501 and 20261502; 12 of 12 pairs.

### Sampled answers vs Splash and MTPLX, 6 prompts

We sent the 6 prompts, twice each, to each engine in turn. MTPLX uses MTP, the model's built-in way to guess its next
few tokens.

| Engine | tok/s | |
|---|---:|---|
| **Pulsar** | **123.5** | |
| Splash 1.0.2 | 86.9 | Pulsar is **1.42× faster** |
| MTPLX (4-bit + MTP) | 64.0 | Pulsar is **1.93× faster** |

Conditions: nothing else used the GPU during the run.

<details>
<summary>Details</summary>

- Settings: temperature 1, top-p 0.95, top-k 20, up to 1,024 tokens per answer.
- Seeds 20261501 and 20261502. A seed fixes the random picks, so a run can be repeated.
- The engines took turns on each prompt. The client (the program sending the prompts) timed each answer, and we
  averaged over all requests.
- Builds: a Pulsar 1.0.0 pre-release build of 2026-09-27; Splash 1.0.2 as installed; MTPLX from a local install (Bare-Speed
  4-bit + MTP). This run didn't record the thermal state or whether Chrome was open.

Per prompt, in tok/s:

| Prompt | Pulsar | Splash | MTPLX |
|---|---:|---:|---:|
| math | 163 | 122 | 79 |
| code | 168 | 116 | 76 |
| code file | 133 | 95 | 70 |
| agent | 103 | 70 | 48 |
| Portuguese | 93 | 66 | 62 |
| chat | 81 | 53 | 50 |

</details>

### Reading a long prompt vs MTPLX

Before an engine writes anything, it reads your whole prompt. We timed that step on a new 16.7K-token prompt, three
times on each engine. Speed here is prompt tokens read per second.

| Engine | Prompt tok/s | |
|---|---:|---|
| **Pulsar** | **775** | |
| MTPLX (4-bit + MTP) | 704 | Pulsar is **1.10× faster** |

Conditions: a new prompt each time, so neither engine could reuse earlier work.

<details>
<summary>Details</summary>

- 16,693 prompt tokens. Each request carried a new random string (a nonce). So neither engine could reuse work saved
  from an earlier prompt (no prefix-cache hit).
- Each answer was one token long. The engines took turns.
- Seconds per request: Pulsar 22.37 / 21.60 / 20.69; MTPLX 24.82 / 23.65 / 22.67. The speeds above are the averages.

</details>

### Greedy answers vs AX Engine, 5 prompts

We sent 5 of the prompts, twice each, to Pulsar and to AX Engine 7.5.7. AX takes prompts of up to 16K tokens, so
we left out the long agent task.

| Engine | tok/s | |
|---|---:|---|
| **Pulsar** | **126.0** | |
| AX Engine 7.5.7 (MXFP4 + MTP) | 40.5 | Pulsar is **3.11× faster** |

Conditions: nothing else used the GPU during the run.

<details>
<summary>Details</summary>

- AX model: `AutomatosX/AX-Qwen3.8-27B-MLX-AXQ-MXFP4-MTP`, the only public AX build of this model. MXFP4 is its
  4-bit number format.
- AX flags: `--mlx-mtp-policy required --speculation-profile coding`. AX's own guessing was on, and it kept 92% of its
  guesses.
- Pulsar: a 1.0.0 pre-release build of 2026-09-26. With the long agent task included, Pulsar's greedy average is 120.8.
- AX's answers are shorter and show no written-out reasoning. That changes how long an answer is, not how fast it is
  written.

Per prompt, in tok/s:

| Prompt | Pulsar | AX |
|---|---:|---:|
| chat | 82.6 | 33.9 |
| Portuguese | 93.3 | 25.7 |
| math | 167.2 | 55.6 |
| code | 150.7 | 52.2 |
| code file | 136.2 | 35.2 |

</details>

### Sampled answers vs AX Engine, 5 prompts

The same 5 prompts, once each, with sampled answers.

| Engine | tok/s | |
|---|---:|---|
| **Pulsar** | **115.0** | |
| AX Engine 7.5.7 (MXFP4 + MTP) | 27.9 | Pulsar is **4.12× faster** |

Conditions: as in the greedy run above.

<details>
<summary>Details</summary>

- One seed per prompt.
- AX uses its guessing only for greedy answers. Here it wrote 2,824 of its 2,928 steps without it.

</details>

### Sampled answers vs llama.cpp and MLX-LM, 6 prompts

We ran Pulsar, llama.cpp and MLX-LM side by side. We sent the 6 prompts, twice each, to each engine in turn.

| Engine | tok/s | |
|---|---:|---|
| **Pulsar** | **116.8** | |
| MLX-LM 0.31.3 | 31.2 | Pulsar is **3.74× faster** |
| llama.cpp 0.5.0 | 27.0 | Pulsar is **4.33× faster** |

Conditions: Chrome was open for part of the run, and the Mac was warm ("fair") for most requests.

<details>
<summary>Details</summary>

Setup:

- MLX-LM ran `mlx-community/Qwen3.8-27B-4bit` (4-bit, group 64, 4.50 bits per weight). Pulsar's package was
  converted from these same weights.
- llama.cpp ran `lmstudio-community/Qwen3.8-27B-GGUF` Q4_K_M (4.92 bits per weight). GGUF is llama.cpp's model file
  format, and Q4_K_M is one of its 4-bit types. Of the public Q4_K_M files, this one is closest to 4.5 bits; Qwen
  publishes no official GGUF.
- Versions: llama.cpp 0.5.0 (build 11146, Metal); mlx-lm 0.31.3 with mlx 0.32.3.
- Both ran at their default settings. Neither turns on speculative decoding (draft-and-check) by default. llama.cpp
  used our server's 40,960-token context and one slot (one request at a time).
- MLX-LM's server ignores the request's `reasoning_effort`. So its prompts were 38–42 tokens longer, with the chat
  template's default instruction. That changes the text, not the speed per token.

Results:

- 95% confidence intervals: Pulsar 116.8 [92.7, 142.8]; ratio vs llama.cpp 4.33 [3.46, 5.20], vs MLX-LM 3.74
  [3.01, 4.47].
- Conditions: the Mac was cool ("nominal") for the first 4 requests, then warm ("fair") for 32 of 36. Chrome was open
  for 16 of 36 requests.
- Pulsar: the 1.0.0 pre-release build of 2026-09-29, with the release settings.

Per prompt, in tok/s:

| Prompt | Pulsar | MLX-LM | llama.cpp |
|---|---:|---:|---:|
| chat | 80 | 31 | 28 |
| math | 161 | 33 | 28 |
| code | 150 | 32 | 28 |
| code file | 132 | 32 | 27 |
| agent | 87 | 28 | 24 |
| multilingual | 91 | 32 | 27 |

</details>

### Sampled and greedy answers vs Splash, 6 prompts

We ran the first Splash test again with the same prompts. Then we repeated it with greedy answers.

| Engine | Sampled tok/s | Greedy tok/s | |
|---|---:|---:|---|
| **Pulsar** | **121.0** | **124.8** | |
| Splash 1.0.2 | 86.6 | 90.3 | Pulsar is **1.40×** (sampled) and **1.38×** (greedy) **faster** |

Conditions: Chrome was open, and the Mac ran warm ("fair" thermal state) for most requests.

<details>
<summary>Details</summary>

95% confidence intervals (bootstrap over prompts):

| Answers | Pulsar | Splash | Ratio |
|---|---|---|---|
| Sampled | 121.0 [95.1, 148.9] | 86.6 [67.3, 107.2] | 1.398 [1.343, 1.452] |
| Greedy | 124.8 [98.3, 152.3] | 90.3 [72.2, 108.7] | 1.382 [1.316, 1.457] |

The speed ranges are wide because the prompts range from 54 to 171 tok/s. The ratio compares each prompt with itself,
so its range is narrow.

Per prompt, in tok/s:

| Prompt | Pulsar sampled | Splash sampled | Pulsar greedy | Splash greedy |
|---|---:|---:|---:|---:|
| chat | 81 | 54 | 77 | 59 |
| math | 171 | 122 | 166 | 122 |
| code | 154 | 114 | 169 | 110 |
| code file | 137 | 93 | 139 | 103 |
| agent | 89 | 70 | 99 | 78 |
| multilingual | 94 | 67 | 100 | 70 |

- Builds: the Pulsar 1.0.0 pre-release build of 2026-09-29; Splash 1.0.2 as installed. Both servers
  ran in one session, and all 48 requests completed cleanly.
- In all 12 sampled requests, Splash wrote the same number of tokens as in the first run. So it did the same work
  both times (86.6 vs 86.9 tok/s).
- On two prompts, the greedy text differs from an older Pulsar build. There the text is byte-identical to
  Pulsar's own reference path (1,533/1,533 positions), the path the model check below compares against.

</details>

### Qwen3.6-35B-A3B: sampled and greedy answers vs Splash, 6 prompts

The same test on Splash's other model, Qwen3.6-35B-A3B, against Splash 1.0.2. It is a mixture-of-experts (MoE)
model. It has many small expert blocks and uses only a few of them for each token.

| Engine | Sampled tok/s | Greedy tok/s | |
|---|---:|---:|---|
| **Pulsar** | **271.5** | **271.2** | |
| Splash 1.0.2 | 218.9 | 249.8 | Pulsar is **1.24×** (sampled) and **1.09×** (greedy) **faster** |

Conditions: Chrome was open. The Mac was cool for 30 requests and warm ("fair") for 18.

<details>
<summary>Details</summary>

- Model: `incoai/Qwen3.6-35B-A3B-Splash` (4-bit mixture of experts) with its DFlash 2 draft model.
- Pulsar: the 1.0.0 pre-release build of 2026-09-29, with the release settings.
- In this build, the draft's one-launch K/V math (part 3 of [What's inside](WHATS-INSIDE.md)) covered the 27B's layer
  shapes. On this model it used the regular path, which is also exact. K/V are the keys and values the model stores
  for each earlier token.

95% confidence intervals:

| Answers | Pulsar | Splash | Ratio |
|---|---|---|---|
| Sampled | 271.5 [210.7, 334.9] | 218.9 [173.8, 266.0] | 1.240 [1.201, 1.286] |
| Greedy | 271.2 [214.9, 328.7] | 249.8 [197.8, 301.5] | 1.086 [1.054, 1.118] |

Per prompt, in tok/s:

| Prompt | Pulsar sampled | Splash sampled | Pulsar greedy | Splash greedy |
|---|---:|---:|---:|---:|
| chat | 197 | 159 | 208 | 180 |
| math | 367 | 275 | 348 | 317 |
| code | 379 | 306 | 372 | 334 |
| code file | 283 | 236 | 281 | 268 |
| agent | 180 | 151 | 172 | 159 |
| multilingual | 222 | 186 | 247 | 240 |

</details>

## M5 Pro (16-core GPU, 24 GB)

### 24 GB M5 Pro with a 69K context

We let the GPU use 20 GB with `sudo sysctl iogpu.wired_limit_mb=20480` (it resets on reboot). We ran Pulsar 1.0.0
text-only (`SPLASH_TEXT_ONLY=1`; current flag: `--language-only`), which skips the part of the model that reads images.
We sent one greedy request per prompt.

| Prompt | Pulsar tok/s |
|---|---:|
| math | **78.9** |
| code | **73.3** |
| chat | **39.2** |
| code edit (3.5K-token prompt) | **121.3** |
| agent task (32K-token prompt) | **43.0** |

Context: **69,625 tokens**.

Conditions: on battery, with Chrome and Safari quit. The Mac was warm ("fair") from the third request on.

<details>
<summary>Details</summary>

Memory plan, default settings vs the GPU given 20 GB:

| | Default | 20 GB |
|---|---:|---:|
| Working set: memory macOS lets the GPU use | 18,186 MiB | 20,480 MiB |
| Dynamic budget: memory for the context | 673 MB | 2,668 MB |
| Small draft head (the draft's short word list) | doesn't fit | fits |
| Context | 8,185 tokens | 69,625 tokens |

- Time to first token: math 0.8 s, code 1.1 s, chat 0.5 s, code edit 9.3 s, agent task 103.7 s.
- The code edit and the agent task moved 121 MB and 71 MB of other memory to swap, the disk space macOS uses as
  spare memory. After the agent task, macOS showed memory pressure at "warning".
- Tool calls, end to end including the prompt: code edit 84.3 tok/s, tool-copy 106.7, tool-edit 66.5.
- Exact on the real chip: 5,844/5,844 positions have the same numbers with and without the multi-row checks. A
  multi-row check tests many tokens in one pass.
- Flags: the release defaults plus `SPLASH_TEXT_ONLY=1` and a row logger.

</details>

### 24 GB M5 Pro at default settings

The same Mac with no memory setting changed. Pulsar runs text-only with an 8,185-token context.

| Prompt | Pulsar tok/s |
|---|---:|
| math | **77.6** |
| code | **72.0** |
| chat | **38.5** |

Conditions: on power, with Chrome, Safari and ChatGPT quit. The Mac stayed cool the whole time.

<details>
<summary>Details</summary>

- Tool calls, end to end including the prompt: tool-copy 115.3 tok/s, tool-edit 75.5.
- Exact on the real chip: 2,058/2,058 positions match with and without the multi-row checks. The M5 Pro also matched
  our M5 Max running as if it had 16 GPU cores, position for position.
- Build: a Pulsar 1.0.0 pre-release build with the same memory plan. Its single-request paths match the release on 16 cores.
- The small draft head didn't fit this memory plan, so Pulsar used the full one.
- A separate run with the Mac in normal use (Chrome open, CPU load up to 4.6): 56.6 tok/s sampled, 50.2 greedy.

</details>

## How long a prompt can be (Qwen3.8-27B, Pulsar 1.0.0, 2026-09)

| Setup | Longest context |
|---|---:|
| The model itself | 262,144 tokens |
| Our M5 Max server (configured cap) | 40,960 tokens |
| 24 GB Mac, GPU given 20 GB | 69,625 tokens |
| 24 GB Mac, default settings | 8,185 tokens |

On the M5 Max, we checked Qwen3.8-27B outputs for exactness up to 128K tokens. Newer models (Qwen4-35B-A3B and Muse
Glimmer 1.5) support up to 1,048,576 tokens where memory allows.

## Is the output exact?

The small draft model only guesses. The full model checks every token before it keeps it.

- Greedy answers match the full model on the same verification setup, and sampled answers follow the full model's
  probabilities. Reordered floating-point sums or adaptive verification widths (such as `--verify-rows auto`) can
  change tie-break rounding and wording between runs; pass `--verify-rows all` for a fixed verification width.
- Some GPU kernels add numbers in a different order than Splash. So rounding, and occasionally a token, can differ
  from Splash. Releases are checked with pinned visible answers and teacher-forced top-1 parity gates. Early releases
  passed long-document retrieval tests from 2K to 128K tokens on Qwen3.8-27B.
- Neural Engine prefill is on by default for Qwen3.8-27B since Pulsar 1.1.0, as in Splash 1.3.0. At startup the engine
  times the GPU against a GPU and Neural Engine split, and uses the split only where it is faster. The split reads long
  Qwen3.8-27B prompts with part of each layer's FFN in 8-bit on the Neural Engine. Writing the answer stays on the GPU.
  `--disable-ane` (historically `SPLASH_ANE=0`) runs prefill on the GPU alone.

<details>
<summary>Check it yourself (Pulsar 1.1.4 source checkout)</summary>

In this repository's Pulsar 1.1.4 source checkout (built on Splash 1.3.0), the model check runs Qwen3.8-27B through
prompt reading, answer writing, batching and cache restore, comparing each result with a reference path (~30 s on GPU):

```bash
make -j12 BUILD=build build/engine-tests/model-runtime-oracle
build/engine-tests/model-runtime-oracle build/pulsar.metallib \
  "$HOME/Library/Application Support/Splash/models/incoai/Qwen3.8-27B-Splash"
# last line: model_runtime_oracle_test: PASS
```

</details>
