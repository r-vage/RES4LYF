# Changelog

All notable changes to this fork of RES4LYF will be documented in this file.

## [Unreleased]

### Upstream 1.2.2

- Merged 21 upstream commits covering packed audio/video noise, sampling from a denoised chain output, empty latent resizing for 16× VAEs, SDXL regional attention, and device and precision handling. [Upstream changes](https://github.com/ClownsharkBatwing/RES4LYF/compare/f2cd3d7...cb2c312)
- Missing prompts now inherit the connected prompt’s shape, dtype, and model-specific metadata. Regional callbacks stay with the prompt that owns them. With both inputs disconnected, ZImage and Lumina2 use the model’s text width and supply the empty metadata dictionary ComfyUI expects.
- Regional prompts can have different token lengths. The deprecated positive truncation node validates SD3 inputs and continues to pass unpooled conditioning through for existing fork workflows.
- Runge–Kutta samplers run the denoiser on the model’s device and return results to the latent’s device. Frequency separation and sharpening keep float32 outputs and use a supported intermediate precision. All positive blur sizes now produce a valid OpenCV kernel.
- Both custom schedulers register once in ComfyUI’s handler and name lists. The fork’s wheel includes its sampler modules, web assets, workflows, and license. Its NumPy requirement matches `requirements.txt`.

### Earlier fork fixes

- fix: ClownRegionalConditioning2 fails when different regions result in different T5 token lengths (#250/2)
  - During `merge_with_base`, attention masks (shape `(B, T)`) or other 2D/1D tensor pieces in the info dictionary were not padded to the same token length because `dim=-2` resolved to the batch dimension.
  - Dynamically resolve the padding dimension based on tensor rank (using `-1` for 2D/1D tensors instead of the default `-2`).
  - File: `conditioning.py`

- fix: `EmptyConditioningGenerator` missing metadata dict for models without pooled output (#250)
  - The `pooled_len == 0` branch returned `[[tensor]]` instead of `[[tensor, {}]]`
  - ComfyUI expects every conditioning entry to be `[tensor, dict]` — missing dict caused
    `IndexError: list index out of range` in `cond_has_hooks()` when negative conditioning was absent
  - Affects ZImage, Lumina2, and any future models without pooled output
  - File: `conditioning.py`

- fix: ClownRegionalConditioning2 fails with ZImage/Lumina2 models — "Unknown model config" (#250)
  - Added ZImage (text_channels=2560) and Lumina2 (text_channels=2304) to `EmptyConditioningGenerator` model type chain
  - Unknown model types now fall back to extracting dimensions from conditioning instead of crashing
  - Updated all 5 callers to pass sample conditioning as fallback parameter
  - Files: `conditioning.py`, `beta/samplers.py`

- fix: Remove deprecated `comfy.ldm.chroma.layers` import before ComfyUI removes the stubs (#206)
  - `ChromaSingleStreamBlock` / `ChromaDoubleStreamBlock` were already `None` (deprecated)
  - Import was dead code — removed to prevent future startup failure
  - File: `models.py`

- fix: ImageSharpenFS and all frequency separation nodes output float64 tensors causing dtype mismatch downstream (#219, #229)
  - Cast outputs to float32 in `Frequency_Separation_Hard_Light`, `Frequency_Separation_Hard_Light_LAB`,
    `Frequency_Separation_Hard_Light_Vivid`, `Frequency_Separation_Linear_Light`, `Frequency_Separation_FFT`,
    and `RGB_to_LAB` classes in `images.py`
  - Internal processing stays float64 for numerical precision; only outputs are cast
  - Also fixes MPS (Mac) compatibility since MPS doesn't support float64

- fix: scheduler list concatenation breaks references held by SwarmUI and other tools (#220)
  - Changed `list = list + ["beta57"]` to `list.append("beta57")` in 4 locations in `res4lyf.py`
  - Preserves in-place references so schedulers registered after RES4LYF are still visible

- fix: FlashAttention custom_op registration causes dispatcher assert on Torch 2.9+ (#225, #210)
  - Added check for already-registered `torch.ops.flash_attention.flash_attn` before calling `@torch.library.custom_op`
  - If already registered, uses plain wrapper function instead of re-registering
  - Broadened exception catch from `AttributeError` to `Exception` for schema assertion errors
  - File: `sd/attention.py`

- fix: SyntaxWarning from invalid escape sequence `\h` in Python 3.12+ (#185)
  - Changed `"$Δ \hat{t}$"` to `r"$Δ \hat{t}$"` (raw string) in `helper_sigma_preview_image_preproc.py`

- Applied PR #223: Fixed CUDA device mismatch errors in `beta/rk_method_beta.py`
  - Added `comfy.model_management` import
  - Modified two `__call__` methods to ensure all tensors are moved to same device before computation
  - Prevents "Expected all tensors to be on the same device, but got mat1 is on cpu, different from other tensors on cuda:0" errors
  - Credits: @1506086927

- Applied PR #218: Added `beta57` scheduler registration in `__init__.py`
  - Fixes scheduler mismatch errors with KSampler
  - Addresses issue #161 with return type mismatch between linked nodes
  - Credits: @jeremymeyers

- Applied PR #211: Fixed return type mismatch errors with defensive scheduler handling
  - Modified `helper.py` and `legacy/helper.py` to defensively read scheduler names from comfy.samplers
  - Added import-time patch in `res4lyf.py` to ensure beta57 is visible to node definitions
  - Prevents scheduler mismatch errors when nodes are defined at import time
  - Credits: @jeremymeyers

- Applied PR #205: Fixed batch size mismatch for Ultimate SD Upscale tiling
  - Added `_broadcast_batch_dimension()` static method in `flux/layers.py`
  - Modified `flux/model.py` to use per-condition latent slice (x_cond) instead of full batch
  - Expanded text tensors to match image batch size when using tiled processing
  - Prevents RuntimeError when using Ultimate SD Upscale or Face Detailer with tiling
  - Credits: @EricRollei

- Applied PR #195: Updated requirements.txt
  - Removed specific numpy version requirement (>=1.26.4)
  - Allows ComfyUI to manage numpy version compatibility
  - Prevents conflicts with other packages requiring different numpy versions
  - Credits: @wzgrx

## Notes

### Community PRs Applied
- These changes were backported from pending pull requests to ClownsharkBatwing/RES4LYF
- PR #223: https://github.com/ClownsharkBatwing/RES4LYF/pull/223
- PR #218: https://github.com/ClownsharkBatwing/RES4LYF/pull/218
- PR #211: https://github.com/ClownsharkBatwing/RES4LYF/pull/211
- PR #205: https://github.com/ClownsharkBatwing/RES4LYF/pull/205
- PR #195: https://github.com/ClownsharkBatwing/RES4LYF/pull/195
