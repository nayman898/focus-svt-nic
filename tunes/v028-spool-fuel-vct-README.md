# `v028` — Spool-In Fueling + VCT Polish

- **Base / Rollback File:** `v027-decel-spark-dfco-polish.hpt` (used for `logs/WOT-v011.hpl`)
- **Target File Name:** `v028-spool-fuel-vct.hpt` (**`File -> Save As...`** before editing)
- **Based On:** `logs/WOT-v011.hpl` Pull 1 spool-in analysis (`2,733 -> 3,580 RPM`)

## 1. Exact Calibration Changes (2 Tables Only)

### Edit 1 — `ECM 44511` (`Fuel Base vs. RPM vs. TPS`, `31.2%–68.4%` @ `2,500 / 3,500 RPM` Only)
- **Navigator Path:** `Engine / Fuel / Open Loop / Base / Base Fuel / Fuel Base vs. RPM vs. TPS`
- **VERIFY UNITS ARE `Lambda`!**
- **Why:** In `WOT-v011` Pull 1, `ECM 44511` dumped `10.58–11.48 AFR` while still at `0–2 psi` (`Load 0.79–0.98`), cooling exhaust enthalpy and bogging NA torque before boost arrived.

| TPS Row | `2,500 RPM` (`v027 -> v028`) | `3,500 RPM` (`v027 -> v028`) | `4,000–7,400 RPM` |
| :---: | :---: | :---: | :--- |
| **`31.2%`** | `0.80 ->` **`0.85`** | `0.80 ->` **`0.80`** (Keep) | Keep untouched |
| **`35.2%`** | `0.80 ->` **`0.85`** | `0.80 ->` **`0.80`** (Keep) | Keep untouched |
| **`39.1%`** | `0.76 ->` **`0.85`** | `0.76 ->` **`0.80`** | Keep untouched (`0.76`) |
| **`53.7%`** | `0.76 ->` **`0.85`** | `0.76 ->` **`0.80`** | Keep untouched (`0.76`) |
| **`68.4%`** | `0.76 ->` **`0.85`** | `0.76 ->` **`0.80`** | Keep untouched (`0.76`) |

**Copy-Paste (`5 × 2` block — click `Row 31.2% / Col 2,500 RPM` and paste):**
```text
0.85	0.80
0.85	0.80
0.85	0.80
0.85	0.80
0.85	0.80
```
*(Leave `1,000 RPM`, `4,000–7,400 RPM`, and `15.6%–23.4% TPS` 100% untouched.)*

### Edit 2 — `ECM 44412` (`VCT Angle vs. RPM vs. Load`, 2 Cells Only on Row `Load 0.80`)
- **Navigator Path:** `Engine / Airflow / Variable Camshaft / Configuration / VCT Angle vs. RPM vs. Load`
- **`Load 0.80 @ 3,500 RPM`:** `-26.00 ->` **`-32.00°`**
- **`Load 0.80 @ 4,500 RPM`:** `0.00 ->` **`-6.00°`**
- **Leave all other rows/columns untouched** (`Load 1.00 @ 4,500–7,200 RPM` stays strictly `0.00°` — zero boost reversion).

**Leave 100% Untouched:** `ECM 12163` (MAF), `ECM 44583` (spark), `ECM 44504 = 0.60`, `ECM 44771/44776/44607` (anti-shuffle), `ECM 44605` (decel spark), `ECM 44496/44497 = 0.25 s`, `v022` DFCO RPM/VSS gates, `ECM 44554 = Disabled`, `ECM 50` DTCs, and ERFS/FRPS.

## 2. Pre-Flash, Verification & Hardware Notes
- Run **Compare** against `v027-decel-spark-dfco-polish.hpt`: confirm **ONLY** the `10` cells in `ECM 44511` (`31.2%–68.4%` @ `2,500 / 3,500 RPM`) and `2` cells in `ECM 44412` (`Load 0.80` @ `3,500 / 4,500 RPM`) differ.
- Owner performs ECU flash with battery **`> 12.4 V`**.
- **Test:** 3rd-gear roll-in from **`2,500 -> 5,400–5,500 RPM`** (stay in gear `2–3 s` on lift). Confirm `2,500–3,200 RPM` off-boost pulls around **`12.0–12.5 AFR`**, transitions to **`<= 11.5 AFR` by `3,500–3,700 RPM` (`Load >= 1.00`)**, `Blk - Spk <= 1.5°`, `FRPS >= 33 psi`, and `FPDC < 45.0%`.
- **Hardware Spool Note:** Adding a ball-and-spring **MBC** (or 3-port EBC) + checking wastegate preload, pre-turbo exhaust leaks, and charge-pipe/BOV leaks is the biggest `500–800 RPM` spool improvement.
- **Hard Abort Limits:** `FP Cmd DC >= 45.0%`, `FRPS < 30 psi`, `AFR > 11.8` (`λ > 0.80`) above `3 psi` boost, `Blk - Spk > 2.0°`, `ECT > 220 °F`, `RPM < 650`. Keep **`<= 5,400–5,500 RPM` shift cap** until fuel pump upgrade.
