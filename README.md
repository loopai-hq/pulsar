<!-- Modified by Pulsar. (Splash's original README is docs/SPLASH-README.md.) -->
<h1 align="center">Pulsar</h1>

<p align="center"><b>The fastest way to run Qwen and Inkling on a Mac.</b><br>
Qwen4-35B-A3B edits code at 698 tokens a second on a MacBook Pro: 12× MLX-LM, and 1.11× Splash 1.7.6 per request in a coding agent.<br>
A fork of Inco AI's <a href="https://github.com/incoai/splash">Splash</a>, with faster GPU kernels.</p>

<p align="center">
<a href="https://github.com/loopai-hq/pulsar/releases/latest"><img src="https://img.shields.io/github/v/release/loopai-hq/pulsar?label=release" alt="Latest release"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-blue" alt="Apache 2.0 license"></a>
<img src="https://img.shields.io/badge/Apple%20silicon-M3%20or%20newer-black" alt="Apple silicon, M3 or newer">
<img src="https://img.shields.io/badge/API-OpenAI%20%2B%20Anthropic-555" alt="OpenAI and Anthropic APIs">
</p>

<p align="center"><a href="docs/media/qwen4-edit.mp4"><img src="docs/media/qwen4-edit.webp" width="720" alt="Pulsar 1.3.0 and MLX-LM 0.32.3.dev27 run Qwen4-35B-A3B on the same edit of a pasted 210-line Python file, side by side on an M5 Max. Over the first 1,881 tokens of each engine's own answer, Pulsar takes 3.05 s (707 tok/s), MLX-LM 33.1 s (58 tok/s)."></a><br>
<sub>Qwen4-35B-A3B editing a pasted 210-line file: Pulsar 1.3.0 3.05 s, MLX-LM 0.32.3.dev27 33.1 s (first 1,881 tokens, 707 vs 58 tok/s).
<a href="docs/media/qwen4-edit.mp4">Video</a> · <a href="#videos">More videos</a></sub></p>

- **698 tok/s editing code** with Qwen4-35B-A3B: **12× MLX-LM** on the same prompt (58 tok/s), **5.4×** writing an
  app (377 vs 70 tok/s)
- **1.11× Splash 1.7.6 per request in a coding agent**: Pulsar 1.3.1 replaying an OpenCode session with
  Qwen4-35B-A3B, the agent's 5 requests with tools (2026-12-05, [video](docs/media/qwen4-opencode.mp4))
- **Up to 1.39× faster than Pulsar 1.2.2**: Qwen3.8-27B writes code 1.39× and Inkling 2 Mini 1.29× as fast
- **Four top open models, one command each**: Qwen4-35B-A3B (new), Qwen3.8-27B, Qwen3.6-35B-A3B, Inkling 2 Mini
- **The model's own answers, just sooner**: the full model checks every guessed token before you see it
- **Plugs into your tools**: OpenAI and Anthropic APIs, one-command OpenCode, Claude Code and Codex

## Quick start

Download `pulsar-1.3.0-macos-arm64.tar.gz` from [Releases](https://github.com/loopai-hq/pulsar/releases/latest), then:

```bash
tar -xzf pulsar-1.3.0-macos-arm64.tar.gz && cd pulsar
./pulsar serve --model mlx-community/Qwen4-35B-A3B-4bit-text --language-only
```

Open <http://127.0.0.1:8000> to chat. The server speaks the OpenAI and Anthropic APIs, so most apps can use it as is.

| Model | Command | Download |
|---|---|---|
| [Qwen4-35B-A3B](https://huggingface.co/mlx-community/Qwen4-35B-A3B-4bit-text) | `./pulsar serve --model mlx-community/Qwen4-35B-A3B-4bit-text --language-only` | 31.3 GB + 0.8 GB draft |
| [Qwen3.8-27B](https://huggingface.co/mlx-community/Qwen3.8-27B-4bit) | `./pulsar serve --model mlx-community/Qwen3.8-27B-4bit` | 17.4 GB |
| [Qwen3.6-35B-A3B](https://huggingface.co/mlx-community/Qwen3.6-35B-A3B-4bit) | `./pulsar serve --model mlx-community/Qwen3.6-35B-A3B-4bit` | 20.9 GB |
| [Inkling 2 Mini](https://huggingface.co/mlx-community/Inkling-2-Mini-4bit) | `./pulsar serve --model mlx-community/Inkling-2-Mini-4bit` | 17.3 GB + 1.0 GB draft |

Each model downloads with its DFlash2 draft:
[RadixArk/Qwen4-35B-A3B-Dflash2](https://huggingface.co/RadixArk/Qwen4-35B-A3B-Dflash2),
[incoai/Qwen3.8-27B-DFlash2](https://huggingface.co/incoai/Qwen3.8-27B-DFlash2),
[incoai/Qwen3.6-35B-A3B-DFlash2](https://huggingface.co/incoai/Qwen3.6-35B-A3B-DFlash2),
[incoai/Inkling-2-Mini-DFlash2](https://huggingface.co/incoai/Inkling-2-Mini-DFlash2).

- **First run:** downloads the model and its draft and sets up Python (about 20 seconds). A model's first start also
  prepares its GPU kernels for your Mac, once; later starts are ready in seconds.
- **Qwen4-35B-A3B:** this 4-bit conversion is text only, so its command carries `--language-only`.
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

**Pulsar 1.3.1 in a coding agent:** an OpenCode session with Qwen4-35B-A3B (the agent's 5 requests with tools),
replayed on both engines back to back (2026-12-05, 14:30 to 15:01), 4 passes a run, each run with its own fixed
seeds: per request, Pulsar 1.3.1 (2 runs) is **1.11×** as fast as Splash 1.7.6 (1 run), 95% range 1.07–1.16×, the
geometric mean of the per-request ratios.

| Model | Engine | Its tok/s | Pulsar's tok/s | Pulsar is |
|---|---|---:|---:|---:|
| Qwen4-35B-A3B, chat | Splash 1.7.6 | 197 | 205 | **1.04×** |
| Qwen4-35B-A3B, code | Splash 1.7.6 | 283 | 290 | **1.03×** |
| Qwen3.8-27B | lithos-metal 0.1.2 | 81.6 | 115.2 | **1.42×** |
| Qwen3.8-27B | Splash 1.3.0 | 86.5 | 98.6 | **1.13×** |
| Qwen3.8-27B | MTPLX | 64.9 | 125.0 | **1.93×** |
| Qwen3.8-27B | AX Engine | 38.3 | 123.2 | **3.22×** |
| Qwen3.8-27B | MLX-LM | 31.4 | 129.5 | **4.12×** |
| Qwen3.8-27B | llama.cpp | 27.5 | 122.3 | **4.45×** |
| Inkling 2 Mini, code | MTPLX 2.13.1 | 81.9 | 104.3 | **1.27×** |

Qwen4 rows: Pulsar 1.3.0 against the same engine with Pulsar's changes off (Splash 1.7.6), step by step in one
process, with identical tokens (2026-12-05). The other rows ran earlier Pulsar versions (1.1.5 to 1.2.0), each engine
on its own prompts, so compare within a row; Pulsar 1.3.0 writes code 1.39× as fast as 1.2.2 on Qwen3.8-27B. Every
session, prompt and setting: [docs/BENCHMARKS.md](docs/BENCHMARKS.md).

## How it works

A model writes one token (a word or part of one) at a time. Pulsar pairs it with a small draft model that guesses the
next few tokens; the full model checks all the guesses in one step and keeps the ones it agrees with. When an answer
repeats your input, like an edit to a pasted file, guesses also come straight from the prompt.

Pulsar 1.3.1 runs on Splash 1.7.6 and adds faster GPU kernels, tuned by measurement on an M5 Max. On Qwen4-35B-A3B,
1.3.0's four kernel changes take 4.2% off each step in chat and 2.5% in code with the same tokens; 1.3.1 adds more GPU
kernel and drafting changes on top of them. Details:
[docs/WHATS-INSIDE.md](docs/WHATS-INSIDE.md) and [docs/SWITCHES.md](docs/SWITCHES.md).

## Videos

Real-time replays of measured token timings on an M5 Max (40-core GPU). Pulsar 1.3.1 in OpenCode comes first (2026-12-05,
temperature 1, as OpenCode sends it), then Pulsar 1.3.0 (2026-12-05) and Pulsar 1.1.9 (November 2026), greedy. Engines
in a video ran in the same session, one at a time.

<table>
<tr>
<td width="50%"><a href="docs/media/qwen4-opencode.mp4"><img src="docs/media/qwen4-opencode.webp" alt="Pulsar 1.3.1 and Splash 1.7.6 run turns 3 to 6 of a captured OpenCode session with Qwen4-35B-A3B: write 3 files, run the tests, run the tool, sum up. Each engine writes its own answers, so the lengths differ: in this pass Pulsar writes 3,154 tokens in 7.50 s, Splash 3,489 in 9.51 s."></a><br>
<sub>Qwen4-35B-A3B in OpenCode, turns 3-6 (write 3 files, run the tests and the tool, sum up), one pass: Pulsar 1.3.1 · Splash 1.7.6. Over all passes, Pulsar is 1.11× per request (95% 1.07–1.16×)</sub></td>
<td width="50%"><a href="docs/media/qwen4-opencode-last.mp4"><img src="docs/media/qwen4-opencode-last.webp" alt="Pulsar 1.3.1 and Splash 1.7.6 run the last turn of the same OpenCode session, a 39,727-token context, where the agent sums up what it wrote. Over the first 410 tokens of each engine's own answer, Pulsar takes 1.71 s, Splash 2.01 s."></a><br>
<sub>The same session's last turn (39,727-token context, the agent sums up), one pass: Pulsar 1.3.1 1.71 s · Splash 1.7.6 2.01 s (first 410 tokens)</sub></td>
</tr>
<tr>
<td width="50%"><a href="docs/media/qwen4-app.mp4"><img src="docs/media/qwen4-app.webp" alt="Pulsar 1.3.0 and MLX-LM 0.32.3.dev27 run Qwen4-35B-A3B on the same prompt, a Python CLI todo app. Over the first 876 tokens of each engine's own answer, Pulsar takes 2.35 s (376 tok/s), MLX-LM 12.75 s (69 tok/s)."></a><br>
<sub>Qwen4-35B-A3B writing a Python app: Pulsar 1.3.0 2.35 s · MLX-LM 0.32.3.dev27 12.75 s (first 876 tokens; 376 vs 69 tok/s)</sub></td>
<td width="50%"><a href="docs/media/q38-edit.mp4"><img src="docs/media/q38-edit.webp" alt="Pulsar 1.3.0 and MLX-LM 0.32.3.dev27 run Qwen3.8-27B on the same edit of a pasted 210-line Python file. Over the first 1,884 tokens of each engine's own answer, Pulsar takes 6.74 s (334 tok/s), MLX-LM 61.98 s (31 tok/s)."></a><br>
<sub>Qwen3.8-27B editing a pasted file: Pulsar 1.3.0 6.74 s · MLX-LM 0.32.3.dev27 61.98 s (first 1,884 tokens; 334 vs 31 tok/s)</sub></td>
</tr>
<tr>
<td width="50%"><a href="docs/media/q38-app.mp4"><img src="docs/media/q38-app.webp" alt="Pulsar 1.3.0 and MLX-LM 0.32.3.dev27 run Qwen3.8-27B on the same prompt, a Python CLI todo app. Over the first 708 tokens of each engine's own answer, Pulsar takes 3.96 s (182 tok/s), MLX-LM 22.54 s (32 tok/s)."></a><br>
<sub>Qwen3.8-27B writing a Python app: Pulsar 1.3.0 3.96 s · MLX-LM 0.32.3.dev27 22.54 s (first 708 tokens; 182 vs 32 tok/s)</sub></td>
<td width="50%"><a href="docs/media/lithos-edit.mp4"><img src="docs/media/lithos-edit.webp" alt="Pulsar 1.1.9 and lithos-metal 0.1.2 edit the same pasted 210-line Python file. Over the first 1,884 tokens, Pulsar takes 7.2 s, lithos-metal 18.7 s."></a><br>
<sub>Editing a pasted file: Pulsar 1.1.9 7.2 s · lithos-metal 0.1.2 18.7 s (first 1,884 tokens; 340 vs 132 tok/s)</sub></td>
</tr>
<tr>
<td width="50%"><a href="docs/media/code-edit.mp4"><img src="docs/media/code-edit.webp" alt="Pulsar 1.1.9, Splash 1.6.0 and MLX-LM 0.31.3 edit the same pasted 210-line Python file. Over the first 1,884 tokens, Pulsar takes 7.0 s, Splash 11.7 s, MLX-LM 67.2 s."></a><br>
<sub>Editing a pasted file: Pulsar 7.0 s · Splash 1.6.0 11.7 s · MLX-LM 67.2 s (first 1,884 tokens; 351 vs 194 vs 29 tok/s)</sub></td>
<td width="50%"><a href="docs/media/speed-race.mp4"><img src="docs/media/speed-race.webp" alt="Pulsar 1.1.9, Splash 1.6.0 and MLX-LM 0.31.3 write a Python todo app. Over the first 708 tokens, Pulsar takes 3.84 s, Splash 4.22 s, MLX-LM 24.5 s."></a><br>
<sub>A small Python app: Pulsar 3.84 s · Splash 1.6.0 4.22 s · MLX-LM 24.5 s (first 708 tokens; 188 vs 171 vs 29 tok/s)</sub></td>
</tr>
<tr>
<td width="50%"><a href="docs/media/galaxy-app.mp4"><img src="docs/media/galaxy-app.webp" alt="Pulsar 1.1.9 and Splash 1.6.0 write a particle-galaxy app, the same 3,759-token answer. Pulsar takes 24.7 s, Splash 27.3 s. Then the galaxy Pulsar wrote runs."></a><br>
<sub>A particle-galaxy app in one shot: Pulsar 24.7 s, Splash 1.6.0 27.3 s (the same 3,759-token answer), then the app runs</sub></td>
<td width="50%"><a href="docs/media/moe-chat.mp4"><img src="docs/media/moe-chat.webp" alt="Pulsar 1.1.9 and Pulsar 1.1.8 run Qwen3.6-35B-A3B on the same chat prompt. Each writes 1,024 tokens; 1.1.9 at 284 tok/s, 1.1.8 at 273 tok/s."></a><br>
<sub>Qwen3.6-35B-A3B chat: 1,024 tokens at 284 tok/s (Pulsar 1.1.9) vs 273 (1.1.8)</sub></td>
</tr>
</table>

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
[thinkingmachines](https://huggingface.co/thinkingmachines) for Inkling 2 Mini; and to mlx-community for the 4-bit
conversions. Splash's own README is [docs/SPLASH-README.md](docs/SPLASH-README.md). Third-party code keeps
its own license ([THIRD_PARTY_NOTICES](THIRD_PARTY_NOTICES)). Files changed from Splash say "Modified by Pulsar."; the
full list is in [docs/CHANGED-FILES.md](docs/CHANGED-FILES.md).
