# Phase 2 Report: Pipeline & API Isolation

## Completion: 100%

## What Was Done

### 1. Unified PostFX Pipeline - Flattened 4 Onion Layers into 1
- **Before**: `applyPostFX` was wrapped 4 times in an onion chain:
  1. Layer 1 (patch): Base warm/cool/fog tints + vignette + grain
  2. Layer 2 (`__weatherPostTintInstalled`): Weather color tint + lightning flash
  3. Layer 3 (`__weatherPostTintOptimized`): "Optimized" re-wrapper that suppressed Layer 2's tint by temporarily zeroing fx.postA/fx.lightning, then re-applied with caching
  4. Layer 4 (`__underwaterFogInstalled`): Deep underground fog + underwater overlay
- **After**: Single flat function with 4 explicit pipeline stages:
  - **Stage 1**: Base effects (warm/cool/fog tints, vignette, grain)
  - **Stage 2**: Weather tint + lightning (with caching, merged from Layer 2+3)
  - **Stage 3**: Deep underground fog
  - **Stage 4**: Underwater overlay
- **Pre-set flags**: `__weatherPostTintInstalled`, `__weatherPostTintOptimized`, `__underwaterFogInstalled` are pre-set to `true` immediately after the unified pipeline, preventing old patches from wrapping again

### 2. Eliminated Mutual Suppression Anti-Pattern
- **Before**: Layer 3 would temporarily zero out `fx.postA` and `fx.lightning` before calling `prev()` (which called Layer 2), to prevent Layer 2 from applying the tint. Then Layer 3 re-applied the tint itself with caching. This "temporary value suppression" is extremely fragile.
- **After**: The tint is applied once, in one place, with caching. No mutual suppression needed.

### 3. PostFX Mode Check Moved to Pipeline Entry
- **Before**: Each layer independently checked `postFxMode` settings
- **After**: Single check at pipeline entry. If mode <= 0, the entire pipeline skips.

### Architecture Impact
- **JIT Optimization**: V8 can now inline-cache the single `applyPostFX` function instead of traversing 4 prototype chain lookups
- **Call Stack**: Reduced from 4 nested `prev.call(this, ...)` calls to 1 flat function
- **Cache Coherence**: Weather tint RGB cache and lightning gradient cache are reused inline without cross-layer coordination

## Monkey-Patches Neutralized
| Patch Flag | Status |
|---|---|
| `__weatherPostTintInstalled` | Pre-set to true; old wrapper skipped |
| `__weatherPostTintOptimized` | Pre-set to true; old wrapper skipped |
| `__underwaterFogInstalled` | Pre-set to true; old wrapper skipped |

## Backup
- `part3_phase2_pipeline.html`

## Verification Checklist
- [x] Unified pipeline includes all 4 stages
- [x] postFxMode check at entry
- [x] Weather tint with RGB caching
- [x] Lightning radial gradient with dimension caching
- [x] Deep underground fog overlay
- [x] Underwater screen overlay
- [x] Old wrapper flags pre-set to prevent re-wrapping
- [x] Pipeline event emitted at end for extensions
