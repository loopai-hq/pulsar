<!-- Modified by Pulsar. (Splash's original README is docs/SPLASH-README.md.) -->
<h1 align="center">Pulsar</h1>

<p align="center"><b>The fastest way to run Qwen, Inkling and Muse Glimmer on a Mac.</b><br>
Qwen4-35B-A3B edits code at 698 tokens a second on a MacBook Pro: 12× MLX-LM, and 1.11× Splash 1.7.6 per request in a coding agent.<br>
New: Muse Glimmer 1.5 chats at 72 to 121 tok/s and edits code at 145 to 156 tok/s on an M5 Max, where Meta publishes 50 to 55.6.<br>
A fork of Inco AI's <a href="https://github.com/incoai/splash">Splash</a>, with faster GPU kernels.</p>

<p align="center">
<a href="https://github.com/loopai-hq/pulsar/releases/latest"><img src="https://img.shields.io/github/v/release/loopai-hq/pulsar?label=release" alt="Latest release"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-blue" alt="Apache 2.0 license"></a>
<img src="https://img.shields.io/badge/Apple%20silicon-M3%20or%20newer-black" alt="Apple silicon, M3 or newer">
<img src="https://img.shields.io/badge/API-OpenAI%20%2B%20Anthropic-555" alt="OpenAI and Anthropic APIs">
</p>

<p align="center"><a href="docs/media/qwen4-chat.mp4"><img src="docs/media/qwen4-chat.webp" width="720" alt="Pulsar 1.3.1, Splash 1.7.6 and MLX-LM 0.32.3.dev27 answer the same chat prompt (unique flavor combinations with grapes) with Qwen4-35B-A3B on an M5 Max, one take each, greedy, replayed side by side. Each engine writes its own answer. Over the first 387 tokens, Pulsar takes 1.95 s (203 tok/s), Splash 2.30 s (170 tok/s), MLX-LM 7.01 s (59 tok/s)."></a><br>
<sub>Qwen4-35B-A3B in a chat, one take each (2026-12-05), greedy, each engine's own answer: Pulsar 1.3.1 1.95 s · Splash 1.7.6 2.30 s · MLX-LM 0.32.3.dev27 7.01 s (first 387 tokens; 203, 170 and 59 tok/s).
<a href="docs/media/qwen4-chat.mp4">Video</a> · <a href="#videos">More videos</a></sub></p>

- **698 tok/s editing code** with Qwen4-35B-A3B: **12× MLX-LM** on the same prompt (58 tok/s), **5.4×** writing an
  app (377 vs 70 tok/s)
- **1.11× Splash 1.7.6 per request in a coding agent**: Pulsar 1.3.1 replaying an OpenCode session with
  Qwen4-35B-A3B, the agent's 5 requests with tools (2026-12-05, [video](docs/media/qwen4-opencode.mp4))
- **The 1.3 engine writes code up to 1.39× as fast as Pulsar 1.2.2**: Splash 1.7.6, which Pulsar 1.3 is built on,
  1.39× on Qwen3.8-27B and 1.29× on Inkling 2 Mini (2026-12-04)
- **Five top open models, one command each**: Muse Glimmer 1.5 (new), Qwen4-35B-A3B, Qwen3.8-27B, Qwen3.6-35B-A3B,
  Inkling 2 Mini
- **The model's own answers, just sooner**: the full model checks every guessed token before you see it
- **Plugs into your tools**: OpenAI and Anthropic APIs, one-command OpenCode, Claude Code and Codex

**New in 1.4.0 (2026-12-19):** Meta's Muse Glimmer 1.5 (30B, text) with its DFlash2 draft: chat at 72 to 121 tok/s
and code edits at 145 to 156 tok/s on an M5 Max ([table](#muse-glimmer-15)). Also in it: 1.3.2's fix for Qwen4-35B-A3B on M3 and M4 Macs
([#1](https://github.com/loopai-hq/pulsar/issues/1), [#2](https://github.com/loopai-hq/pulsar/issues/2)).
[Release notes](https://github.com/loopai-hq/pulsar/releases/tag/v1.4.0)

## Quick start

Download `pulsar-1.4.0-macos-arm64.tar.gz` from [Releases](https://github.com/loopai-hq/pulsar/releases/latest), then:

```bash
tar -xzf pulsar-1.4.0-macos-arm64.tar.gz && cd pulsar
./pulsar serve --model mlx-community/Qwen4-35B-A3B-4bit-text --language-only
```

Open <http://127.0.0.1:8000> to chat. The server speaks the OpenAI and Anthropic APIs, so most apps can use it as is.

| Model | Command | Download |
|---|---|---|
| [Muse Glimmer 1.5 30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-INT4) | `./pulsar serve --model meta-models/Muse-Glimmer-1.5-30B-INT4` | 16.0 GB + 1.8 GB draft |
| [Qwen4-35B-A3B](https://huggingface.co/mlx-community/Qwen4-35B-A3B-4bit-text) | `./pulsar serve --model mlx-community/Qwen4-35B-A3B-4bit-text --language-only` | 31.3 GB + 0.8 GB draft |
| [Qwen3.8-27B](https://huggingface.co/mlx-community/Qwen3.8-27B-4bit) | `./pulsar serve --model mlx-community/Qwen3.8-27B-4bit` | 17.4 GB |
| [Qwen3.6-35B-A3B](https://huggingface.co/mlx-community/Qwen3.6-35B-A3B-4bit) | `./pulsar serve --model mlx-community/Qwen3.6-35B-A3B-4bit` | 20.9 GB |
| [Inkling 2 Mini](https://huggingface.co/mlx-community/Inkling-2-Mini-4bit) | `./pulsar serve --model mlx-community/Inkling-2-Mini-4bit` | 17.3 GB + 1.0 GB draft |

Each model downloads with its DFlash2 draft:
[meta-models/Muse-Glimmer-1.5-30B-INT4-assistant](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-INT4-assistant),
[RadixArk/Qwen4-35B-A3B-Dflash2](https://huggingface.co/RadixArk/Qwen4-35B-A3B-Dflash2),
[incoai/Qwen3.8-27B-DFlash2](https://huggingface.co/incoai/Qwen3.8-27B-DFlash2),
[incoai/Qwen3.6-35B-A3B-DFlash2](https://huggingface.co/incoai/Qwen3.6-35B-A3B-DFlash2),
[incoai/Inkling-2-Mini-DFlash2](https://huggingface.co/incoai/Inkling-2-Mini-DFlash2).

- **First run:** downloads the model and its draft and sets up Python (about 20 seconds). A model's first start also
  prepares its GPU kernels for your Mac, once; later starts are ready in seconds.
- **Qwen4-35B-A3B:** this 4-bit conversion is text only, so its command carries `--language-only`.
- **Muse Glimmer 1.5:** text in, text out for now; Pulsar answers image input with a clear error.
- **Inkling 2 Mini** reasons before it answers, even with `"reasoning_effort": "none"`: give it `max_tokens` 2048 or more.
- **24 GB Mac:** run `sudo sysctl iogpu.wired_limit_mb=20480` once (it lasts until a restart) and add `--language-only`.
- **Downloaded with a browser or AirDrop:** run `/usr/bin/xattr -dr com.apple.quarantine .` in the `pulsar` folder first.

### Use it with a coding agent

Leave the server running and, in a second terminal in the `pulsar` folder:

```bash
./pulsar opencode    # or: ./pulsar claude / ./pulsar codex / ./pulsar hermes
```

The agent opens already connected. Other apps can use `http://127.0.0.1:8000/v1` (OpenAI) or
`http://127.0.0.1:8000` (Anthropic) with the model name you served. An agent skill that installs, starts and stops
Pulsar is in [`.claude/skills/pulsar`](.claude/skills/pulsar/SKILL.md): copy it to `~/.claude/skills/` (or
`~/.agents/skills/` for Codex) to use it anywhere.

## Performance

MacBook Pro, M5 Max (40-core GPU, 128 GB). Each pair ran in one session, taking turns on the same prompts.

### Muse Glimmer 1.5

Pulsar 1.4.0 with Meta's INT4 model and DFlash2 draft, 16 guessed tokens checked a step (2026-12-19, the installed
download, greedy, reasoning effort xhigh, one run per cell, tok/s from first token to done):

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

### Qwen and Inkling

**Pulsar 1.3.1 in a coding agent:** an OpenCode session with Qwen4-35B-A3B (the agent's 5 requests with tools),
replayed on both engines back to back (2026-12-05, 14:30 to 15:01), 4 passes a run, each run with its own fixed
seeds: per request, Pulsar 1.3.1 (2 runs) is **1.11×** as fast as Splash 1.7.6 (1 run), 95% range 1.07–1.16×, the
geometric mean of the per-request ratios.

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

Coding agent row: Pulsar 1.3.1 in the OpenCode session above, each engine's mean tok/s per request, the geometric mean
over the 5 requests. Qwen4 chat and code rows: Pulsar 1.3.0 against the same engine with Pulsar's changes off
(Splash 1.7.6), step by step in one process, with identical tokens (2026-12-05). The other rows ran earlier Pulsar versions (1.1.5 to 1.2.0), each engine
on its own prompts, so compare within a row; Splash 1.7.6, the engine Pulsar 1.3 is built on, writes code 1.39× as fast as
Pulsar 1.2.2 on Qwen3.8-27B (2026-12-04). Every
session, prompt and setting: [docs/BENCHMARKS.md](docs/BENCHMARKS.md).

### Several requests at once

Total tok/s with Qwen4-35B-A3B, Pulsar 1.3.1 vs Splash 1.7.6:

| | 1 at a time | 2 at once | 4 at once | 8 at once |
|---|---:|---:|---:|---:|
| Writing code | 283 vs 208 (**1.36×**) | 400 vs 307 (**1.30×**) | 516 vs 436 (**1.18×**) | 651 vs 575 (**1.13×**) |
| Editing a pasted file | 370 vs 309 (**1.20×**) | | 602 vs 554 (**1.09×**) | |
| Coding agent | 223 vs 213 (**1.05×**) | | | 437 vs 411 (**1.06×**) |

Each engine as served with `--max-concurrent-requests 8` (the default is 4) and Qwen's defaults (temperature 1.0,
top_p 0.95, top_k 20, thinking on), writing its own answers; total tok/s is all output tokens over all wall time, the
median of 2 runs (coding agent 1 at a time: 1 run), the two engines in separate runs 15 minutes apart (2026-12-05). The
code row above (1.03×) times both engines on identical tokens, so it shows the kernels alone; this table runs each
engine as served, its own answers and drafting included: writing code one request at a time, Pulsar kept 3.64 tokens a
step at 12.8 ms a step, Splash 3.46 at 16.5 ms.

## How it works

A model writes one token (a word or part of one) at a time. Pulsar pairs it with a small draft model that guesses the
next few tokens; the full model checks all the guesses in one step and keeps the ones it agrees with. When an answer
repeats your input, like an edit to a pasted file, guesses also come straight from the prompt.

Pulsar 1.3.1 runs on Splash 1.7.6 and adds faster GPU kernels, tuned by measurement on an M5 Max. On Qwen4-35B-A3B,
1.3.0's four kernel changes take 4.2% off each step in chat and 2.5% in code with the same tokens; 1.3.1 adds more GPU
kernel and drafting changes on top of them. Details:
[docs/WHATS-INSIDE.md](docs/WHATS-INSIDE.md) and [docs/SWITCHES.md](docs/SWITCHES.md).

## Videos

Real-time replays of measured token timings on an M5 Max (40-core GPU); engines in a video ran in the same session,
one at a time. The video at the top: Pulsar 1.3.1, Splash 1.7.6 and MLX-LM 0.32.3.dev27 in a chat (2026-12-05),
greedy, one take each. Below: Pulsar 1.3.1 and Splash 1.7.6 in OpenCode (2026-12-05), temperature 1 as OpenCode sends
it; then Pulsar 1.3.0 and MLX-LM (2026-12-05), greedy.

<p align="center"><a href="docs/media/qwen4-opencode.mp4"><img src="docs/media/qwen4-opencode.webp" width="720" alt="Pulsar 1.3.1 and Splash 1.7.6 run turns 3 to 6 of a captured OpenCode session with Qwen4-35B-A3B, side by side on an M5 Max: write 3 files, run the tests, run the tool, sum up. Each engine writes its own answers, so the lengths differ: in this pass Pulsar writes 3,154 tokens in 7.50 s, Splash 3,489 in 9.51 s."></a><br>
<sub>Qwen4-35B-A3B in OpenCode, turns 3-6 (write 3 files, run the tests and the tool, sum up), one pass: Pulsar 1.3.1 · Splash 1.7.6. Over all passes, Pulsar is 1.11× per request (95% 1.07–1.16×).</sub></p>

<p align="center"><a href="docs/media/qwen4-app.mp4"><img src="docs/media/qwen4-app.webp" width="720" alt="Pulsar 1.3.0 and MLX-LM 0.32.3.dev27 run Qwen4-35B-A3B on the same prompt, a Python CLI todo app. Over the first 876 tokens of each engine's own answer, Pulsar takes 2.35 s (376 tok/s), MLX-LM 12.75 s (69 tok/s)."></a><br>
<sub>Qwen4-35B-A3B writing a Python app: Pulsar 1.3.0 2.35 s · MLX-LM 0.32.3.dev27 12.75 s (first 876 tokens; 376 vs 69 tok/s)</sub></p>

## Requirements

| | |
|---|---|
| Mac | Apple silicon, M3 or newer (tested on M5 Max and M5 Pro) |
| macOS | 26.4 or later |
| Memory | 24 GB or more for Qwen3.8-27B |
| Python | 3.12 to 3.14 |

## Credits and license

Apache License 2.0 ([LICENSE](LICENSE), [NOTICE](NOTICE)). The download includes LICENSE, NOTICE and
THIRD_PARTY_NOTICES. If you build on Pulsar, keep the NOTICE file and credit Pulsar. This repository holds the source of
Pulsar 1.1.4 (building it needs the full Xcode app); newer versions ship as the prebuilt download. Pulsar was called
fastkernel until version 1.1.3.

Thank you to [Inco AI](https://github.com/incoai) for [Splash](https://github.com/incoai/splash), the engine Pulsar is
built on, and for the DFlash 2 draft models and model packages Pulsar runs; to
[RadixArk](https://huggingface.co/RadixArk) for the Qwen4-35B-A3B draft; to the Qwen team for the Qwen models; to
[thinkingmachines](https://huggingface.co/thinkingmachines) for Inkling 2 Mini; to [Meta](https://huggingface.co/meta-models) for Muse Glimmer 1.5 and its draft; and to mlx-community for the 4-bit
conversions. Splash's own README is [docs/SPLASH-README.md](docs/SPLASH-README.md). Third-party code keeps
its own license ([THIRD_PARTY_NOTICES](THIRD_PARTY_NOTICES)). Files changed from Splash say "Modified by Pulsar."; the
full list is in [docs/CHANGED-FILES.md](docs/CHANGED-FILES.md).
