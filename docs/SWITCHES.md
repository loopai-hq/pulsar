# Switches

Pulsar's changes to Splash 1.7.6 each have an environment variable. The table lists the four that came with 1.3.0, all
on by default; `=0` in front of the serve command turns one off and runs Splash 1.7.6's path for that part, for example
`SPLASH_GDN_PARTS=0 ./pulsar serve --model mlx-community/Qwen3.8-27B-4bit`. The defaults are the tuned settings.
1.3.1 adds more GPU kernel and drafting changes on top of 1.3.0's four.

- Each change gives the same output bits as Splash 1.7.6's path for that part.
- [WHATS-INSIDE.md](WHATS-INSIDE.md) explains what each part does and what it gained.

| Switch | Default | Effect |
|---|---|---|
| `SPLASH_Q4_FOLD` | on | Qwen4-35B-A3B: the expert mix and the hyper-connection mix run inside the kernels after them, 80 fewer GPU jobs a forward pass. |
| `SPLASH_GDN_PARTS` | on | One request: each GDN (linear attention) value head runs over four GPU threadgroups, a quarter of its state each. |
| `SPLASH_COOP_RHS_MOE` | on | MoE models with MLX 4-bit experts: the expert kernels' 8- and 16-row passes read their inputs straight into the matrix multiply, with no staging copy. |
| `SPLASH_STAGED_NORM_WIDE` | on | bf16 RMS norms of decode rows, up to 5,120 wide, stage their row in GPU threadgroup memory. |

Pulsar 1.2.2 and earlier ran on Splash 1.3.0 to 1.6.0 with other switches:
[SWITCHES.md at v1.2.2](https://github.com/loopai-hq/pulsar/blob/v1.2.2/docs/SWITCHES.md). Splash's own settings,
such as `SPLASH_API_KEY` and `SPLASH_PORT`, work as in [Splash](https://github.com/incoai/splash).
