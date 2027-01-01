# Switches

Pulsar 1.6.3 stands on Splash 1.9.2, with fixes from 1.9.3. The defaults are the tuned settings.

The four switches of Pulsar 1.3.0 to 1.5.0 (`SPLASH_Q4_FOLD`, `SPLASH_GDN_PARTS`, `SPLASH_COOP_RHS_MOE` and
`SPLASH_STAGED_NORM_WIDE`) belong to the engine of those versions. 1.6 ignores them.

These options of `./pulsar serve` change speed or exactness:

| Option | Default | Effect |
|---|---|---|
| `--activations` | `bf16` for Qwen4-35B-A3B and Inkling 2 Mini, `auto` for the others | `bf16` calculates in 16 bits everywhere. `auto` calculates parts of long prompts in 8 bits on an M5, which reads them faster: 7,487 tok/s instead of 5,389 with Qwen4-35B-A3B on an M5 Max. With Muse Glimmer `auto` also calculates in 8 bits while it writes, except in the attention: Meta trained these weights for 8-bit inputs. `bf16` is the finer mode, and since 1.6.3 it keeps prompts off the Neural Engine, which works in 8 bits. |
| `--kv-format` | `int8`, but `bf16` for Muse Glimmer | How the model keeps the text it has read (the K/V cache). `bf16` is finer and takes about twice the memory: 13.3 KB a token instead of 6.9 with Muse Glimmer. |
| `--verify-rows` | `auto` | `auto` checks as many guesses a step as pay off on your Mac. `all` checks the same number in every step, so an answer at temperature 0 repeats word for word when one request runs alone. |
| `--ple-file-cache` | `auto` | Qwen4-35B-A3B only. `auto` keeps its word table (11.5 GB) in memory that nothing else uses, on Macs of 48 GB or more. `off` reads the table from the SSD. |
| `--end-repeats` | `on` | Ends an answer once its last 16,384 tokens are the same passage over and over, 16 times or more. The answer then ends as at its length limit. `off` lets it run on, for a text that is meant to repeat. |
| `--max-concurrent-requests` | `4` | How many requests run at once, 1 to 64. More need more memory. |
| `--language-only` | off | Leaves out the part of a model that sees images. |

`./pulsar serve --help` lists all options.

Older versions had other switches:
[SWITCHES.md at v1.5.0](https://github.com/loopai-hq/pulsar/blob/v1.5.0/docs/SWITCHES.md),
[at v1.2.2](https://github.com/loopai-hq/pulsar/blob/v1.2.2/docs/SWITCHES.md). Splash's own settings, such as
`SPLASH_API_KEY` and `SPLASH_PORT`, work as in [Splash](https://github.com/incoai/splash).
