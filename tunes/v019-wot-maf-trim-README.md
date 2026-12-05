# v019 WOT MAF Trim (`ECM 12163`, `3.00–3.80 V` Only) — Build Sheet

**Status: Ready to build and test (staged 3rd-gear WOT roll-on with mandatory `FP Cmd DC` & `Knock Retard` logging).**

Build via **File -> Save As** from the exact `v018-wot-boost-fuel.hpt` file used for `WOT-V001.hpl`. Save as **`v019-wot-maf-trim.hpt`**. Retain `v018-wot-boost-fuel.hpt` as immediate rollback and record both filenames, byte counts, and SHA-256 hashes in [`revisions.json`](revisions.json).

---

## Why This Single-Table 4-Cell Edit (and What Stays Untouched)

`WOT-V001` verified `v018` nailed Closed-Loop `0.8–2.6 V` within **`±1.76%`** and hit `11.20 AFR` at `2.90 V`, but WOT (`Power Demand Enrich`, `0.76 λ = 11.13 AFR` target) still ran **`10.14–10.40 AFR`** (`-6.5% to -8.9%` rich) across `3.0–3.8 V`, while `FRPS` sagged to `31.8–33.2 psi` at `5,400–5,600 RPM`.

`v019` trims **only 4 cells (`3.00–3.80 V`)** by `-3.4% to -7.0%`, targeting **`10.75–11.49 AFR`** across `2.90–4.00 V` while freeing ~6–7% fuel pump flow. `4.80 V` (`314.05`) stays untouched as a high-RPM safety taper until `FP Cmd DC` and `FRPS` are verified past `5,600 RPM`.

- **Untouched in `v019`:** `0.00–2.80 V` and `4.80 V` MAF cells, `ECM 44511` (`0.76 λ`), `ECM 44583` (`10.75–11.50°` boost spark ceiling), all `v017/v016/v014` cold-start/spark/EVAP edits, ERFS/FRPS (`ECM 6950 = 0.484`, `ECM 7596`), Deka 60 injectors, VCT, and fans.

---

## Exact Edits in VCM Editor (`ECM 12163` ONLY — `4` Cells)

Search **`12163`** (`Engine / Airflow / General / MAF Calibration / MAF Airflow vs. Voltage`), click **`0.00 V`**, and paste (`Ctrl + V`) the row matching your Editor's units:

### Option A — `lb/h`
```text
0.00	1.28	1.37	1.55	1.76	1.87	2.02	2.08	2.63	3.13	3.63	5.64	6.66	7.95	9.75	11.60	13.35	15.10	16.74	21.97	28.19	35.43	44.22	54.65	71.55	84.50	98.50	115.40	160.55	314.05
```

### Option B — `lb/min` (`÷ 60` quirk)
```text
0.0000	0.0213	0.0228	0.0258	0.0293	0.0312	0.0337	0.0347	0.0438	0.0522	0.0605	0.0940	0.1110	0.1325	0.1625	0.1933	0.2225	0.2517	0.2790	0.3662	0.4698	0.5905	0.7370	0.9108	1.1925	1.4083	1.6417	1.9233	2.6758	5.2342
```

| Voltage (`V`) | `v018` (`lb/h`) | **`v019` (`lb/h`)** | Change | **`v019` (`lb/min` UI)** | Predicted WOT AFR |
| :---: | :---: | :---: | :---: | :---: | :---: |
| `0.00–2.80` | `0.00–71.55` | **`0.00–71.55`** | `+0.0%` | `0.0000–1.1925` | `11.42` @ `2.90 V` |
| **`3.00`** | `87.50` | **`84.50`** | `-3.4%` | **`1.4083`** | `10.99` @ `3.11 V` |
| **`3.20`** | `105.50` | **`98.50`** | `-6.6%` | **`1.6417`** | `10.88` @ `3.29 V` |
| **`3.40`** | `124.10` | **`115.40`** | `-7.0%` | **`1.9233`** | `10.86` @ `3.50 V` |
| **`3.80`** | `167.25` | **`160.55`** | `-4.0%` | **`2.6758`** | `10.75–11.49` (`3.68–3.99 V`) |
| `4.80` | `314.05` | **`314.05`** | `+0.0%` | `5.2342` | Safety taper |

---

## Pre-Flash Verification, Mandatory Scanner Fixes & Boost Validation (`WOT-V002.hpl`)

1. **Whole-File Compare:** Save, reopen `v019-wot-maf-trim.hpt`, and run **Compare -> Open Compare File... -> `v018-wot-boost-fuel.hpt`** to confirm **ONLY** `3.00 / 3.20 / 3.40 / 3.80 V` in `ECM 12163` changed. Owner flashes with battery **above `12.4 V`**. [Repository rules](../AGENTS.md)
2. **MANDATORY Scanner Fixes Before Next Pull:**
   - Restore **`Fuel Pump Commanded DC (6506)`** (was blank in `WOT-V001.hpl` — required for the `>= 45.0%` stop rule, especially with `FRPS` sagging to `31.8–33.2 psi`).
   - Add **`Knock Retard`** (required before extending RPM past `5,700` or adding spark).
   - Restore **`Vehicle Speed (8000)`**, verify `Air Load (18008)` stays live, and keep `IAT (2127)` at `1.0 s`.
3. **Post-WOT Driving Note:** Stay in gear `2–3 s` after lifting off WOT (do not clutch-in immediately) until the VTA BOV is recirculated behind the MAF.
4. **Staged Pull & Hard Abort Rules:**
   - Execute one clean 3rd-gear WOT pull (`3,000 -> 5,800 RPM` first; only extend toward `6,500 RPM` if `FRPS >= 35 psi` and `FP Cmd DC < 44%`).
   - **Target:** `AEM 10.8–11.5 AFR`, `FRPS >= 35 psi`, `FP Cmd DC < 45.0%`, `0°` knock.
   - **Immediate Abort:** `FP Cmd DC >= 45.0%`, `FRPS < 30 psi`, `AFR > 11.8` (`λ > 0.80`) above `3 psi` boost, `Knock Retard > 2.0°`, or `ECT > 220 °F`.

[Full `WOT-V001` review](../docs/2026-12-05-wot-v001-review.md) | [Prior `v018` build sheet](v018-wot-boost-fuel-README.md)
