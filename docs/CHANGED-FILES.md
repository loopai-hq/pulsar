# Files changed from Splash

Pulsar is built on [Splash](https://github.com/incoai/splash) by Inco AI.

## Prebuilt Pulsar 1.5.0 release (summary of changes over Pulsar 1.4.0)

Pulsar 1.5.0 ships as a prebuilt macOS arm64 download (`pulsar-1.5.0-macos-arm64.tar.gz`) containing both the 1.5.0
Apple10 (M5) engine and the 1.4.0 engine (selected by default on M3, M4 and M6 Macs unless forced, and on an M5 for
Qwen3.8-Flash-Next, Qwen3.5-122B / Ornith-1.5-122B and Flint). Across the 1.5.0 engine tree (`3e40bf8b..d94df4cd`, 157 files total: 103 in `runtime/`, 38 in `dev/`, 7 in `install/`, 3 in `server/`,
3 in `docs/`, plus `NOTICE`, `README.md` and `THIRD_PARTY_NOTICES`), Pulsar 1.5.0 changes or adds:

- **Installer and launcher (`install/`, 7 modified):** `install/assembly.py`, `install/families.py`,
  `install/launcher.py`, `install/local.py`, `install/models.py`, `install/paths.py`, `install/upstream.py` (including
  Prexon's draft pin for Qwen4-35B-A3B and multi-engine routing).
- **Server (`server/`, 3 modified):** `server/chat_templates.py`, `server/serve_options.py`, `server/server.py`.
- **Engine runtime (`runtime/`, 88 modified, 15 added):** `runtime/main.mm`, `runtime/engine/` (`RuntimeResources.mm`,
  `StreamedMemoryPlan.cpp`), `runtime/metal/` (added `Lab.hpp`, `LabTrace.hpp`, `kernels/common/{af4_k32,glimmer_logit,hyper_combine,hyper_low_rank,unroll}.h`, `kernels/decode/{gdn_fast,glimmer_chains,hyper_connection_combine_squares,hyper_connection_low_rank,hyper_connection_norm_mix,linear_af4_k32,moe_gguf_fast}.metal`; modified `kernels/decode/hyper_connection_low_up_mix.metal` and existing decode/shared kernels), `runtime/model/` (added `GlimmerDraftRankedIds.hpp`; modified `VerifyBudget.{cpp,hpp}`, `DFlashDraft.{cpp,hpp}`, `Qwen4ExpTarget.cpp`, `Runtime.cpp`, and peers), and `runtime/ops/` (including `KernelSelection.hpp` and `LinearGguf.cpp`).
- **Dev, tests, engine docs and notices:** 38 files in `dev/` (29 modified, 9 added, including
  `dev/tools/pulsar-package.sh`, `dev/tests/fixtures/chat_templates/glimmer.jinja`, and engine/installer/server tests),
  `docs/internals.md`, `docs/models.md`, `docs/server.md`, `NOTICE`, `README.md` and `THIRD_PARTY_NOTICES`. Public
  release docs in this repository also update `README.md`, `docs/BENCHMARKS.md`, `docs/CHANGED-FILES.md` and `NOTICE`.

## Source checkout in this repository (Pulsar 1.1.4 against Splash 1.3.0)

This repository's source checkout holds Pulsar 1.1.4, built on Splash 1.3.0. The list below shows every file in this
checkout that differs from Splash 1.3.0 (`git diff --name-status 1.3.0` against incoai/splash).

Each changed file says "Modified by Pulsar." in a comment at its top. Files marked † can't hold a comment
(JSON test data), so this list is their notice.

## Changed (117)

- `.gitignore`
- `CONTRIBUTING.md`
- `DEVELOPMENT.md`
- `Makefile`
- `README.md`
- `SECURITY.md`
- `dev/Makefile`
- `dev/benchmarks/backend_regression.py`
- `dev/benchmarks/decode_profile.mm`
- `dev/benchmarks/http_regression.py`
- `dev/benchmarks/remaining-decode-optimizations.md`
- `dev/benchmarks/upstream-loading.md`
- `dev/benchmarks/weights.py`
- `dev/native.mk`
- `dev/tests/agent_real.py`
- `dev/tests/engine/ane_ffn_startup_test.cpp`
- `dev/tests/engine/dflash_batch_control_metal_test.mm`
- `dev/tests/engine/draft_selector_metal_test.mm`
- `dev/tests/engine/engine_memory_plan_test.cpp`
- `dev/tests/engine/execution_plans_test.cc`
- `dev/tests/engine/gdn_decode_metal_test.mm`
- `dev/tests/engine/gguf_rotation_test.mm`
- `dev/tests/engine/linear_plan_test.mm`
- `dev/tests/engine/memory_governor_test.cpp`
- `dev/tests/engine/metal_backend_test.mm`
- `dev/tests/engine/model_execution_plan_test.cpp`
- `dev/tests/engine/model_runtime_oracle_test.mm`
- `dev/tests/engine/native_command_golden.txt`
- `dev/tests/engine/paged_attention_plan_test.mm`
- `dev/tests/engine/q4_sgmatrix_metal_test.mm`
- `dev/tests/engine/runtime_bootstrap_test.mm`
- `dev/tests/engine/runtime_status_test.cpp`
- `dev/tests/engine/status_golden.json` †
- `dev/tests/engine/target_sampling_metal_test.mm`
- `dev/tests/fixtures/weight-goldens/README.md`
- `dev/tests/install/test_clients.py`
- `dev/tests/install/test_completion.py`
- `dev/tests/install/test_models.py`
- `dev/tests/installer_fixtures.py`
- `dev/tests/server_fixtures.py`
- `dev/tests/smoke_real.py`
- `dev/tests/tools/test_agent_real.py`
- `dev/tests/tools/test_backend_regression.py`
- `dev/tests/tools/test_build_identity.py`
- `dev/tests/tools/test_http_regression.py`
- `dev/tests/tools/test_kernel_identity.py`
- `dev/tests/tools/test_makefile.py`
- `dev/tests/tools/test_package.py`
- `dev/tests/tools/test_packaged_server.py`
- `dev/tests/tools/test_smoke_real.py`
- `dev/tools/install.sh`
- `dev/tools/kernel_identity.py`
- `dev/tools/package.py`
- `dev/tuning/tune_kernels.mm`
- `install/catalog.py`
- `install/completions/_splash` → `install/completions/_pulsar` (renamed)
- `install/completions/models`
- `install/completions/splash.bash` → `install/completions/pulsar.bash` (renamed)
- `install/completions/splash.fish` → `install/completions/pulsar.fish` (renamed)
- `install/launcher.py`
- `install/paths.py`
- `splash` → `pulsar` (renamed)
- `runtime/engine/AneFfnStartup.cpp`
- `runtime/engine/AneFfnStartup.hpp`
- `runtime/engine/Bootstrap.mm`
- `runtime/engine/Engine.cpp`
- `runtime/engine/Engine.hpp`
- `runtime/engine/MemoryPlan.cpp`
- `runtime/engine/MemoryPlan.hpp`
- `runtime/engine/NativeArguments.hpp`
- `runtime/engine/RuntimeResources.mm`
- `runtime/main.mm`
- `runtime/metal/BackendInstrumentation.hpp`
- `runtime/metal/CommandGraph.hpp`
- `runtime/metal/MetalBackend.hpp`
- `runtime/metal/MetalBackend.mm`
- `runtime/metal/abi/DraftAttention.h`
- `runtime/metal/abi/ExecutionGeometry.h`
- `runtime/metal/abi/GDN.h`
- `runtime/metal/abi/Sampling.h`
- `runtime/metal/kernels/common/paged_attention_tile.h`
- `runtime/metal/kernels/common/q4_mpp_tiles.h`
- `runtime/metal/kernels/decode/draft.metal`
- `runtime/metal/kernels/decode/gdn.metal`
- `runtime/metal/kernels/decode/paged_attention.metal`
- `runtime/metal/kernels/decode/sampling.metal`
- `runtime/metal/kernels/shared/normalization.metal`
- `runtime/model/DFlashDraft.cpp`
- `runtime/model/DFlashDraft.hpp`
- `runtime/model/Model.hpp`
- `runtime/model/ModelDescriptor.mm`
- `runtime/model/ModelFactory.hpp`
- `runtime/model/QwenTarget.cpp`
- `runtime/model/QwenTarget.hpp`
- `runtime/model/Runtime.cpp`
- `runtime/model/Runtime.hpp`
- `runtime/model/RuntimeArenas.cpp`
- `runtime/model/RuntimeArenas.hpp`
- `runtime/ops/DraftAttention.cpp`
- `runtime/ops/DraftAttention.hpp`
- `runtime/ops/DraftSelector.cpp`
- `runtime/ops/DraftSelector.hpp`
- `runtime/ops/GDN.cpp`
- `runtime/ops/GDN.hpp`
- `runtime/ops/Linear.cpp`
- `runtime/ops/Linear.hpp`
- `runtime/ops/LinearGguf.cpp`
- `runtime/ops/Normalization.cpp`
- `runtime/ops/Normalization.hpp`
- `runtime/ops/PagedAttention.cpp`
- `runtime/ops/RoPE.cpp`
- `runtime/ops/Sampling.cpp`
- `runtime/ops/Sampling.hpp`
- `server/constraints.py`
- `server/frontend.py`
- `server/serve_options.py`
- `server/server.py`

## Added in Pulsar (44)

- `.claude/skills/pulsar/SKILL.md`
- `NOTICE`
- `data/README.md`
- `data/head-ranked.u32`
- `dev/tests/engine/prompt_lookup_test.cpp`
- `dev/tests/engine/wide_row_invariance_metal_test.mm`
- `docs/BENCHMARKS.md`
- `docs/CHANGED-FILES.md`
- `docs/SPLASH-README.md`
- `docs/SWITCHES.md`
- `docs/WHATS-INSIDE.md`
- `docs/media/code-edit.mp4`
- `docs/media/code-edit.webp`
- `docs/media/galaxy-app.mp4`
- `docs/media/galaxy-app.webp`
- `docs/media/lithos-edit.mp4`
- `docs/media/lithos-edit.webp`
- `docs/media/lithos-tip.mp4`
- `docs/media/lithos-tip.webp`
- `docs/media/moe-chat.mp4`
- `docs/media/moe-chat.webp`
- `docs/media/q38-app.mp4`
- `docs/media/q38-app.webp`
- `docs/media/q38-edit.mp4`
- `docs/media/q38-edit.webp`
- `docs/media/qwen4-app.mp4`
- `docs/media/qwen4-app.webp`
- `docs/media/qwen4-chat.mp4`
- `docs/media/qwen4-chat.webp`
- `docs/media/qwen4-edit.mp4`
- `docs/media/qwen4-edit.webp`
- `docs/media/qwen4-opencode-last.mp4`
- `docs/media/qwen4-opencode-last.webp`
- `docs/media/qwen4-opencode.mp4`
- `docs/media/qwen4-opencode.webp`
- `docs/media/speed-race.mp4`
- `docs/media/speed-race.webp`
- `install/package.sh`
- `runtime/metal/EnvSwitch.hpp`
- `runtime/metal/HostPhase.hpp`
- `runtime/metal/kernels/common/gdn_value_parts.h`
- `runtime/metal/kernels/common/gdn_wide.h`
- `runtime/metal/kernels/decode/linear_q4_split.metal`
- `runtime/model/PromptLookup.hpp`

## Removed (2)

- `.github/workflows/ci.yml`
- `.github/workflows/model-catalog.yml`
