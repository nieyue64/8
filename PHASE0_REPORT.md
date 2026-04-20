# Phase 0 Report: Safety Net & Performance Baselines

## Completion: 100%

## What Was Done

### 1. Enhanced TU.Safe with Async Support & Error Classification
- **Added `runAsync()`**: Properly catches Promise rejections from async operations (Worker crashes, IDB writes, etc.) that the old synchronous `run()` could never catch
- **Added `reportError()`**: Centralized error reporting with severity classification (LOW/MEDIUM/HIGH/FATAL)
- **Added `classifyError()`**: Automatically classifies errors by context:
  - FATAL: save/storage/IDB quota failures, worker crashes
  - HIGH: rendering pipeline, game init failures
  - MEDIUM: audio, input, UI errors
  - LOW: everything else
- **Fatal errors now emit `fatal:error`** event AND show visible toast, no longer silently swallowed

### 2. Added GlobalErrorBoundary
- **`window.error` handler**: Catches synchronous uncaught errors with file/line context
- **`unhandledrejection` handler**: Catches unhandled Promise rejections (critical for async Worker/IDB ops that were previously invisible)
- **Rate limiting**: Max 20 fatal reports to prevent cascade spam

### 3. Fixed game:init:post Double-Fire
- **Root cause**: `Game.prototype.init()` emits `game:init:post` at its end (line ~24096). The `tu_experience_optimizations_v3` patch wrapped `init()` and emitted `game:init:post` AGAIN after `await _init.apply()` returned.
- **Impact**: All `game:init:post` listeners (tileLogic, machines, worker init, light sync) were called twice, causing first-frame stutter spikes
- **Fix**: Removed the duplicate emission from the patch, keeping only the original

### 4. Added PerfBaseline Tracker
- **`TU.PerfBaseline.recordFrame(ms)`**: Records frame time at end of each RAF loop iteration
- **`TU.PerfBaseline.recordTick(ms)`**: Records tick/update time after each update() call
- **`TU.PerfBaseline.getStats(key)`**: Returns p50/p95/p99/avg percentiles
- **`TU.PerfBaseline.report()`**: Full report with frame/tick stats + error count

## Files Modified
- `game.html` (working copy)

## Backup
- `part1_phase0_safety_net.html`

## Verification Checklist
- [x] TU.Safe.run still works for sync operations
- [x] TU.Safe.runAsync added for async operations
- [x] GlobalErrorBoundary catches unhandled rejections
- [x] game:init:post fires exactly once
- [x] PerfBaseline tracks frame/tick times with percentile stats
- [x] No breaking changes to existing API surface
