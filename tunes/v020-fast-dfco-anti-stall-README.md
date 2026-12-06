# `v020` — Fast DFCO + Exhaust Temp Enrich Disable (Post-WOT Anti-Stall)

**Parent & Rollback:** Exact `v019-wot-maf-trim.hpt` used for [`WOT-v002.hpl`](../docs/2026-12-05-wot-v002-review.md)  
**Target Output File:** `tunes/v020-fast-dfco-anti-stall.hpt` (**`File -> Save As...`** before editing — never edit `v019` in place)  
**References:** [`WOT-v002` Review](../docs/2026-12-05-wot-v002-review.md) · [`v019` Build Sheet](v019-wot-maf-trim-README.md) · [`AGENTS.md`](../AGENTS.md) · [`TUNING_PRIORITIES.md`](../TUNING_PRIORITIES.md)

---

## 1. Hypothesis (One Hypothesis per Revision)

In `WOT-v002.hpl`, `v019` nailed Closed-Loop MAF (`-0.29% to +2.55%`) and WOT fueling (`10.68–11.03 AFR`), and staying in gear after Pull #2 (`497.27–498.79 s`) prevented a stall. However, all four pulls followed by immediate clutch-in (`Pulls #1, #3, #4, #5`) stalled because the VTA BOV kept `MAFv` at `1.63–3.19 V` on closed throttle (`PW 4.70–10.78 ms`, `AEM 8.50–9.02 AFR`), while **DFCO never engaged** during the `2.25 s` decel (`ECM 44496 = 3.00 s`, `ECM 12156 = 1.00` blocked by fake `1.13` Load) and **`Exhaust Temp Enrich` (`ECM 44546 / 44550`)** triggered post-WOT.

Enabling fast DFCO (`0.25 s` delay, `Load <= 2.00`, `VSS >= 18.00 mph`, `1,800 RPM` entry / `1,500 RPM` exit) and disabling modeled NA `Exhaust Temp Enrich` will cut injector fuel cleanly during post-WOT VTA-BOV vents instead of flooding the engine, then exit DFCO cleanly at `1,500 RPM` well above the `1,050 RPM` idle target.

---

## 2. Exact `v020` Parameter Edits (8 Parameters)

| ECM ID | Parameter Name | VCM Editor Navigator Path | `v019` Value | Set `v020` To |
| :---: | :--- | :--- | :---: | :---: |
| **`44496`** | `DFCO Closed Throttle Delay` | `Engine / Fuel / Cutoff, DFCO / Deceleration Fuel Cutoff` | `3.00` | **`0.25 s`** |
| **`44497`** | `DFCO Closed Throttle Delay Extended` | `Engine / Fuel / Cutoff, DFCO / Deceleration Fuel Cutoff` | `20.00` | **`1.00 s`** |
| **`12156`** | `Maximum Load to Disable DFCO` | `Engine / Fuel / Cutoff, DFCO / Deceleration Fuel Cutoff` | `1.00` | **`2.00`** |
| **`44491`** | `Minimum VSS to Allow DFCO` | `Engine / Fuel / Cutoff, DFCO / Deceleration Fuel Cutoff` | `35.00` | **`18.00 mph`** |
| **`2290`** | `Minimum RPM to Allow DFCO` | `Engine / Fuel / Cutoff, DFCO / Deceleration Fuel Cutoff` | `1,200` | **`1,800 RPM`** |
| **`2291`** | `Maximum RPM to Disable DFCO` | `Engine / Fuel / Cutoff, DFCO / Deceleration Fuel Cutoff` | `1,100` *(from `v010`)* | **`1,500 RPM`** |
| **`44546`** | `Catalyst Temperature Control` | `Engine / Fuel / Temperature Control` | `Enabled` | **`Disabled`** |
| **`44550`** | `Flange Temp Control` | `Engine / Fuel / Temperature Control` | `Enabled` | **`Disabled`** |

---

## 3. Explicitly Untouched Parameters (Verify via Compare)

- **`ECM 12163` (`MAF Airflow vs. Voltage`):** Keep `v019` curve 100% untouched (`±2.55%` CL and `10.68–11.03 AFR` WOT).
- **`ECM 44511` (`Fuel Base vs. RPM vs. TPS`):** Keep `0.76 λ` (`11.13 AFR`) WOT untouched.
- **Spark (`ECM 44583`, `ECM 44605`):** Keep `10.75–11.50°` boost spark ceiling and `v016` `1,000 RPM` decel spark untouched.
- **Other DFCO Thresholds:** Keep `ECM 44492 = 12.00 mph`, `ECM 2251 = 165 °F`, `ECM 44493 = 140.00` (`N/V` max — 2nd gear at `6,500 RPM / 60 mph` is `108 < 140`, and clutch-in `N/V` is lower), and `ECM 44494 / 44495 = 0.75 / 1.00` untouched.
- **ERFS / FRPS / Injectors / EVAP / VCT / Idle / Fans:** Keep `ECM 6950 = 0.484`, `ECM 7596`, `ECM 32060/32062/32064/32052`, `ECM 6960 = 48.00%`, Deka 60 lb injectors, `ECM 45691/45692` (`Disabled`), VCT, idle/dashpot, and cooling fans untouched.

---

## 4. Pre-Flash, Scanner & Safety Protocol

1. **Pre-Flash Compare Check:** Confirm battery `> 12.4 V` and run **`Compare -> Show Differences`** against `v019-wot-maf-trim.hpt` to verify **only** the 8 parameters above changed.
2. **Mandatory Scanner Update:** Add **`Knock Retard`** to VCM Scanner before logging, while keeping `FP Cmd DC (6506)`, `VSS (8000)`, `Air Load (18008)`, `Vbat (2100)`, and `IAT (2127)` at `1.0 s` polling.
3. **Stock 190 LPH Fuel Pump RPM Cap (`<= 5,800–6,000 RPM`):** In `WOT-v002`, `FP Cmd DC` hit `45.0%` at `5,904 RPM` and pegged `47.5–48.0%` at `6,553–6,873 RPM` (`FRPS 31.2–31.6 psi`). Shift at or before **`5,800–6,000 RPM`** (`FP Cmd DC <= 45.0%`, `FRPS >= 33 psi`) until the in-tank fuel pump is upgraded.
4. **BOV Hardware Note:** Fast DFCO is a software mitigation; recirculating the BOV downstream of the draw-through MAF (or converting to blow-through MAF) remains the permanent mechanical fix.

### Validation Test & Pass / Abort Criteria
- Warm drive (`ECT >= 175 °F`): perform 2nd/3rd gear part-throttle and boost pulls to `5,500–5,800 RPM` followed by immediate clutch-in at `45–60 mph`.
- **Pass:** `PW` drops to `0 ms` within `~0.25–0.5 s` of throttle lift, exits DFCO cleanly at `1,500 RPM` above `900 RPM` with `0` stalls, `FP Cmd DC < 45.0%`, `FRPS >= 32 psi`, WOT `AEM 10.6–11.5 AFR`, and `Knock Retard <= 1.0°`.
- **Abort Immediately:** `Knock Retard > 2.0°`, `FP Cmd DC >= 45.0%`, `FRPS < 30 psi`, boost `> 3 psi` with `λ > 0.80` (`AFR > 11.8`), `ECT > 220 °F`, or `RPM < 650`.
