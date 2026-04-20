# Phase 3 Report: Resilience & Worker Rebuild

## Completion: 100%

## What Was Done

### 1. StorageAdapter - Unified LS -> IDB -> Memory Degradation
- **Created**: `TU.StorageAdapter` class with explicit 3-tier degradation:
  1. **localStorage** (fast, synchronous) - default mode
  2. **IndexedDB** (async fallback) - when LS quota exceeded
  3. **In-memory Map** (session-only) - when both LS and IDB fail
- **Key features**:
  - `get(key)` / `set(key, value)` - synchronous API (same as before)
  - `getAsync(key)` / `setAsync(key, value)` - async with IDB fallback
  - **Quota errors are explicitly reported** through `TU.Safe.reportError` instead of silently swallowed
  - `status()` method returns current mode, degradation reason, and quota state
- **Integration**: The `AppServices.get("storage")` service now delegates to StorageAdapter when available, providing transparent degradation for all existing code

### 2. BlockRegistry - Stable ID Mapping with Palette Support
- **Created**: `TU.BlockRegistry` class for deterministic block ID management:
  - `register(name, id)` - register core blocks with known IDs
  - `registerDynamic(name, def)` - allocate IDs for mod/patch blocks (starts at 200+)
  - `freeze()` - lock registry after game starts (prevents runtime mutations)
  - `generatePalette()` - create name->id mapping for save file headers
  - `remapFromPalette(savedPalette, tileData)` - remap tile data from old saves that used different IDs
- **Initialization**: All core BLOCK enum entries are registered and frozen after BLOCK_DATA initialization
- **Impact**: When loading old saves, the palette can be used to remap block IDs even if the order changed

### 3. Storage Service Enhanced
- **Before**: `AppServices.get("storage").set()` directly called `localStorage.setItem()` with `catch(e){console.warn('[Catch]',e);}` - quota errors were invisible
- **After**: Delegates to StorageAdapter which properly reports quota errors through `TU.Safe.reportError` and automatically degrades to IDB/memory

## New Architecture Components
| Component | Location | Purpose |
|---|---|---|
| `TU.StorageAdapter` | After IndexedDBStorage | LS -> IDB -> Memory degradation |
| `TU.BlockRegistry` | After IndexedDBStorage | Stable block ID management |
| `TU._storageAdapter` | Global singleton | Active storage adapter instance |
| `TU._blockRegistry` | Global singleton | Active block registry instance |

## Backup
- `part4_phase3_resilience.html`

## Verification Checklist
- [x] StorageAdapter provides LS -> IDB -> Memory degradation
- [x] Quota errors explicitly reported (not swallowed)
- [x] BlockRegistry initialized from BLOCK enum
- [x] BlockRegistry frozen after init
- [x] Palette generation for save headers
- [x] Remap support for loading old saves
- [x] AppServices storage delegates to StorageAdapter
- [x] No breaking changes to existing storage API
