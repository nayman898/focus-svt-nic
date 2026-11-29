# v012 — Low-Speed Dashpot Clip (`ECM 32945`: `0.25 → 0.40 lb/min`)

**Status: Ready to build and test (staged parked-to-closed-area progression).**

Build via **File → Save As** from the exact `v011-o2-heater.hpt` file used for `Datalog-v028.hpl`. Save as **`v012-dashpot-clip.hpt`**. Retain `v011-o2-heater.hpt` as immediate rollback and record both filenames, byte counts, and SHA-256 hashes in [`revisions.json`](revisions.json).

---

## Why Only `ECM 32945` Changes (`Datalog-v026`–`v028` Summary)

- **`v011` (`Datalog-v028.hpl`) confirmed idle fueling and cooling-fan stability:** Warm idle (`1,040 RPM` target) and all three holds (`2,155 / 2,595 / 3,041 RPM`) held **`+0.55%` median `STFT Bank 1`** (`±0.85%` across `0.70–1.52 V` MAF) and **`14.585 AFR` median** on `AEM 30-(03x0,2340,5130)`, with rail pressure steady at **`39.93 psi`** and **zero stalls**. **Keep `ECM 12163` (MAF) untouched.**
- **What still needs headroom (`3,041 RPM` release with fan ON):** Releases #1 (`2,155 RPM` -> `955.0 RPM` min, `+2.73 s` settle) and #2 (`2,595 RPM` -> `912.8 RPM` min, `+3.56 s` settle) passed cleanly, but Release #3 (`3,041 RPM` at `196 °F`) suffered a second dip to **`831.5 RPM`** (`+9.20 s` settle). Within `0.5 s` of throttle lift on all three holds, `IAC DC` dropped straight to `47.4–48.1%` (barely above `46.8%` warm idle) because **`ECM 32945`** still caps low-speed dashpot airflow at `0.25 lb/min`.
- **Single-hypothesis scope:** Raising the `0 / 10 / 15 mph` clip from `0.25` to **`0.40 lb/min`** tests whether additional dashpot airflow eliminates the second dip above `2,600 RPM` and supports low-speed clutch-in stops. Do not bundle MAF or EVAP edits into `v012`.

---

## Exact Edit in VCM Editor (`1` Table Only)

Open `v011-o2-heater.hpt`, **Save As** **`v012-dashpot-clip.hpt`**, and search **`32945`** in Parameter Navigator:
- **Path:** `Engine / Idle / Airflow / Dashpot Clip / Idle Dashpot Max Clip vs. VSS`
- Keep all `v011` edits (`ECM 32916 = 100%`, `44582 = +4.00°`, `44218/44217 = 1,050 RPM`, `2291 = 1,100 RPM`, `32984`, `32988`) and all ERFS / FRPS (`ECM 6950 = 0.484`, `ECM 7596` linear transfer) / MAF / VCT / boost spark / fan cells unchanged.

| Vehicle Speed (`mph`) | `v011` (`lb/min`) | **`v012` Target (`lb/min`)** | Action |
| :---: | :---: | :---: | :--- |
| **`0`** | `0.25` | **`0.40`** | Raise low-speed clip |
| **`10`** | `0.25` | **`0.40`** | Raise low-speed clip |
| **`15`** | `0.25` | **`0.40`** | Raise low-speed clip |
| `20` | `0.60` | `0.60` | Keep untouched |
| `40` | `0.60` | `0.60` | Keep untouched |
| `100` | `1.00` | `1.00` | Keep untouched |

---

## Pre-Flash Verification & Scanner Channel Fix

1. **Whole-File Compare:** Save, reopen `v012-dashpot-clip.hpt`, and run **Compare -> Open Compare File... -> `v011-o2-heater.hpt`** to confirm **only `ECM 32945` (`0 / 10 / 15 mph`)** changed.
2. **Owner Flash Safety:** Owner performs all ECU writes with battery voltage **above `12.4 V`**. Retain `v011-o2-heater.hpt` as immediate rollback. [Repository rules](../AGENTS.md)
3. **Fix Dropped Scanner Channels Before Moving Checks:**
   In `Datalog-v028.hpl`, polling too many ECM channels dropped **`Fuel Pump Commanded DC (6506)`** (`n = 0`) and **`O2 Voltage B1S1 (6100)`** (`n = 0`).
   - **Remove** redundant `Equivalence Ratio Commanded (6005)` and `Open Loop FMEM (12947)` from the active Scanner channel list so **`Fuel Pump Commanded DC (6506)`**, **`O2 B1S1 (6100)`**, **`Vehicle Speed (VSS)`**, **`Engine RPM (2135)`**, **`IAC DC (2082)`**, **`FRPS (6507)`**, **`STFT Bank 1 (6304)`**, **`Timing Advance (2500)`**, **`Control Module Voltage (2100)`**, **`ECT (2124)`**, **`IAT (2127)`** (`1 s` interval), and **`AEM 30-(03x0,2340,5130)`** all update together before moving the car.
4. **Physical EVAP Inspection (For Potential `v013`):**
   - `Datalog-v028.hpl` showed a `4–8 s` post-release lean tail (`effPW` `-12%` to `-16%`, `AEM 16.7–18.01 AFR`, `STFT` climbing `+6.9%..+8.6%` then settling back to `0%`) after every hold. Inspect whether the **EVAP canister purge line/valve** (`ECM 45691/45692 = Enabled`) is physically connected with a boost-rated check valve or capped/deleted — if connected/uncontrolled and the lean tail persists on `v012`, log `EVAP Purge` to evaluate an isolated `v013` EVAP test.

---

## Staged Validation Protocol

1. **Stage 1 — Parked Idle & Throttle Releases (`175–195 °F ECT`, no boost):**
   - Log warm idle (`~30 s`), then repeat `2,150 → 2,600 → 3,000 RPM` holds (`~10 s` each) with clean throttle releases and `20 s` settle windows.
   - **Pass criteria:** Every release stays **`>= 850 RPM`** (no second dip `< 800 RPM`), settles within **`±75 RPM` of `1,040 RPM` (`965–1,115 RPM`) within `5 s`**, and exhibits **no idle hang**.
2. **Stage 2 — Closed-Area Moving Check (ONLY if Stage 1 passes AND `6506 FP Cmd DC` + `VSS` are live):**
   - Perform walking-speed forward/reverse maneuvering and **`15–25 mph` no-boost clutch-in stops** in a closed area before any public-road driving.
   - **Hard Abort Conditions:** Any stall, **`RPM < 650`**, **`FRPS < 30 psi`** (`< ~2.21 V`), **`FP Cmd DC >= 45.0%`**, **`ECT > 220 °F`**, or boost **`> 3 psi` with `AFR > 11.8` (`λ > 0.80`)**. Roll back to `v011-o2-heater.hpt` if recovery worsens or hangs.

[Full `Datalog-v026`–`v028` review](../docs/2026-11-29-v026-v028-review.md) | [Prior `v011` build sheet](v011-o2-heater-README.md)
