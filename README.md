<!-- Modified by Pulsar. (Splash's original README is docs/SPLASH-README.md.) -->
<h1 align="center">Pulsar</h1>

<p align="center"><b>Run Qwen and Muse Glimmer on your Mac, fast.</b><br>
Free, local, and works with OpenCode, Claude Code and Codex.</p>

<p align="center"><a href="docs/media/qwen4-chat.mp4"><img src="docs/media/qwen4-chat.webp" width="720" alt="Pulsar, Splash and MLX-LM answering the same chat prompt with Qwen4-35B-A3B on an M5 Max"></a><br>
<sub>One chat with Qwen4-35B-A3B on an M5 Max: Pulsar 1.5.0 257 tok/s, Splash 1.9.2 227, MLX-LM 57 (2026-12-26)</sub></p>

## Install

1. Download `pulsar-1.5.0-macos-arm64.tar.gz` from [Releases](https://github.com/loopai-hq/pulsar/releases/latest).
2. Start a model:

   ```bash
   tar -xzf pulsar-1.5.0-macos-arm64.tar.gz && cd pulsar
   ./pulsar serve --model mlx-community/Qwen4-35B-A3B-4bit-text --language-only
   ```

3. Open <http://127.0.0.1:8000> and chat.

The first start downloads the model and prepares it for your Mac. Later starts take seconds.

## Pick a model

| Model | Good for | Download | Start it with |
|---|---|---:|---|
| **Qwen4-35B-A3B** | Coding agents | 32 GB | `./pulsar serve --model mlx-community/Qwen4-35B-A3B-4bit-text --language-only` |
| **Muse Glimmer 1.5 30B** | Chat and code | 16 GB | `./pulsar serve --model meta-models/Muse-Glimmer-1.5-30B-INT4` |
| Qwen3.8-27B | Images and text | 20 GB | `./pulsar serve --model mlx-community/Qwen3.8-27B-4bit` |
| Qwen3.6-35B-A3B | Images and text | 21 GB | `./pulsar serve --model mlx-community/Qwen3.6-35B-A3B-4bit` |
| Inkling 2 Mini | Reasoning | 18 GB | `./pulsar serve --model mlx-community/Inkling-2-Mini-4bit` |

## Use it with a coding agent

Keep the server running. In a second terminal, in the same `pulsar` folder:

```bash
./pulsar opencode     # or: claude, codex, hermes
```

The agent itself must be installed already.

Any other app: use `http://127.0.0.1:8000/v1` (OpenAI) or `http://127.0.0.1:8000` (Anthropic).

## How fast

MacBook Pro, M5 Max with 40 GPU cores, 128 GB.

**New in 1.5.0: faster than 1.4.0 on both top models**

| Requests at once | Qwen4-35B-A3B | Muse Glimmer 1.5 |
|---|---:|---:|
| 1 | 1.24× (348 tok/s) | 1.10× (114 tok/s) |
| 2 | 1.24× (485 tok/s) | 1.25× (178 tok/s) |
| 4 | 1.18× (680 tok/s) | 1.93× (233 tok/s) |
| 8 | 1.17× (838 tok/s) | 2.05× (280 tok/s) |

**Tokens a second, one request**

| | Qwen4-35B-A3B | Muse Glimmer 1.5 |
|---|---:|---:|
| Chat | 297 | 91 |
| Code edit | 411 | 115 |
| Coding agent | 324 | 142 |

Measured on 2026-12-25 with 8 prompts of 128 to 16K tokens. Part of the Qwen4 gain is its new draft model from
[Prexon](https://huggingface.co/prexon-ai). The first table counts all requests together. An app usually
sends one request at a time, a coding agent with helpers sends several. Pulsar runs 4 at once; for 8, add
`--max-concurrent-requests 8`. Every test and setting: [docs/BENCHMARKS.md](docs/BENCHMARKS.md).

**The new engine is for M5 Macs.** M3, M4 and M6 Macs run the one from 1.4.0, with the new Qwen4 draft model.
On an M6, Qwen4 needs more than 12 GPU cores.

## How it works

A small model guesses the next few words. The big model checks the guesses in one step and keeps only the ones it agrees
with. So you get the big model's answers, sooner. Pulsar's GPU code is written for Apple silicon.

## What you need

- A Mac with an M3 chip or newer, on macOS 26.4 or later
- 24 GB of memory for Qwen3.8-27B, 36 GB or more for Qwen4-35B-A3B and Muse Glimmer (48 GB is better)
- Python 3.12 to 3.14

## Tips

- **Updating from an older version?** Stop Pulsar (Ctrl+C), rename the old `pulsar` folder and unpack the new one. Models that
  Pulsar downloaded stay.
- **macOS blocks the download?** Run `/usr/bin/xattr -dr com.apple.quarantine .` in the `pulsar` folder.
- **24 GB Mac?** Start Qwen3.8-27B with `--language-only`. If it still does not fit, `sudo sysctl iogpu.wired_limit_mb=20480`
  gives the GPU more memory until the next restart.
- **Want Glimmer to repeat its answers?** Set `temperature` to 0, start it with `--verify-rows all`, and send
  one request at a time.
- **Glimmer slow to start?** That is mostly the first time and after an update: Pulsar prepares its GPU code and measures your Mac.
- **Inkling answers cut short?** It thinks first: set `max_tokens` to 2048 or more.

## Credits

Apache License 2.0 ([LICENSE](LICENSE), [NOTICE](NOTICE)). Pulsar is built on [Splash](https://github.com/incoai/splash)
by [Inco AI](https://github.com/incoai). The guessing models come from
[Prexon](https://huggingface.co/prexon-ai) and [RadixArk](https://huggingface.co/RadixArk) (Qwen4),
[Meta](https://huggingface.co/meta-models) (Muse Glimmer) and Inco AI (Qwen3.8, Qwen3.6, Inkling). Models by the Qwen
team, Meta and [thinkingmachines](https://huggingface.co/thinkingmachines); 4-bit versions by mlx-community.
More: [what changed from Splash](docs/CHANGED-FILES.md) · [third-party notices](THIRD_PARTY_NOTICES) ·
[Splash's README](docs/SPLASH-README.md)
