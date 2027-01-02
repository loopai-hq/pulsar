<!-- Modified by Pulsar. (Splash's original README is docs/SPLASH-README.md.) -->
<h1 align="center">Pulsar</h1>

<p align="center"><b>Run Qwen and Muse Glimmer on your Mac, fast.</b><br>
Up to 1,000 tok/s in total with 8 coding tasks at once (Qwen4 on a MacBook Pro with M5 Max).<br>
Free, local, and works with OpenCode, Claude Code and Codex.</p>

<p align="center"><a href="docs/media/qwen4-eight.mp4"><img src="docs/media/qwen4-eight.webp" width="720" alt="Eight coding tasks at once with Qwen4-35B-A3B on one MacBook Pro, and a counter of all tokens a second"></a><br>
<sub>8 coding tasks at once with Qwen4-35B-A3B on a MacBook Pro (M5 Max, 128 GB), in real time: 1,000 tok/s in total with Pulsar 1.6.3, 1,004 on average over ten runs with a cooldown between groups. Two earlier tries without that cooldown are not counted. 2 January 2027</sub></p>

## Install

1. Download `pulsar-1.6.3-macos-arm64.tar.gz` from [Releases](https://github.com/loopai-hq/pulsar/releases/latest).
2. Unpack it into a new folder and start a model:

   ```bash
   mkdir pulsar-1.6.3 && tar -xzf pulsar-1.6.3-macos-arm64.tar.gz -C pulsar-1.6.3 && cd pulsar-1.6.3/pulsar
   ./pulsar serve --model mlx-community/Qwen4-35B-A3B-4bit-text --language-only
   ```

3. Open <http://127.0.0.1:8000> and chat.

The first start downloads the model and prepares it for your Mac. Later starts take seconds.

## Pick a model

| Model | Good for | Download | Start it with |
|---|---|---:|---|
| **Qwen4-35B-A3B** | Coding agents | 32 GB | `./pulsar serve --model mlx-community/Qwen4-35B-A3B-4bit-text --language-only` |
| **Muse Glimmer 1.5 30B** | Chat, code and images | 18 GB | `./pulsar serve --model meta-models/Muse-Glimmer-1.5-30B-INT4` |
| Qwen3.8-27B | Images and text | 20 GB | `./pulsar serve --model mlx-community/Qwen3.8-27B-4bit` |
| Qwen3.6-35B-A3B | Images and text | 21 GB | `./pulsar serve --model mlx-community/Qwen3.6-35B-A3B-4bit` |
| Inkling 2 Mini | Reasoning | 18 GB | `./pulsar serve --model mlx-community/Inkling-2-Mini-4bit` |

## Use it with a coding agent

Keep the server running. In a second terminal, in the same `pulsar` folder:

```bash
./pulsar opencode     # or: claude, codex, hermes, pi
```

The agent itself must be installed already.

Any other app: use `http://127.0.0.1:8000/v1` (OpenAI) or `http://127.0.0.1:8000` (Anthropic).

## How fast

MacBook Pro, M5 Max with 40 GPU cores, 128 GB.

**Pulsar 1.6.0, tokens a second**

| | Qwen4-35B-A3B | Against 1.5.0 | Muse Glimmer 1.5 | Against 1.5.0 |
|---|---:|---:|---:|---:|
| 1 request | 473 | 0.95× | 222 | 0.90× |
| 2 requests | 614 | 1.08× | 230 | 1.07× |
| 4 requests | 786 | 1.08× | 354 | 1.36× |
| 8 requests | 999 | 1.20× | 407 | 1.58× |
| Reading a long prompt | 6,044 | 1.43× | 1,391 | 1.83× |

Measured with 1.6.0 on 26 and 27 December 2026 with 16 coding prompts and an 8K-token prompt to read. For 2 and more requests the number counts all of
them together. An app usually sends one request at a time, a coding agent with helpers sends several. Pulsar runs 4 at
once; for more, add `--max-concurrent-requests 8`. Every test and setting: [docs/BENCHMARKS.md](docs/BENCHMARKS.md).

**One chat at a time:** 1.6.0 writes as fast as 1.5.0 or a little faster, 284 tok/s against 277 with Qwen4 and 96 against 92
with Muse Glimmer. Code, edits and tool calls: [by kind of text](docs/BENCHMARKS.md#pulsar-160-pulsar-150-and-splash-192).

<p align="center"><a href="docs/media/qwen4-chat.mp4"><img src="docs/media/qwen4-chat.webp" width="720" alt="Pulsar, Splash and MLX-LM answering the same chat prompt with Qwen4-35B-A3B on an M5 Max"></a><br>
<sub>One chat with Qwen4-35B-A3B on a MacBook Pro (M5 Max, 128 GB): Pulsar 1.6.3 252 tok/s, Splash 1.9.3 250, MLX-LM 82, counted from the first word. 2 January 2027</sub></p>

**Many requests at once:** with 8 coding tasks at once, Qwen4 wrote 866 to 1,007 tok/s in total over five runs, 926 on average.
With 64 different requests at once it writes 822 tok/s (`--max-concurrent-requests 64`; chat, code, edits and tool calls mixed).

**One engine for every Mac from M3 on.** M3, M4, M5 and M6 Macs all run the new one. We test on an M5 Max.

## How it works

A small model guesses the next few words. The big model checks the guesses in one step and keeps only the ones it agrees
with. So you get the big model's answers, sooner. The GPU code is written for Apple silicon.

## What you need

- A Mac with an M3 chip or newer, on macOS 26.4 or later
- 36 GB of memory or more (48 GB is better). With 24 GB, take Qwen4-35B-A3B: Pulsar reads the parts of it that do not
  fit from the SSD, so it writes slower there

Python is inside the download.

## Tips

- **Updating from an older version?** Stop Pulsar (Ctrl+C) and unpack the new one into its own new folder. Models that
  Pulsar downloaded stay. If you come from 1.5.0, there is no new guessing model to download.
- **macOS blocks the download?** Run `/usr/bin/xattr -dr com.apple.quarantine .` in the `pulsar` folder.
- **24 GB Mac?** Start Qwen4-35B-A3B. Splash measured 57 to 72 tok/s with a 4-bit version of it on a 24 GB M6. For
  Qwen3.8-27B take the smaller `--model unsloth/Qwen3.8-27B-GGUF:UD-IQ3_XXS`.
- **Glimmer without images?** Add `--language-only`: 1.7 GB less to download.
- **An answer that never ends?** Any model can fall into a loop. Pulsar ends an answer once its last 16,384 tokens are the
  same passage over and over. `--end-repeats off` turns that off.
- **Want the same answer every time?** Set `temperature` to 0, start with `--verify-rows all`, and send one request at a
  time. Only the first answer may differ, because the later ones take your prompt from the cache.
- **First start slow?** Pulsar prepares its GPU code and measures your Mac, the first time and after an update.
- **Inkling answers cut short?** It thinks first: set `max_tokens` to 2048 or more.

## Credits

Apache License 2.0 ([LICENSE](LICENSE), [NOTICE](NOTICE)). Pulsar is built on [Splash](https://github.com/incoai/splash)
by [Inco AI](https://github.com/incoai); this version stands on Splash 1.9.2. The guessing models come from
[Prexon](https://huggingface.co/prexon-ai) and [RadixArk](https://huggingface.co/RadixArk) (Qwen4),
[Meta](https://huggingface.co/meta-models) (Muse Glimmer) and Inco AI (Qwen3.8, Qwen3.6, Inkling). Models by the Qwen
team, Meta and [thinkingmachines](https://huggingface.co/thinkingmachines); 4-bit versions by mlx-community.
More: [what changed from Splash](docs/CHANGED-FILES.md) · [third-party notices](THIRD_PARTY_NOTICES) ·
[Splash's README](docs/SPLASH-README.md)
