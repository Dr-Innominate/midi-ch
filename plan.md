# MIDI-CH Pro Drums Enhancement Plan

## Goal
Enhance the drums converter to produce more accurate Clone Hero / YARG compatible Pro Drums charts on Expert, with automatic mapping support for both General MIDI and Superior Drummer 3 (SD3) drum MIDI.

---

## Current State & Problems Identified

### 1. Incomplete/Incorrect Clone Hero Pro Drums Output

**Problem:** The `.chart` output format has several gaps vs the [official spec](https://github.com/TheNathannator/GuitarGame_ChartFormats):

- **No Expert+ / 2x Kick support**: MIDI note 36 maps to `d11` (outputs `N 32`) but there's no way to distinguish "regular kick on note 36" vs "2x kick pedal". The converter hardcodes note 35 → d8 (kick) and note 36 → d11 (double kick), but in most MIDI files both 35 and 36 are regular kicks. The user should be able to toggle whether note 36 is a 2x kick or regular kick.

- **Cymbal modifier notes are wrong**: The code outputs `N 66`, `N 67`, `N 68` for cymbal flags, which is the `.chart` format. This is correct for `.chart` export but the mapping logic is inverted vs the standard — in Clone Hero Pro Drums, **Yellow/Blue/Green default to cymbals**, and the modifiers (`.chart` notes 66/67/68, `.mid` notes 110/111/112) mark them as **toms**. The current code treats d2/d4/d6 as cymbals and adds the modifier, but the modifier should be on the **tom** notes (d3/d5/d7), not the cymbal notes.

- **No accent/ghost note support**: The spec supports dynamics via velocity — velocity 127 = accent, velocity 1 = ghost. The codebase tracks velocity (`unChartedNotes[i][5]`) but never outputs it. The accent checkbox (d9) is disabled/WIP.

- **No Star Power / Overdrive markers**: No `N 2` (SP phrase) generation.

- **No drum fill markers**: No activation lane generation.

- **No drum roll / swell markers**: No flam, roll, or swell detection.

### 2. No SD3 MIDI Mapping Support

**Problem:** SD3 uses an extended MIDI note range with many articulations per instrument:
- Hi-hat has 24+ articulations across notes 10-26, 42, 44, 46
- Ride has articulations on notes 51, 53, 59 plus extended range 96-105
- Crash variants on notes 27-31 overlap with GM2 percussion
- Tom rim shots, snare flams, etc. use non-GM note numbers

The current `drumNames` dictionary only has GM-standard kit names and doesn't recognize SD3 articulations. SD3 MIDI files will show many notes as "MIDI XX" with no default checkbox assignments.

### 3. Default Mapping Inaccuracies for General MIDI

**Problem:** Several default checkbox assignments are suboptimal:
- **MIDI 44 (Pedal Hi-Hat)**: Not checked for any pad by default — should map to Yellow cymbal (d2) or Kick
- **MIDI 37 (Side Stick)**: Correctly mapped to Red (d1), good
- **MIDI 52 (Chinese Cymbal)**: Mapped to Blue cymbal (d4) — reasonable
- **MIDI 55 (Splash Cymbal)**: Mapped to Blue cymbal (d4) — should arguably be Green cymbal (d6) to distinguish from ride
- **MIDI 80/81 (Mute/Open Triangle)**: Mapped to Blue cymbal (d4) — these are percussion, not cymbals; should arguably be unmapped or mapped differently
- **MIDI 39 (Hand Clap)**: Not mapped by default — should map to Red (snare)

### 4. Tom/Cymbal Modifier Logic is Inverted

**Problem (Critical):** In Clone Hero/YARG Pro Drums:
- Yellow (note 98), Blue (99), Green (100) are **cymbals by default**
- Tom markers (110/111/112 in .mid, or 66/67/68 in .chart) make them **toms**

But the current code does the **opposite**:
- It adds cymbal modifiers to d2/d4/d6 (the cymbal checkboxes)
- It does NOT add tom modifiers to d3/d5/d7 (the tom checkboxes)

This means cymbals get a redundant cymbal flag, and toms don't get the required tom marker — making **all tom hits display as cymbals** in Clone Hero/YARG.

**Fix:** Swap the modifier logic — add `N 66/67/68` when d3/d5/d7 (tom pads) are checked, NOT when d2/d4/d6 (cymbal pads) are checked.

### 5. Only Expert Difficulty Generated

**Problem:** Only `[ExpertDrums]` is output. Clone Hero/YARG supports Hard/Medium/Easy drums too. While Expert-only is acceptable for a converter, the lack of lower difficulties means the chart won't have difficulty progression.

### 6. No `.mid` Export Option

**Problem:** The tool only exports `.chart` format. Many modern Clone Hero/YARG tools prefer `.mid` format for drums because it supports velocity (dynamics) natively.

---

## Implementation Plan (Prioritized)

### Phase 1: Critical Fixes (Must-Have)

#### 1.1 Fix Tom/Cymbal Modifier Logic
- **File:** `drums/script.js` lines 291-295
- Swap cymbal modifier output: emit `N 66/67/68` for tom checkboxes (d3/d5/d7), not cymbal checkboxes (d2/d4/d6)
- This is the single most impactful bug fix — currently ALL toms render as cymbals in-game

#### 1.2 Fix Default Checkbox Assignments
- **File:** `drums/script.js` lines 484-496
- Add MIDI 44 (Pedal Hi-Hat) → Yellow cymbal (d2) default
- Add MIDI 39 (Hand Clap) → Red/Snare (d1) default
- Remove MIDI 80/81 (Triangle) from Blue cymbal (d4) — these are auxiliary percussion, not typical drum kit cymbals
- Make MIDI 36 default to regular kick (d8) instead of 2x kick (d11) — most MIDI files use 36 as primary kick

#### 1.3 Add SD3 Drum Kit Preset
- **File:** `drums/script.js` — add new entry to `drumNames` dictionary
- Add `"sd3"` kit with articulation names for the extended note range (notes 10-127)
- Add SD3-specific default checkbox mappings so SD3 MIDI auto-maps correctly

### Phase 2: Feature Additions (High Value)

#### 2.1 Add Kit Preset Selector UI
- **File:** `drums/script.js` `loadHTMLcontent()` function
- Add a dropdown to select between "General MIDI", "SD3", "Auto-detect" preset
- When preset changes, re-apply default checkbox assignments
- Auto-detect: if MIDI contains notes in SD3-specific ranges (10-26, 96-127), suggest SD3 preset

#### 2.2 Add Accent/Ghost Note Support via Velocity
- **File:** `drums/script.js` lines 278-335
- Use `unChartedNotes[i][5]` (velocity) to output accent/ghost markers
- If velocity ≥ 110: output accent marker (`N 34` in `.chart`)
- If velocity ≤ 40: output ghost marker (`N 40` in `.chart`)
- Add UI toggle to enable/disable dynamics
- Add `E ENABLE_CHART_DYNAMICS` text event at the start

#### 2.3 Add 2x Kick Toggle
- **File:** `drums/script.js` — UI and output logic
- Add a global toggle: "Enable Expert+ / 2x Bass Pedal"
- When enabled, d11 outputs `N 32` (double kick); when disabled, d11 outputs `N 0` (regular kick)
- Default: disabled (treat both 35 and 36 as regular kick)

### Phase 3: Quality of Life (Nice-to-Have)

#### 3.1 Improve Tom-Cymbal Conflict Detection
- Detect when a tom and cymbal of the same color land on the same tick
- Auto-resolve by shifting one to an adjacent color lane
- Flag these conflicts in the preview with a warning color

#### 3.2 Add Multi-Difficulty Generation
- Generate Hard/Medium/Easy from Expert by:
  - Reducing note density (remove ghost notes, simplify rolls)
  - Collapsing cymbal variety (all cymbals → one lane)
  - Removing 2x kick notes on lower difficulties

#### 3.3 Add Star Power / Overdrive Auto-Generation
- Detect natural phrase boundaries (gaps > 1 beat)
- Place SP markers every ~8 measures or at logical section breaks

---

## Files to Modify

| File | Changes |
|------|---------|
| `drums/script.js` | Core logic fixes, SD3 preset, accent/ghost, 2x kick toggle, conflict detection |
| `drums/index.html` | New UI elements (kit preset dropdown, dynamics toggle, 2x kick toggle) |

## Estimated Scope
- Phase 1 (Critical fixes): ~300 lines changed
- Phase 2 (Features): ~200 lines added
- Phase 3 (QoL): ~300 lines added
