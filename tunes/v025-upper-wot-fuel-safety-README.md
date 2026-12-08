# `v025` — Upper WOT Fuel Safety Enrich

- **Base / Rollback File:** `v024-preboost-spark.hpt`
- **Target File Name:** `v025-upper-wot-fuel-safety.hpt`
- **Based On:** [`docs/2026-12-07-wot-v008-review.md`](../docs/2026-12-07-wot-v008-review.md) (`logs/WOT-v008.hpl`)

## 1. Exact Calibration Change (`ECM 12163`, `3.80 V` & `4.80 V` Only)

- **Navigator Path:** `Engine / Airflow / General / MAF Calibration / MAF Airflow vs. Voltage` (`ECM 12163`)
- **Leave `0.00–3.40 V` 100% untouched.**
- **Changes:**
  - `3.80 V`: `152.50` -> **`158.60 lb/h`** (`+4.0%`; `2.6433 lb/min`)
  - `4.80 V`: `292.00` -> **`306.60 lb/h`** (`+5.0%`; `5.1100 lb/min`)

**Full 30-Point Copy-Paste Row (`lb/h`):**
```text
0.00	1.28	1.37	1.55	1.76	1.87	2.02	2.08	2.63	3.13	3.63	5.64	6.66	7.95	9.75	11.60	13.35	15.10	16.74	21.97	28.19	35.43	44.22	54.65	71.55	84.50	98.50	115.40	158.60	306.60
```

**Full 30-Point Copy-Paste Row (`lb/min`):**
```text
0.0000	0.0213	0.0228	0.0258	0.0293	0.0312	0.0337	0.0347	0.0438	0.0522	0.0605	0.0940	0.1110	0.1325	0.1625	0.1933	0.2225	0.2517	0.2790	0.3662	0.4698	0.5905	0.7370	0.9108	1.1925	1.4083	1.6417	1.9233	2.6433	5.1100
```

**Leave 100% Untouched:** `v024` pre-boost spark (`ECM 44583`), `ECM 50` B1S2/P0420 DTCs, `ECM 44511`, `v022` DFCO, `ECM 44554 = Disabled`, and ERFS.

## 2. Edit 2 — Off-Boost VCT Optimization (`ECM 44412`)

- **Navigator Path:** `Engine / Airflow / Variable Camshaft / Configuration / VCT Angle vs. RPM vs. Load` (`ECM 44412`)
- **Grid Size / Units:** `9 Load Rows (0.10–1.00) × 11 RPM Columns (1,000–7,200)` — `deg` (negative = intake cam advance)
- **Why:** Reduces light-cruise internal EGR (`Load 0.10–0.30`), strengthens pre-boost torque & spool (`Load 0.40–0.80`, `2,000–3,500 RPM`, plus `-10°` at `4,500 RPM` on `Load 0.50–0.70` only), and keeps `Load >= 0.80` at `4,500–7,200 RPM` and `Load 1.00` locked at `0.00°` to prevent boost reversion.

**Copy-Paste (`9 × 11` Body Only — click `Row 0.10 / Col 1,000` and paste):**
```text
0.00	-5.00	-10.00	-12.00	-8.00	0.00	0.00	0.00	0.00	0.00	0.00
0.00	-8.00	-12.00	-15.00	-10.00	0.00	0.00	0.00	0.00	0.00	0.00
0.00	-10.00	-15.00	-15.00	-12.00	0.00	0.00	0.00	0.00	0.00	0.00
-10.00	-20.00	-30.00	-38.00	-32.00	0.00	0.00	0.00	0.00	0.00	0.00
-10.00	-20.00	-30.00	-38.00	-32.00	-10.00	0.00	0.00	0.00	0.00	0.00
-10.00	-20.00	-30.00	-38.00	-32.00	-10.00	0.00	0.00	0.00	0.00	0.00
-10.00	-20.00	-30.00	-38.00	-32.00	-10.00	0.00	0.00	0.00	0.00	0.00
-10.00	-18.00	-28.00	-35.00	-26.00	0.00	0.00	0.00	0.00	0.00	0.00
-10.00	-15.00	-20.00	-25.00	-15.00	0.00	0.00	0.00	0.00	0.00	0.00
```

## 3. Pre-Flash, Hardware Warning & Test Protocol
- Run **Compare** against `v024-preboost-spark.hpt`: confirm **ONLY** `ECM 12163` (`3.80 V` & `4.80 V`) and `ECM 44412` differ (and verify `ECM 44401 = Enabled`).
- Owner performs ECU flash with battery **`> 12.4 V`**.
- **Re-enable `Fuel Pump Commanded DC` (`6506`)** in VCM Scanner alongside `RPM`, `FRPS`, `AEM`, `Timing Advance`, and `Borderline Knock`.
- **Test:** 1 short 3rd-gear pull to **`5,400–5,500 RPM`** (stay in gear `2–3 s` on lift) to confirm `AFR <= 11.5`, `FRPS >= 33 psi`, and `FP Cmd DC < 45.0%`.
- **Hardware Warning:** Enforce **`<= 5,200–5,500 RPM` shift cap** (and check fuel filter / tank level) until the stock 190 LPH fuel pump is upgraded.
- **Hard Abort Limits:** `FP Cmd DC >= 45.0%`, `FRPS < 30 psi`, `AFR > 11.8` (`λ > 0.80`) above `3 psi` boost, `KR > 2.0°`, `ECT > 220 °F`, `RPM < 650`.
