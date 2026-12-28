# Files changed from Splash

Pulsar is built on [Splash](https://github.com/incoai/splash) by Inco AI.

## Prebuilt Pulsar 1.6.2 release (built on Splash 1.9.2)

Pulsar 1.6.2 is a prebuilt macOS arm64 download (`pulsar-1.6.2-macos-arm64.tar.gz`). Its source differs from Splash 1.9.2 in
134 files: 121 changed, 13 added. What the changes do is in [WHATS-INSIDE.md](WHATS-INSIDE.md).

**The engine (`runtime/`)**

- `runtime/engine/AneFfnStartup.cpp`
- `runtime/engine/Bootstrap.hpp`
- `runtime/engine/NativeArguments.cpp`
- `runtime/engine/RuntimeResources.hpp`
- `runtime/engine/RuntimeResources.mm`
- `runtime/engine/Status.cpp`
- `runtime/main.mm`
- `runtime/metal/abi/MoE.h`
- `runtime/metal/abi/Sampling.h`
- `runtime/metal/kernels/decode/linear_gguf_matrix_int8_ahead.metal` (added)
- `runtime/metal/kernels/decode/moe_route_once.metal` (added)
- `runtime/metal/kernels/decode/sampling.metal`
- `runtime/model/DraftRefusals.cpp` (added)
- `runtime/model/DraftRefusals.hpp` (added)
- `runtime/model/ExpertStore.cpp`
- `runtime/model/GgufTarget.cpp`
- `runtime/model/ModelDescriptor.hpp`
- `runtime/model/ModelDescriptor.mm`
- `runtime/model/ModelFactory.cpp`
- `runtime/model/ModelFactory.hpp`
- `runtime/model/MuseGlimmer.cpp`
- `runtime/model/MuseGlimmer.hpp`
- `runtime/model/Qwen4Exp.hpp`
- `runtime/model/Qwen4ExpTarget.cpp`
- `runtime/model/QwenHybridLayout.hpp`
- `runtime/model/Runtime.cpp`
- `runtime/model/RuntimeArenas.cpp`
- `runtime/model/RuntimeArenas.hpp`
- `runtime/model/RuntimeInstrumentation.hpp`
- `runtime/model/SafetensorsTarget.cpp`
- `runtime/model/SparseRowStore.cpp`
- `runtime/model/SparseRowStore.hpp`
- `runtime/model/StepCosts.cpp`
- `runtime/model/StepCosts.hpp`
- `runtime/model/TableFill.cpp` (added)
- `runtime/model/TableFill.hpp` (added)
- `runtime/model/WeightSource.cpp`
- `runtime/model/WeightSource.hpp`
- `runtime/ops/AneFfnCalibration.cpp`
- `runtime/ops/DraftSelector.cpp`
- `runtime/ops/DraftSelector.hpp`
- `runtime/ops/ExecutionPlans.cpp`
- `runtime/ops/ExecutionPlans.hpp`
- `runtime/ops/KernelCalibration.hpp`
- `runtime/ops/KernelSelection.cpp`
- `runtime/ops/KernelSelection.hpp`
- `runtime/ops/Linear.cpp`
- `runtime/ops/Linear.hpp`
- `runtime/ops/LinearGguf.cpp`
- `runtime/ops/MoE.cpp`
- `runtime/ops/MoE.hpp`
- `runtime/ops/Weights.hpp`

**The installer and launcher (`install/`)**

- `install/assembly.py`
- `install/clients.py`
- `install/completions/models`
- `install/families.py`
- `install/hub.py`
- `install/launcher.py`
- `install/local.py`
- `install/models.py`
- `install/paths.py`
- `install/upstream.py`

**The server (`server/`)**

- `server/backend.py`
- `server/dialects/anthropic.py`
- `server/serve_options.py`
- `server/server.py`

**Splash's Mac app, which the download does not hold (`app/`)**

- `app/Sources/Splash/Preferences.swift`

**The engine's own docs (`docs/`)**

- `docs/README.md`
- `docs/api.md`
- `docs/internals.md`
- `docs/models.md`
- `docs/performance.md`
- `docs/server.md`

**Tests, benchmarks and build tools (`dev/`)**

- `dev/benchmarks/backend_benchmark.mm`
- `dev/benchmarks/decode_profile.mm`
- `dev/benchmarks/draft_selector_sweep.mm`
- `dev/benchmarks/teacher_logits.mm`
- `dev/native.mk`
- `dev/tests/engine/CachedPages.hpp` (added)
- `dev/tests/engine/ane_ffn_startup_test.cpp`
- `dev/tests/engine/dflash_batch_control_metal_test.mm`
- `dev/tests/engine/draft_head_metal_test.mm`
- `dev/tests/engine/draft_refusals_test.cpp` (added)
- `dev/tests/engine/draft_selector_metal_test.mm`
- `dev/tests/engine/execution_plans_test.cc`
- `dev/tests/engine/family_values_golden.txt`
- `dev/tests/engine/family_values_test.cpp`
- `dev/tests/engine/gguf_moe_test.mm`
- `dev/tests/engine/gguf_projection_test.mm`
- `dev/tests/engine/kernel_selection_golden.txt`
- `dev/tests/engine/kernel_selection_test.cc`
- `dev/tests/engine/kv_page_tier_test.mm`
- `dev/tests/engine/linear_plan_test.mm`
- `dev/tests/engine/model_execution_plan_test.cpp`
- `dev/tests/engine/model_loading_test.cpp`
- `dev/tests/engine/model_runtime_oracle_test.mm`
- `dev/tests/engine/muse_glimmer_target_test.mm`
- `dev/tests/engine/native_arguments_test.cpp`
- `dev/tests/engine/native_command_golden.txt`
- `dev/tests/engine/operator_workspace_test.cc`
- `dev/tests/engine/runtime_resources_test.mm`
- `dev/tests/engine/runtime_status_test.cpp`
- `dev/tests/engine/sparse_row_store_test.cpp`
- `dev/tests/engine/table_fill_test.cpp` (added)
- `dev/tests/engine/target_sampling_metal_test.mm`
- `dev/tests/engine/verify_budget_test.cpp`
- `dev/tests/engine/weight_source_test.cpp`
- `dev/tests/install/test_clients.py`
- `dev/tests/install/test_completion.py`
- `dev/tests/install/test_families.py`
- `dev/tests/install/test_gguf_metadata.py`
- `dev/tests/install/test_launcher.py`
- `dev/tests/install/test_launcher_local.py`
- `dev/tests/install/test_local.py`
- `dev/tests/install/test_models.py`
- `dev/tests/install/test_paths.py`
- `dev/tests/install/test_upstream.py`
- `dev/tests/installer_fixtures.py`
- `dev/tests/server/test_end_repeats.py` (added)
- `dev/tests/server/test_serve_options.py`
- `dev/tests/server/test_server_main.py`
- `dev/tests/server/test_structured_tools.py`
- `dev/tests/server/test_thinking_key.py`
- `dev/tests/server_fixtures.py`
- `dev/tests/tools/test_build_identity.py`
- `dev/tests/tools/test_makefile.py`
- `dev/tests/tools/test_package.py`
- `dev/tests/tools/test_pulsar_package.py` (added)
- `dev/tools/package.py`
- `dev/tools/pulsar_package.py` (added)

**At the top of the source**

- `Makefile`
- `NOTICE` (added)
- `README.md`
- `THIRD_PARTY_NOTICES`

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
