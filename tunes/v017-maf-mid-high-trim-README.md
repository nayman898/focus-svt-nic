# v017 MAF Mid/High Trim (`ECM 12163`, 9 Cells) — Build Sheet

**Status: Ready to build and test (steady `30–45 mph` cruise → gentle `3–5 psi` boost roll-on).**

Build via **File → Save As** from the exact `v016-decel-anti-flood-spark.hpt` file used for `Drive-log-v006.hpl`. Save as **`v017-maf-mid-high-trim.hpt`**. Retain `v016-decel-anti-flood-spark.hpt` as rollback.

---

## Why This 9-Cell Refinement

`Drive-log-v006` (`0–42.1 mph`, max `2.622 V`) confirmed `0.8–1.1 V` (`+1.6% to +2.8%`) and `1.6–2.2 V` (`-2.1% to +2.6%`) are dialed in, but exposed:
1. A **`+11% to +17%` steady light-cruise lean pocket** at `1.20–1.40 V` (`Load 0.17–0.19`, `2,400–3,050 RPM`).
2. A **`-3.8% to -10.6%` rich taper** at `2.40–2.60 V` where `v015` tapered back to `0%`.
3. **Cold-start cranking stumble + 3,180 RPM surge (`Datalog-v026`, `68 °F`):** The engine cranked/stumbled `4.4 s` (`t = 13.6–18.0 s`) while `ECM 32742` jumped `6.7×` (`0.030 → 0.200`), dragging `CmdLam` down to **`0.567` (`8.3 AFR`)** flooding; then `ECM 44243` (`2.50× / 2.30×` at `50–75 °F`) slammed `IAC` to **`100.0%`** with `25–27°` spark, flaring RPM to **`3,180 RPM`** for 3 seconds.

`v017` adjusts **`9` cells in `ECM 12163`**, **`6` cells in `ECM 44243`**, and **`8` cells in `ECM 32742`** while keeping `0.00–1.00 V`, `1.60–2.20 V`, **`3.20–4.80 V` (boost)**, and all `v016/v015/v014/v013/v012/v011/v010` edits untouched.

---

## Exact Edits in VCM Editor (`3` Tables)

### Table 1 — `ECM 12163`: `MAF Airflow vs. Voltage` (`9` Cells)

Search **`12163`** (`Engine / Airflow / General / MAF Calibration / MAF Airflow vs. Voltage`), click the **`0.00 V`** white data cell, and paste (`Ctrl + V`) the row matching your Editor's unit label:

### Option A — Editor shows **`lb/h`**

```text
0.00	1.28	1.37	1.55	1.76	1.87	2.02	2.08	2.63	3.13	3.63	5.64	6.66	7.95	9.75	11.60	13.35	15.10	16.74	21.97	28.19	35.43	44.22	54.65	71.55	90.73	113.45	133.43	179.83	337.71
```

### Option B — Editor shows **`lb/min`** (`÷ 60` quirk)

```text
0.0000	0.0213	0.0228	0.0258	0.0293	0.0312	0.0337	0.0347	0.0438	0.0522	0.0605	0.0940	0.1110	0.1325	0.1625	0.1933	0.2225	0.2517	0.2790	0.3662	0.4698	0.5905	0.7370	0.9108	1.1925	1.5122	1.8908	2.2238	2.9972	5.6285
```

### Changed Cells (`9` of `30` — all others identical to `v016`)

| Voltage (`V`) | `v016` (`lb/h`) | **`v017` (`lb/h`)** | Change | **`v017` (`lb/min` UI)** |
| :---: | :---: | :---: | :---: | :---: |
| `1.10` | `7.75` | **`7.95`** | `+2.6%` | **`0.1325`** |
| `1.20` | `9.00` | **`9.75`** | `+8.3%` | **`0.1625`** |
| `1.30` | `10.77` | **`11.60`** | `+7.7%` | **`0.1933`** |
| `1.40` | `12.60` | **`13.35`** | `+6.0%` | **`0.2225`** |
| `1.50` | `14.57` | **`15.10`** | `+3.6%` | **`0.2517`** |
| `2.40` | `46.55` | **`44.22`** | `-5.0%` | **`0.7370`** |
| `2.60` | `61.41` | **`54.65`** | `-11.0%` | **`0.9108`** |
| `2.80` | `79.50` | **`71.55`** | `-10.0%` | **`1.1925`** |
| `3.00` | `95.51` | **`90.73`** | `-5.0%` | **`1.5122`** |

### Table 2 — `ECM 44243`: `Idle Airflow Mult (P/N) vs. ECT vs. ERT` (`6` Cells)
- **Path:** `Engine / Idle / Airflow / Idle Airflow / Idle Airflow Mult (P/N) vs. ECT vs. ERT`

| ERT (`s`) | `50 °F` (`v016 → v017`) | `75 °F` (`v016 → v017`) | All Other Columns |
| :---: | :---: | :---: | :--- |
| **`2`** | `2.50` → **`1.55`** | `2.30` → **`1.50`** | Keep untouched |
| **`30`** | `2.30` → **`1.45`** | `2.10` → **`1.40`** | Keep untouched |
| **`72`** | `1.60` → **`1.45`** | `1.90` → **`1.45`** | Keep untouched |

### Table 3 — `ECM 32742`: `Fuel Base Startup Open Loop Lost Fuel vs. ECT vs. ERT` (`8` Cells)
- **Path:** `Engine / Fuel / Open Loop / Base / Lost Fuel / Fuel Base Startup Open Loop Lost Fuel vs. ECT vs. ERT`

| ERT (`s`) | `60 °F` (`v016 → v017`) | `90 °F` (`v016 → v017`) | All Other Columns |
| :---: | :---: | :---: | :--- |
| **`0.0`** | `0.030` → **`0.120`** | `0.030` → **`0.090`** | Keep untouched |
| **`1.0`** | `0.200` → **`0.120`** | `0.150` → **`0.090`** | Keep untouched |
| **`1.5`** | `0.200` → **`0.110`** | `0.180` → **`0.085`** | Keep untouched |
| **`2.0`** | `0.190` → **`0.100`** | `0.140` → **`0.075`** | Keep untouched |

---

## Verification & Staged Test (`Drive-log-v007.hpl`)

1. Save, reopen `v017-maf-mid-high-trim.hpt`, and run a **whole-file Compare** against `v016-decel-anti-flood-spark.hpt` to confirm **ONLY** `ECM 12163` (`9` cells), `ECM 44243` (`6` cells), and `ECM 32742` (`8` cells) changed. Owner flashes with battery **above `12.4 V`**. [Repository rules](../AGENTS.md)
2. **Staged test:**
   - **Stage 1:** Steady `30–45 mph` cruise (`1.2–2.6 V` STFT within `±5%`).
   - **Stage 2 (if Stage 1 is clean):** Gentle `3–5 psi` boost roll-on (`2.6–3.4 V`). **Abort immediately** if `AFR > 11.8` (`λ > 0.80`) above `3 psi` boost, `FP Cmd DC >= 45.0%`, `FRPS < 30 psi`, `KR > 2.0°`, or `ECT > 220 °F`.

[Drive-log-v006 review](../docs/2026-12-02-drive-v006-review.md) | [v016 build sheet](v016-decel-anti-flood-spark-README.md)
