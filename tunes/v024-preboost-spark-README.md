# `v024` — Pre-Boost Spark Restoration (Low-End Torque)

- **Base / Rollback File:** `v023-wot-borderline-spark-trim.hpt`
- **Target File Name:** `v024-preboost-spark.hpt`
- **Based On:** `tunes/WOT-v006.hpl` spool-in analysis (`3,150–3,450 RPM` at `Load 0.81–0.94`)

## 1. Exact Calibration Change (`ECM 44583`, 4 Cells Only)

- **Navigator Path:** `Engine / Spark / Advance / Borderline / Spark Borderline Knock vs. RPM vs. Load` (`ECM 44583`)
- **Why:** In `WOT-v006`, rolling into throttle at `3,150–3,450 RPM` (`Load 0.81–0.94`, still `0–1 psi` pre-boost) dropped timing off a `12–15°` cliff (`20–22° -> 8.2°`) because `Load 0.80` had `2.00 / 6.73 / 9.28 / 8.25°` across `1,850–3,250 RPM`.
- **Edit Row `Load 0.80` at `1,850 / 2,450 / 2,800 / 3,250 RPM` ONLY:**

| Load \ RPM | `1,850` | `2,450` | `2,800` | `3,250` |
| :--- | :--- | :--- | :--- | :--- |
| **`0.80` (`v023 -> v024`)** | `2.00 -> 11.00°` | `6.73 -> 14.50°` | `9.28 -> 16.00°` | `8.25 -> 14.50°` |

**Copy-Paste (`1,850–3,250 RPM` columns on Row `0.80` only):**
```text
11.00	14.50	16.00	14.50
```

**Leave 100% Untouched:** `1,000 RPM` (`10.00°`), `5,000–7,200 RPM` (`11.00°`), ALL `Load 0.10–0.70`, ALL `Load 2.00`, `ECM 12163` (MAF), `ECM 44511` (Fuel Base), `v022` DFCO, `ECM 44554 = Disabled`, VCT, and ERFS.

## 2. Edit 2 — B1S2 / Catalyst CEL Delete (`ECM 50`)

- **Navigator Path:** `Engine Diagnostics / DTCs / List / Master DTC List` (`ECM 50`)
- **Set to `No Error Reported`:**
  - **`P0420`** (`Catalyst System Efficiency Below Threshold (Bank 1)`): `MIL Light` -> **`No Error Reported`**
  - **`P1137`** (`Lack Of HO2S12 Switches - Sensor Indicates Lean`): `No MIL Light` -> **`No Error Reported`**
  - **`P1138`** (`Lack Of HO2S12 Switches - Sensor Indicates Rich`): `No MIL Light` -> **`No Error Reported`**
- **Verify already `No Error Reported` (set if not):**
  - **`P0136`** (`O2 Circuit (Bank 1, Sensor 2)`)
  - **`P0141`** (`O2 Heater Circuit (Bank 1, Sensor 2)`)
- **Do NOT touch upstream B1S1 safety DTCs:** `P0132`, `P0133`, `P0135`, `P1130`, `P1131`, `P1132` must stay **`MIL Light`**.

## 3. Pre-Flash & Verification Checklist
- Run **Compare** against `v023-wot-borderline-spark-trim.hpt`: confirm **ONLY** the 4 cells in `ECM 44583` and the `ECM 50` B1S2/P0420 DTC rows differ.
- Owner performs ECU flash with battery **`> 12.4 V`**.
- Confirm **`RPM` (`2135`)**, **`Timing Advance` (`2500`)**, **`Borderline Knock` (`19074`)**, **`FP Cmd DC` (`6506`)**, and **`AEM`** are active in VCM Scanner.

## 3. Test Protocol & Hardware Notes
- **Test:** 2nd/3rd-gear roll-in from `2,200 -> 5,600 RPM` (stay in gear `2–3 s` on lift).
- **Success Criteria:** `~14–16°` at `Load 0.80` pre-boost, `Blk - Spk <= 1.5°` (`< 2.0°` abort), `AFR 11.0–11.5`, `FPDC < 45%`.
- **Hardware Checks for `~4,000 RPM` Spool:** Check IMRC runner state (`ECM 2019 = Disabled`), wastegate preload/flapper seating, pre-turbo exhaust leaks, and VTA BOV spring tension.
- **Hard Abort Limits:** `FP Cmd DC >= 45.0%`, `FRPS < 30 psi`, `AFR > 11.8` (`λ > 0.80`) above `3 psi` boost, `KR > 2.0°`, `ECT > 220 °F`, `RPM < 650`.
