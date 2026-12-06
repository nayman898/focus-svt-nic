# `v021` — O2 Temp Control Disable + Upper WOT MAF Trim

- **Base / Rollback File:** `v020-fast-dfco-anti-stall.hpt`
- **Target File Name:** `v021-o2-temp-dfco-wot-maf.hpt`
- **Based On:** [`docs/2026-12-05-wot-v003-review.md`](../docs/2026-12-05-wot-v003-review.md) (`logs/WOT-v003.hpl`)

## 1. Exact Calibration Changes (2 Edits Only)

### Edit 1 — Disable `O2 Temp Control` (`ECM 44554`)
- **Navigator Path:** `Engine / Fuel / Temperature Control / Component Protection / O2 Temp Control`
- **Change:** `Enabled` -> `Disabled`
- **Why:** `WOT-v003` showed `Exhaust Temp Enrich` (`439` samples) staying active on post-WOT lift (`t = 364.2–369.8 s`), which blocked `v020`'s fast DFCO and caused a rolling stall at `368.4 s` (`58–59 mph`, `8.50 AFR`). `v020` disabled `ECM 44546` and `ECM 44550`; `ECM 44554` is the third and final component-protection switch.

### Edit 2 — Trim Upper WOT MAF (`ECM 12163`, `3.80 V` and `4.80 V` Only)
- **Navigator Path:** `Engine / Airflow / General / MAF Calibration / MAF Airflow vs. Voltage`
- **Leave `0.00–3.40 V` 100% untouched.**
- **Changes:**
  - `3.80 V`: `160.55` -> **`152.50 lb/h`** (`-5.0%`; `2.5417 lb/min`)
  - `4.80 V`: `314.05` -> **`292.00 lb/h`** (`-7.0%`; `4.8667 lb/min`)

**Full 30-Point Copy-Paste Row (`lb/h`):**
```text
0.00	1.28	1.37	1.55	1.76	1.87	2.02	2.08	2.63	3.13	3.63	5.64	6.66	7.95	9.75	11.60	13.35	15.10	16.74	21.97	28.19	35.43	44.22	54.65	71.55	84.50	98.50	115.40	152.50	292.00
```

**Full 30-Point Copy-Paste Row (`lb/min`):**
```text
0.0000	0.0213	0.0228	0.0258	0.0293	0.0312	0.0337	0.0347	0.0438	0.0522	0.0605	0.0940	0.1110	0.1325	0.1625	0.1933	0.2225	0.2517	0.2790	0.3662	0.4698	0.5905	0.7370	0.9108	1.1925	1.4083	1.6417	1.9233	2.5417	4.8667
```

## 2. Pre-Flash Verification Checklist
- Run **Compare** against `v020-fast-dfco-anti-stall.hpt`: confirm **ONLY** `ECM 44554` and `ECM 12163` (`3.80 V`, `4.80 V`) differ.
- Confirm ERFS (`ECM 6950 = 0.484`, `ECM 7596` linear) and `v020` fast DFCO settings are intact.
- Owner performs ECU flash with battery **`> 12.4 V`** (charger recommended).
- Confirm **`Knock Retard`** is active in VCM Scanner.

## 3. Test Protocol & Hard Abort Limits
- **Test:** 1 quick 3rd-gear WOT pull to **`5,800 RPM`** followed by a clean throttle lift in gear (coast `3–5 s`) to verify `Fuel Source = DFCO`, `IPW = 0 ms`, zero `Exhaust Temp Enrich`, and zero stall.
- **Shift Cap:** Enforce **`<= 5,800–6,000 RPM`** until the in-tank fuel pump is upgraded.
- **Hard Abort Limits:**
  - `FP Cmd DC >= 45.0%`
  - `FRPS < 30 psi`
  - `AFR > 11.8` (`λ > 0.80`) above `3 psi` boost
  - `KR > 2.0°`
  - `ECT > 220 °F`
  - `RPM < 650`
