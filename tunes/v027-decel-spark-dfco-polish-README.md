# `v027` — Post-WOT Decel Spark + Extended DFCO Delay Polish

- **Base / Rollback File:** `v026-boost-ramp-antishuffle.hpt` (used for `logs/WOT-v010.hpl`)
- **Target File Name:** `v027-decel-spark-dfco-polish.hpt` (**`File -> Save As...`** before editing)
- **Based On:** [`docs/2026-12-08-wot-v010-review.md`](../docs/2026-12-08-wot-v010-review.md) (`logs/WOT-v010.hpl`)

## 1. Exact Calibration Changes (2 Parameters)

| ECM ID | Parameter Name | VCM Editor Navigator Path | `v026` | Set `v027` To | Why |
| :---: | :--- | :--- | :---: | :---: | :--- |
| **`44497`** | `DFCO Closed Throttle Delay Extended` | `Engine / Fuel / Cutoff, DFCO / Deceleration Fuel Cutoff` | `1.00` | **`0.25 s`** | Matches `ECM 44496 = 0.25 s` so post-WOT `Injector Cut` engages in `0.25 s` instead of waiting `1.00 s` |
| **`44605`** | `Spark Decel vs. RPM vs. ECT` (**`Row 60` & `Row 100` ONLY**, `2,000` & `3,000 RPM`) | `Engine / Spark / Advance / Transient / Spark Decel vs. RPM vs. ECT` | `12.00 / 5.00°` | **`13.00 / 14.00°`** | Eliminates the `7.0–7.8°` decel spark valley at `2,500–3,400 RPM` right where DFCO exits (`2,600 RPM`) |

**`ECM 44605` Full `Row 60` & `Row 100` Verification (`800–6,000 RPM`):**
```text
14.00	14.00	13.00	14.00	15.00	16.00	17.00
```
*(Leave `Rows -20, 20, 200` and `800 / 1,000 / 4,000 / 5,000 / 6,000 RPM` untouched.)*

**Leave 100% Untouched:** `v025` `ECM 12163` MAF curve, `v025` `ECM 44412` VCT, `v026` `ECM 44504 = 0.60` & anti-shuffle (`44771/44776/44607`), `v024` `ECM 44583` spark & `ECM 50` DTCs, `ECM 44511` Fuel Base, `v022` DFCO RPM/VSS gates (`2290 = 3,000`, `2291 = 2,600`, `44491 = 25`), `ECM 44554 = Disabled`, and ERFS/FRPS.

## 2. Pre-Flash, Scanner & Validation Checklist

- Run **Compare** against `v026-boost-ramp-antishuffle.hpt`: confirm **ONLY** `ECM 44497` and `ECM 44605` (`Row 60 & 100 @ 2,000/3,000 RPM`) differ.
- Owner performs ECU flash with battery **`> 12.4 V`**.
- Keep `FP Cmd DC (6506)`, `VSS (8000)`, and `PW (6202)` active in VCM Scanner.
- **Test:** 2nd/3rd-gear pull to `5,400–5,500 RPM` + lift. Confirm `Injector Cut` engages in `~0.25–0.40 s` (down from `1.00 s`) and `Closed Thr. Decel` spark stays `>= 12.5–14.0°` across `2,500–3,400 RPM` (no `7°` valley).
- **Final Hardware Cap:** Keep **`<= 5,400–5,500 RPM` shift cap** until fuel pump upgrade (`FP Cmd DC >= 45.0%` hard stop); convert VTA BOV to recirculating BPV / blow-through MAF for permanent clutch-in stall immunity.
