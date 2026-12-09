# `v026` — Boost Fuel Ramp + Anti-Shuffle / Tip-In Spark Fix

- **Base / Rollback File:** `v025-upper-wot-fuel-safety.hpt` (used for `logs/WOT-v009.hpl`)
- **Target File Name:** `v026-boost-ramp-antishuffle.hpt` (**`File -> Save As...`** before editing)
- **Based On:** [`docs/2026-12-08-wot-v009-review.md`](../docs/2026-12-08-wot-v009-review.md) (`logs/WOT-v009.hpl`)

## 1. Exact Calibration Changes (4 Parameters)

| ECM ID | Parameter Name | VCM Editor Navigator Path | `v025` | Set `v026` To | Why |
| :---: | :--- | :--- | :---: | :---: | :--- |
| **`44504`** | `Open Loop Delay Blending Ramp` | `Engine / Fuel / Open Loop / Base / Open Loop / Open Loop Delay Blending Ramp` | `0.10` | **`0.60`** | Cuts `1.00 -> 0.76 λ` ramp from `~2.40 s` to `~0.40 s`, eliminating `12.0–13.1 AFR` post-shift/roll-in boost lean spikes |
| **`44771`** | `Torque Oscillation Module` | `Engine / Torque Management / General / General / Torque Oscillation Module` | `Enabled` | **`Disabled`** | Eliminates `10 Hz` anti-shuffle spark chop (`-5.5°` to `+6.0°`) during boost roll-in & post-shift torque rise |
| **`44776`** | `Spark Torque Ratio Limit vs. Requestor` (**Row 14 `OSCMOD / Anti-Shuffle` ONLY**) | `Engine / Torque Management / General / Torque Ratio / Spark Torque Ratio Limit vs. Requestor` | `0.250` | **`1.000`** | Failsafe forbidding anti-shuffle torque-ratio spark retard (leave all other rows untouched) |
| **`44607`** | `Spark Tip-In Torque Control RPM Min` | `Engine / Spark / Advance / Transient / Spark Tip-In Torque Control RPM Min` | `775` | **`7,500`** | Above redline — disables tip-in torque spark cuts |

**Leave 100% Untouched:** `v025` `ECM 12163` MAF curve, `v025` `ECM 44412` VCT, `v024` `ECM 44583` spark & `ECM 50` DTCs, `ECM 44511` Fuel Base, `v022` DFCO, `ECM 44554 = Disabled`, `ECM 44770` (`Torque Module = Enabled`), `ECM 44801` (`Traction Control`), and all ERFS/FRPS tables.

## 2. Pre-Flash, Scanner & Test Protocol

- Run **Compare** against `v025-upper-wot-fuel-safety.hpt`: confirm **ONLY** the 4 parameters above differ.
- Owner performs ECU flash with battery **`> 12.4 V`**.
- **Re-enable `Fuel Pump Commanded DC` (`6506`)** in VCM Scanner (`0` samples in `WOT-v008` and `WOT-v009`!).
- **Test:** 2nd -> 3rd gear roll-in + shift to **`5,500 RPM`** (stay in gear `2–3 s` on lift). Confirm AFR hits `<= 11.5` within `~0.5 s` of throttle application/shift (no `12.0–13.1 AFR` boost ramp lag), `0` `Torque Control` spark chop during pulls, `FRPS >= 33 psi`, `FP Cmd DC < 45.0%`, and `Blk - Spk <= 1.5°`.
- **Hardware Cap:** Keep **`<= 5,500 RPM` shift cap** until the in-tank fuel pump is upgraded.
- **Hard Abort Limits:** `FP Cmd DC >= 45.0%`, `FRPS < 30 psi`, `AFR > 11.8` (`λ > 0.80`) above `3 psi` boost, `Blk - Spk > 2.0°`, `ECT > 220 °F`, `RPM < 650`.
