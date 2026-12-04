<!-- Modified by Pulsar. (Splash's original README is docs/SPLASH-README.md.) -->
<h1 align="center">Pulsar</h1>

<p align="center"><b>The fastest way to run Qwen and Inkling on a Mac.</b><br>
Qwen4-35B-A3B writes code at 290 tokens a second on a MacBook Pro: over 4× stock MLX, and faster than Splash 1.7.6.<br>
A fork of Inco AI's <a href="https://github.com/incoai/splash">Splash</a>, with faster GPU kernels.</p>

<p align="center">
<a href="https://github.com/loopai-hq/pulsar/releases/latest"><img src="https://img.shields.io/github/v/release/loopai-hq/pulsar?label=release" alt="Latest release"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-blue" alt="Apache 2.0 license"></a>
<img src="https://img.shields.io/badge/Apple%20silicon-M3%20or%20newer-black" alt="Apple silicon, M3 or newer">
<img src="https://img.shields.io/badge/API-OpenAI%20%2B%20Anthropic-555" alt="OpenAI and Anthropic APIs">
</p>

<p align="center"><a href="docs/media/lithos-edit.mp4"><img src="docs/media/lithos-edit.webp" width="720" alt="Pulsar 1.1.9 and lithos-metal 0.1.2 edit the same pasted 210-line Python file. Over the first 1,884 tokens, Pulsar takes 7.2 s, lithos-metal 18.7 s."></a><br>
<sub>Editing a pasted 210-line file: Pulsar 1.1.9 7.2 s, lithos-metal 0.1.2 18.7 s (first 1,884 tokens, 340 vs 132 tok/s).
<a href="docs/media/lithos-edit.mp4">Video</a> · <a href="#videos">More videos</a></sub></p>

- 🚀 **290 tok/s writing code** with Qwen4-35B-A3B: **4.3× stock MLX** (67 tok/s on the same prompt) and faster than
  Splash 1.7.6 (1.03× writing code, 1.04× chatting, the same tokens)
- ⚡ **Up to 1.39× faster than Pulsar 1.2.2**: Qwen3.8-27B writes code 1.39× and Inkling 2 Mini 1.29× as fast
- 🧠 **Four top open models, one command each**: Qwen4-35B-A3B (new), Qwen3.8-27B, Qwen3.6-35B-A3B, Inkling 2 Mini
- ✅ **The model's own answers, just sooner**: the full model checks every guessed token before you see it
- 🔌 **Plugs into your tools**: OpenAI and Anthropic APIs, one-command OpenCode, Claude Code and Codex

## Quick start

Download `pulsar-1.3.0-macos-arm64.tar.gz` from [Releases](https://github.com/loopai-hq/pulsar/releases/latest), then:

```bash
tar -xzf pulsar-1.3.0-macos-arm64.tar.gz && cd pulsar
./pulsar serve --model mlx-community/Qwen4-35B-A3B-4bit-text --language-only
```

Open <http://127.0.0.1:8000> to chat. The server speaks the OpenAI and Anthropic APIs, so most apps can use it as is.

| Model | Command | Disk |
|---|---|---|
| Qwen4-35B-A3B | `./pulsar serve --model mlx-community/Qwen4-35B-A3B-4bit-text --language-only` | 31.3 GB + 0.8 GB draft |
| Qwen3.8-27B | `./pulsar serve --model mlx-community/Qwen3.8-27B-4bit` | 17.4 GB |
| Qwen3.6-35B-A3B | `./pulsar serve --model mlx-community/Qwen3.6-35B-A3B-4bit` | 20.9 GB |
| Inkling 2 Mini | `./pulsar serve --model mlx-community/Inkling-2-Mini-4bit` | 17.3 GB + 1.0 GB draft |

The first run downloads the model and its draft and spends about 20 seconds setting up Python. A model's first start
also prepares Pulsar's GPU kernels for your Mac, once; later starts are ready in seconds.

- **Qwen4-35B-A3B** drafts with RadixArk's DFlash2,
  [RadixArk/Qwen4-35B-A3B-Dflash2](https://huggingface.co/RadixArk/Qwen4-35B-A3B-Dflash2). This 4-bit conversion is
  text only, so its command carries `--language-only`.
- **Inkling 2 Mini** drafts with Inco AI's DFlash2,
  [incoai/Inkling-2-Mini-DFlash2](https://huggingface.co/incoai/Inkling-2-Mini-DFlash2). It reasons before it answers,
  even with `"reasoning_effort": "none"`, so give it room (`max_tokens` 2048 or more).
- **24 GB Mac:** run `sudo sysctl iogpu.wired_limit_mb=20480` once (it lasts until a restart), and add
  `--language-only` to the serve command.
- **Downloaded with a browser or AirDrop:** run `/usr/bin/xattr -dr com.apple.quarantine .` in the `pulsar` folder first.

### Use it with a coding agent

Leave the server running, open a second terminal in the `pulsar` folder and run:

```bash
./pulsar opencode    # or: ./pulsar claude / ./pulsar codex / ./pulsar hermes
```

The agent opens already connected. Other apps can use `http://127.0.0.1:8000/v1` (OpenAI) or
`http://127.0.0.1:8000` (Anthropic) with the model name you served.

An agent skill that installs, starts and stops Pulsar is in [`.claude/skills/pulsar`](.claude/skills/pulsar/SKILL.md).
Claude Code and OpenCode pick it up in this folder; copy it to `~/.claude/skills/` (or `~/.agents/skills/` for Codex)
to use it anywhere.

## Performance

MacBook Pro, M5 Max (40-core GPU, 128 GB). Each pair ran in one session, taking turns on the same prompts.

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

Qwen4-35B-A3B rows: Pulsar 1.3.0 (2026-12-05), step by step in one process against the same engine with Pulsar's
changes off (Splash 1.7.6), with identical tokens. The rows below them ran earlier Pulsar versions: Qwen3.8-27B Pulsar
1.1.7 (2026-10-14), the Splash and MTPLX rows Pulsar 1.1.5 (2026-10-10), Inkling 2 Mini Pulsar 1.2.0 (2026-11-24); each
engine ran its own prompt set, so compare within a row. Pulsar 1.3.0 is faster again: it writes code 1.39× as fast as
Pulsar 1.2.2 with Qwen3.8-27B and 1.29× with Inkling 2 Mini, and keeps 1.2.2's speed with Qwen3.6-35B-A3B (temperature 0,
one session, 2026-12-04), where Pulsar 1.1.9 wrote 326 tok/s on average across 12 prompts (greedy, 2026-11-10).

Every session, prompt and setting: [docs/BENCHMARKS.md](docs/BENCHMARKS.md). What changed in each version:
[Releases](https://github.com/loopai-hq/pulsar/releases).

## How it works

A model writes one token (a word or part of one) at a time. Pulsar pairs it with a small draft model that guesses the
next few tokens; the full model checks all the guesses in one step and keeps the ones it agrees with. When an answer
repeats your input, like an edit to a pasted file, guesses also come straight from the prompt.

Pulsar 1.3.0 runs on Splash 1.7.6 and adds faster GPU kernels, tuned by measurement on an M5 Max. On Qwen4-35B-A3B
they take 4.2% off each step in chat and 2.5% in code, with the same tokens.

What each part does: [docs/WHATS-INSIDE.md](docs/WHATS-INSIDE.md). Pulsar's switches:
[docs/SWITCHES.md](docs/SWITCHES.md).

## Videos

Real-time replays of measured token timings: Pulsar 1.1.9 on an M5 Max (40-core GPU), greedy, 2026-11-10. Engines in
a video ran in the same session.

<p align="center"><a href="docs/media/lithos-tip.mp4"><img src="docs/media/lithos-tip.webp" width="720" alt="Pulsar 1.1.9 and lithos-metal 0.1.2 answer lithos-metal's launch-video prompt, a tip calculator. Pulsar writes 3,000 tokens in 19.9 s, lithos-metal in 25.1 s."></a><br>
<sub>lithos-metal's own launch-video prompt: Pulsar writes 3,000 tokens in 19.9 s (151 tok/s), lithos-metal 0.1.2 in
25.1 s (120 tok/s). <a href="docs/media/lithos-tip.mp4">Video</a></sub></p>

<p align="center"><a href="docs/media/code-edit.mp4"><img src="docs/media/code-edit.webp" width="720" alt="Pulsar 1.1.9, Splash 1.6.0 and MLX-LM 0.31.3 edit the same pasted 210-line Python file. Over the first 1,884 tokens, Pulsar takes 7.0 s, Splash 11.7 s, MLX-LM 67.2 s."></a><br>
<sub>Editing a pasted file: Pulsar 7.0 s · Splash 1.6.0 11.7 s · MLX-LM 67.2 s (first 1,884 tokens; 351 vs 194 vs
29 tok/s). <a href="docs/media/code-edit.mp4">Video</a></sub></p>

<p align="center"><a href="docs/media/speed-race.mp4"><img src="docs/media/speed-race.webp" width="720" alt="Pulsar 1.1.9, Splash 1.6.0 and MLX-LM 0.31.3 write a Python todo app. Over the first 708 tokens, Pulsar takes 3.84 s, Splash 4.22 s, MLX-LM 24.5 s."></a><br>
<sub>A small Python app: Pulsar 3.84 s · Splash 1.6.0 4.22 s · MLX-LM 24.5 s (first 708 tokens; 188 vs 171 vs
29 tok/s). <a href="docs/media/speed-race.mp4">Video</a></sub></p>

<p align="center"><a href="docs/media/galaxy-app.mp4"><img src="docs/media/galaxy-app.webp" width="720" alt="Pulsar 1.1.9 and Splash 1.6.0 write a particle-galaxy app, the same 3,759-token answer. Pulsar takes 24.7 s, Splash 27.3 s. Then the galaxy Pulsar wrote runs."></a><br>
<sub>A particle-galaxy app in one shot: Pulsar 24.7 s, Splash 1.6.0 27.3 s (the same 3,759-token answer), then the app
runs. <a href="docs/media/galaxy-app.mp4">Video</a></sub></p>

<p align="center"><a href="docs/media/moe-chat.mp4"><img src="docs/media/moe-chat.webp" width="720" alt="Pulsar 1.1.9 and Pulsar 1.1.8 run Qwen3.6-35B-A3B on the same chat prompt. Each writes 1,024 tokens; 1.1.9 at 284 tok/s, 1.1.8 at 273 tok/s."></a><br>
<sub>Qwen3.6-35B-A3B, Pulsar 1.1.9 vs 1.1.8: 1,024 tokens at 284 vs 273 tok/s (3.62 s vs 3.78 s).
<a href="docs/media/moe-chat.mp4">Video</a></sub></p>

## Requirements

| | |
|---|---|
| Mac | Apple silicon, M3 or newer (tested on M5 Max and M5 Pro) |
| macOS | 26.4 or later |
| Memory | 24 GB or more for Qwen3.8-27B |
| Python | 3.12 to 3.14 |

## Build from source

This repository holds the Apache-2.0 source of Pulsar 1.1.4. Building it needs the full Xcode app; the download
above doesn't.

```bash
git clone https://github.com/loopai-hq/pulsar && cd pulsar
make install MODEL=incoai/Qwen3.8-27B-Splash
SPLASH_DRAFT_HEAD_IDS=$PWD/data/head-ranked.u32 ./pulsar serve --model incoai/Qwen3.8-27B-Splash
```

## Models

- Qwen4-35B-A3B: [mlx-community/Qwen4-35B-A3B-4bit-text](https://huggingface.co/mlx-community/Qwen4-35B-A3B-4bit-text)
  with the draft [RadixArk/Qwen4-35B-A3B-Dflash2](https://huggingface.co/RadixArk/Qwen4-35B-A3B-Dflash2)
- Qwen3.8-27B: [mlx-community/Qwen3.8-27B-4bit](https://huggingface.co/mlx-community/Qwen3.8-27B-4bit) with the draft
  [incoai/Qwen3.8-27B-DFlash2](https://huggingface.co/incoai/Qwen3.8-27B-DFlash2)
- Qwen3.6-35B-A3B: [mlx-community/Qwen3.6-35B-A3B-4bit](https://huggingface.co/mlx-community/Qwen3.6-35B-A3B-4bit)
  with the draft [incoai/Qwen3.6-35B-A3B-DFlash2](https://huggingface.co/incoai/Qwen3.6-35B-A3B-DFlash2)
- Inkling 2 Mini: [mlx-community/Inkling-2-Mini-4bit](https://huggingface.co/mlx-community/Inkling-2-Mini-4bit) with
  the draft [incoai/Inkling-2-Mini-DFlash2](https://huggingface.co/incoai/Inkling-2-Mini-DFlash2)

## Credits and license

Apache License 2.0 ([LICENSE](LICENSE), [NOTICE](NOTICE)). The download includes LICENSE, NOTICE and
THIRD_PARTY_NOTICES. If you build on Pulsar, keep the NOTICE file and credit Pulsar. Pulsar was called fastkernel until
version 1.1.3.

Thank you to [Inco AI](https://github.com/incoai) for [Splash](https://github.com/incoai/splash), the engine Pulsar is
built on, and for the DFlash 2 draft models and model packages Pulsar runs; to
[RadixArk](https://huggingface.co/RadixArk) for the Qwen4-35B-A3B draft; to the Qwen team for the Qwen models; to
[thinkingmachines](https://huggingface.co/thinkingmachines) for Inkling 2 Mini; and to mlx-community for the 4-bit
conversions. Splash's own README is [docs/SPLASH-README.md](docs/SPLASH-README.md). Third-party code keeps
its own license ([THIRD_PARTY_NOTICES](THIRD_PARTY_NOTICES)). Files changed from Splash say "Modified by Pulsar."; the
full list is in [docs/CHANGED-FILES.md](docs/CHANGED-FILES.md).
