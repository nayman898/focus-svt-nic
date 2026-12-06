# `v022` — DFCO RPM Window Fix (Anti-Stall)

- **Base / Rollback File:** `v021-o2-temp-dfco-wot-maf.hpt`
- **Target File Name:** `v022-dfco-rpm-exit.hpt`
- **Based On:** [`docs/2026-12-05-wot-v004-review.md`](../docs/2026-12-05-wot-v004-review.md) (`logs/WOT-v004.hpl`)

## 1. Exact Calibration Changes (3 DFCO Scalars Only)

Leave `ECM 12163` (MAF), `ECM 44511` (Fuel Base), WOT spark, `ECM 44554 = Disabled`, and ERFS 100% untouched.

1. **`ECM 2290` (`Minimum RPM to Allow DFCO`):** `1,800` -> **`3,000 RPM`**
   - *Path:* `Engine / Fuel / Cutoff, DFCO / Deceleration Fuel Cutoff / Minimum RPM to Allow DFCO`
2. **`ECM 2291` (`Maximum RPM to Disable DFCO`):** `1,500` -> **`2,600 RPM`**
   - *Path:* `Engine / Fuel / Cutoff, DFCO / Deceleration Fuel Cutoff / Maximum RPM to Disable DFCO`
3. **`ECM 44491` (`Minimum VSS to Allow DFCO`):** `18.00` -> **`25.00 mph`**
   - *Path:* `Engine / Fuel / Cutoff, DFCO / Deceleration Fuel Cutoff / Minimum VSS to Allow DFCO`

**Why:** In `WOT-v004`, `v021` nailed WOT fueling (`10.88–11.56 AFR` to `5,860 RPM`) and in-gear DFCO (Pull 2), but on Pull 4's `~1,600 RPM/s` clutch-in drop, `ECM 2291 = 1,500 RPM` left `< 0.4 s` above idle to restore fuel, causing a stall. Raising the DFCO window to `3,000 / 2,600 RPM` (`>= 25 mph`) gives `> 1.0 s` of fueled recovery above idle.

## 2. Pre-Flash & Scanner Checklist
- Run **Compare** against `v021-o2-temp-dfco-wot-maf.hpt`: confirm **ONLY** `ECM 2290`, `ECM 2291`, and `ECM 44491` differ.
- Owner performs ECU flash with battery **`> 12.4 V`**.
- **Mandatory VCM Scanner Check:** Confirm **`Fuel Pump Commanded DC`**, **`Knock Retard`**, **`Vehicle Speed`**, **`STFT Bank 1`**, and **`IPW Cyl 1`** are actively updating live before the next pull (they logged `0` samples in `WOT-v004.hpl`).

## 3. Test Protocol & Hard Abort Limits
- **Test 1 (In-Gear Lift):** 3rd-gear WOT pull to `5,800 RPM`, lift off throttle **in gear** for `2–3 s` (confirm clean `Injector Cut` above `3,000 RPM` and clean fuel restoration by `2,600 RPM`).
- **Test 2 (Clutch-In Lift):** 3rd-gear pull to `5,500–5,800 RPM`, then clutch-in lift (confirm DFCO exits cleanly above `2,600 RPM` and no stall).
- **Shift Cap:** Keep **`<= 5,800–6,000 RPM`** until the in-tank fuel pump is upgraded.
- **Hard Abort Limits:** `FP Cmd DC >= 45.0%`, `FRPS < 30 psi`, `AFR > 11.8` (`λ > 0.80`) above `3 psi` boost, `KR > 2.0°`, `ECT > 220 °F`, `RPM < 650`.
