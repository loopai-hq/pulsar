---
name: pulsar
description: Install, start, connect and stop Pulsar, the local Muse Glimmer 1.5, Qwen4-35B-A3B, Qwen3.8-27B, Qwen3.6-35B-A3B and Inkling 2 Mini server for Apple Silicon. Use when the user wants to run Pulsar or point a coding agent (OpenCode, Claude Code, Codex, Hermes, Pi) at it.
---

# Pulsar

Pulsar serves Muse Glimmer 1.5, Qwen4-35B-A3B, Qwen3.8-27B, Qwen3.6-35B-A3B or Inkling 2 Mini on one Apple silicon Mac, with the OpenAI
and Anthropic APIs on `http://127.0.0.1:8000`. Commands below run from the `pulsar` folder of the download. If you
don't know where it is, ask the user.

## 1. Check the Mac

- Apple silicon (M3 or newer), macOS 26.4 or later. Python is inside the download.
- 36 GB of memory or more. On a 24 GB Mac start Qwen4-35B-A3B: Pulsar reads the parts that do not fit from the SSD.
  For Qwen3.8-27B there, use the smaller `--model unsloth/Qwen3.8-27B-GGUF:UD-IQ3_XXS`.

## 2. Install (once)

Download `pulsar-1.6.3-macos-arm64.tar.gz` from https://github.com/loopai-hq/pulsar/releases/latest, then unpack it into
a new folder of its own, never over an older version:

```bash
mkdir pulsar-1.6.3 && tar -xzf pulsar-1.6.3-macos-arm64.tar.gz -C pulsar-1.6.3 && cd pulsar-1.6.3/pulsar
```

If `./pulsar` says macOS quarantined the download, run the `xattr` command it prints. Each model downloads on its
first `serve`.

## 3. Start the server

Run one in its own terminal or as a background process, and leave it running (sizes: the download with its draft):

```bash
./pulsar serve --model meta-models/Muse-Glimmer-1.5-30B-INT4                      # 18 GB
./pulsar serve --model mlx-community/Qwen4-35B-A3B-4bit-text --language-only     # 32 GB
./pulsar serve --model mlx-community/Qwen3.8-27B-4bit                            # 20 GB
./pulsar serve --model mlx-community/Qwen3.6-35B-A3B-4bit                        # 21 GB
./pulsar serve --model mlx-community/Inkling-2-Mini-4bit                         # 18 GB
```

- Each model's first `serve` also fetches its draft by itself: `prexon-ai/Qwen4-35B-A3B-NVFP4-DFlash2` (0.8 GB)
  for Qwen4-35B-A3B, Meta's `meta-models/Muse-Glimmer-1.5-30B-INT4-assistant` (1.8 GB) for Muse Glimmer 1.5,
  Inco AI's DFlash2 drafts for the others.
- Muse Glimmer 1.5 reads text, images and video. `--language-only` leaves the image part out (1.7 GB less to download).
  With thinking off (`"reasoning_effort": "none"`) it answers at once.
- Qwen4-35B-A3B: this 4-bit conversion is text only, so its command needs `--language-only`.
- Inkling 2 Mini reasons before it answers, even with `"reasoning_effort": "none"`; give it `max_tokens` 2048 or more.
- The first start prepares Pulsar's GPU kernels for this Mac; later starts are ready in seconds.
- It's ready when it prints `Ready` and `curl -fsS http://127.0.0.1:8000/ready` succeeds.
- The defaults are the tuned settings. The `SPLASH_` switches of Pulsar 1.3.0 to 1.5.0 do nothing here; `SPLASH_PORT`,
  `SPLASH_API_KEY` and `SPLASH_DATA_DIR` still work.
- It runs 4 requests at once. `--max-concurrent-requests 8` (up to 64) runs more and needs more memory.
- `--port 8080` picks another port. `--max-context 128K` sets the context limit (the default is automatic).
- If startup prints a memory breakdown and stops, the model doesn't fit: close apps, or take the model for 24 GB from
  section 1.

## 4. Connect a coding agent

With the server running, from the `pulsar` folder:

```bash
./pulsar opencode    # or: ./pulsar claude / ./pulsar codex / ./pulsar hermes / ./pulsar pi
```

- The agent starts pointed at Pulsar, with the model and context limit set.
- Arguments after `--` go to the agent, e.g. `./pulsar claude -- -p "hello"`.
- Set `SPLASH_PORT` if the server isn't on port 8000.

To add Pulsar to OpenCode's own config (`opencode.json`) instead, use an OpenAI-compatible provider. For Inkling 2 Mini:

```json
{
  "provider": {
    "pulsar": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Pulsar",
      "options": { "baseURL": "http://127.0.0.1:8000/v1", "apiKey": "local" },
      "models": { "mlx-community/Inkling-2-Mini-4bit": { "name": "Inkling 2 Mini", "reasoning": true } }
    }
  },
  "model": "pulsar/mlx-community/Inkling-2-Mini-4bit"
}
```

For another model, use the `--model` name the server was started with, e.g. `mlx-community/Qwen3.8-27B-4bit`.

Any other app: OpenAI API at `http://127.0.0.1:8000/v1`, Anthropic API at `http://127.0.0.1:8000`, and the model the
server was started with. Any API key works unless the server was started with `--api-key` or `SPLASH_API_KEY`.

## 5. Stop

Press Ctrl+C in the server terminal, or stop the background process you started.
