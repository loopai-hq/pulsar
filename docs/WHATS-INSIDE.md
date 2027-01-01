# What we built

Pulsar 1.6.3 is [Splash](https://github.com/incoai/splash) 1.9.2 by Inco AI with the changes below and with fixes from
Splash 1.9.3, the linear attention of the Qwen models among them. Its GPU code is Splash's, plus GPU jobs of ours (points 4 and 5) and changes to two jobs of Splash's that handle the guesses (point 6).
The full list of files is in [CHANGED-FILES.md](CHANGED-FILES.md).

## What Pulsar changes

1. **Another guessing model for Qwen4-35B-A3B.** Pulsar uses Prexon's, Splash uses Inco's. A better guess means more
   words a step. On 104 texts Prexon's was 1.06× as fast, most of all on tool calls (1.12×)
   ([numbers](BENCHMARKS.md#qwen4s-guessing-model-prexons-against-incos)).
2. **Qwen4 calculates in 16 bits.** On an M5 or newer Splash rounds parts of long prompts to 8 bits, which reads them faster. Pulsar keeps
   the exactness of its earlier versions. `--activations auto` gives Splash's way.
3. **Muse Glimmer's attention calculates in 16 bits.** Meta trained these weights for 8-bit inputs, and on an M5 or newer
   Splash rounds every part of the model to 8 bits while it writes. Pulsar leaves the attention, and what the model keeps
   of the text (the K/V cache), in 16 bits. That stays closer to the exact model ([switches](SWITCHES.md)).
4. **On an M5, Qwen4 picks its experts in one GPU job instead of three.** Qwen4 has 256 small expert networks a layer, and 8 of
   them work on each token. Choosing them together makes a step 0.23 ms shorter on an M5 Max, which is
   2 percent more speed for one request. The choice stays the same.
5. **Muse Glimmer does two multiplications side by side on M5.** Two parts of every layer run in one GPU job instead of
   two, and each loads the next weights while it still multiplies the last ones. A step is 3 percent faster with one
   request and 5 percent with four on an M5 Max. The result is the same bit for bit. This needs macOS 27.3; on older
   versions Splash's code runs.
6. **A refused guess helps the next ones.** The full model also checks guesses on paths that turn out wrong, and so it
   says which word would follow there. At temperature 0, Pulsar keeps the last 128 of these pairs of words and prefers them
   when the draft model proposes them again. With one request at temperature 0, chat answers were 2.6 percent faster with
   Qwen4-35B-A3B, and answers of all kinds 1.7 percent faster with Muse Glimmer.
7. **Qwen4's word table goes into free memory.** Qwen4 looks words up in a table of 11.5 GB on the SSD. On Macs of 48 GB or
   more, Pulsar has macOS keep it in memory that nothing else uses, and gives the memory back when another program needs
   it. A first answer was 11 percent slower without it, and 2 percent slower with it, than the same answer once more.
8. **A disturbed start is measured again.** At the start the engine times each size of step on your Mac and keeps the
   times for the next start. If one is much too slow beside that of a larger step, because something else was
   running, Pulsar takes it once more and keeps the faster one.
9. **Every guessing model is pinned to one version.** A new upload by its maker reaches you only with a new Pulsar.
10. **Its own place on your Mac.** Models are in `~/Library/Application Support/Pulsar`. Splash and Pulsar can both be
   installed.
11. **An answer that repeats itself ends.** Any model can fall into a loop and write the same lines until its limit, up to
   a million tokens. Pulsar ends the answer once its last 16,384 tokens are the same passage over and over, 16 times or
   more. `--end-repeats off` turns that off.

The model weights and the rule that the full model checks every guess stay the same.

## How the engine writes an answer

The engine writes an answer in steps. A token is a word or part of a word.

1. A small draft model guesses the next few tokens. Guesses can also come straight from your prompt, when the answer
   repeats it.
2. The full model checks all the guesses at once and keeps the ones it agrees with.
3. The CPU hands this work to the GPU as GPU jobs (kernels: small programs that run on the GPU).

Speed is in tok/s: tokens written per second.

## Earlier versions

Pulsar 1.3.0 to 1.5.0 stood on Splash 1.7.6 and had GPU changes of their own
([WHATS-INSIDE.md at v1.5.0](https://github.com/loopai-hq/pulsar/blob/v1.5.0/docs/WHATS-INSIDE.md)). Splash 1.9.2 reads
prompts and answers several requests at once faster than they did, so 1.6 starts from it.
