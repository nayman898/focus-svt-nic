# `v029` — Mid-Cruise MAF Polish + DFCO Gate Audit

- **Base / Rollback File:** `v028-spool-fuel-vct.hpt` (used for `logs/WOT-v012.hpl`)
- **Target File Name:** `v029-mid-maf-dfco-audit.hpt` (**`File -> Save As...`** before editing)
- **Based On:** [`docs/2026-12-27-wot-v012-review.md`](../docs/2026-12-27-wot-v012-review.md) (`logs/WOT-v012.hpl`)

## 1. Exact Calibration Changes

### Edit 1 — `ECM 12163` (`MAF Airflow vs. Voltage`, `1.60–2.40 V` Only — 5 Cells)
- **Navigator Path:** `Engine / Airflow / General / MAF Calibration / MAF Airflow vs. Voltage`
- **Leave `0.00–1.50 V` and `2.60–4.80 V` 100% untouched** (do not touch WOT fuel until `AEM` wideband is reconnected).
- **Changes:**
  - `1.60 V`: `16.74` -> **`17.50 lb/h`** (`+4.5%`; `0.2917 lb/min`)
  - `1.80 V`: `21.97` -> **`23.02 lb/h`** (`+4.8%`; `0.3837 lb/min`)
  - `2.00 V`: `28.19` -> **`29.25 lb/h`** (`+3.8%`; `0.4875 lb/min`)
  - `2.20 V`: `35.43` -> **`36.95 lb/h`** (`+4.3%`; `0.6158 lb/min`)
  - `2.40 V`: `44.22` -> **`45.65 lb/h`** (`+3.2%`; `0.7608 lb/min`)

**Full 30-Point Copy-Paste Row (`lb/h`):**
```text
0.00	1.28	1.37	1.55	1.76	1.87	2.02	2.08	2.63	3.13	3.63	5.64	6.66	7.95	9.75	11.60	13.35	15.10	17.50	23.02	29.25	36.95	45.65	54.65	71.55	84.50	98.50	115.40	158.60	306.60
```

**Full 30-Point Copy-Paste Row (`lb/min`):**
```text
0.0000	0.0213	0.0228	0.0258	0.0293	0.0312	0.0337	0.0347	0.0438	0.0522	0.0605	0.0940	0.1110	0.1325	0.1625	0.1933	0.2225	0.2517	0.2917	0.3837	0.4875	0.6158	0.7608	0.9108	1.1925	1.4083	1.6417	1.9233	2.6433	5.1100
```

### Edit 2 — Audit & Restore DFCO Gates
- **Navigator Path:** `Engine / Fuel / Cutoff, DFCO / Deceleration Fuel Cutoff`
- Verify and restore if drifted (`WOT-v012` `DFCO 1` engaged at `2,240 RPM / 20.7 mph` and missed Pull 2 lift):
  - **`ECM 2290`** (`Minimum RPM to Allow DFCO`): **`3,000 RPM`**
  - **`ECM 2291`** (`Maximum RPM to Disable DFCO`): **`2,600 RPM`**
  - **`ECM 44491`** (`Minimum VSS to Allow DFCO`): **`25.00 mph`**
  - **`ECM 44496`** (`DFCO Closed Throttle Delay`): **`0.25 s`**
  - **`ECM 44497`** (`DFCO Closed Throttle Delay Extended`): **`0.25 s`**

**Leave 100% Untouched:** `2.60–4.80 V` WOT MAF, `v028` `ECM 44511` spool fueling & `ECM 44412` VCT, `v027` `ECM 44605` decel spark, `v026` `ECM 44504 = 0.60` & anti-shuffle, `v024` `ECM 44583` spark & `ECM 50` DTCs, `ECM 44554 = Disabled`, and ERFS/FRPS.

## 2. Pre-Flash, Mandatory Wideband Check & Test Protocol
- Run **Compare** against `v028-spool-fuel-vct.hpt`: confirm **ONLY** `ECM 12163` (`1.60–2.40 V`) and any drifted DFCO scalars (`2290/2291/44491/44496/44497`) differ.
- Owner performs ECU flash with battery **`> 12.4 V`**.
- **MANDATORY before WOT:** Reconnect/verify **`AEM Wideband (40001)`** is updating live in VCM Scanner (`0` samples in `WOT-v012.hpl`). Keep `STFT`, `FP Cmd DC`, `FRPS`, `RPM`, `Timing Advance`, and `Borderline Knock` active.
- **Test:** Steady cruise across `1.6–2.4 V` (confirm `STFT` within `±2%`), plus one 3rd-gear roll-in `2,500 -> 5,500 RPM` (in-gear lift `2–3 s`) with live AEM wideband (`12.0–12.5 AFR` off-boost -> `<= 11.5 AFR` by `3,500–3,700 RPM`, `FPDC < 45%`, `FRPS >= 33 psi`, `Blk - Spk <= 1.5°`).
- **Hard Abort Limits:** `FP Cmd DC >= 45.0%`, `FRPS < 30 psi`, `AFR > 11.8` (`λ > 0.80`) above `3 psi` boost, `Blk - Spk > 2.0°`, `ECT > 220 °F`, `RPM < 650`. Keep **`<= 5,500–5,600 RPM` shift cap** until fuel pump upgrade.
