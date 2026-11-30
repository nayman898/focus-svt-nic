# v015 MAF Curve Trim (`ECM 12163`, `0.38–2.60 V`) — Build Sheet

**Status: Ready to build and test (parked warmup → closed-area rolling clutch-in progression).**

Build via **File → Save As** from the exact `v014-evap-purge-disable.hpt` file used for `Drive-log-v004.hpl`. Save as **`v015-maf-trim.hpt`**. Retain `v014-evap-purge-disable.hpt` as rollback.

---

## Why This Single-Table Edit

`Drive-log-v004` proved `v014` eliminated the EVAP lean-flameout bug (`base PW/Load` median `5.39`) and confirmed `AEM` + `O2 B1S1` agree (`14.47–14.57 AFR`), but `ECM 12163` is **`13%–21%` too rich** across `0.80–2.20 V` — pegging `STFT` at `-25%` and flooding both rolling clutch-in dips (`9.48–10.40 AFR`).

`v015` applies a smooth, strictly monotonic **`-6% to -18%` trim** across `0.38–2.60 V` (~85–90% of measured `Drive-log-v004` CL STFT, targeting `-1% to -3%` STFT so nothing goes lean) and tapers cleanly back to **`0.0%` at `2.80–4.80 V`** (**boost cells 100% untouched**).

- **Untouched in `v015`:** All `v014/v013/v012/v011/v010` edits, `2.80–4.80 V` MAF cells, ERFS/FRPS (`ECM 6950 = 0.484`, `ECM 7596`), Deka 60 injectors, VCT, boost spark, and fans.

---

## Exact Edits in VCM Editor (`ECM 12163` Only)

Search **`12163`** (`Engine / Airflow / General / MAF Calibration / MAF Airflow vs. Voltage`), click the **`0.00 V`** white data cell, and paste (`Ctrl + V`) the row matching your Editor's unit label:

### Option A — Editor shows **`lb/h`**

```text
0.00	1.28	1.37	1.55	1.76	1.87	2.02	2.08	2.63	3.13	3.63	5.64	6.66	7.75	9.00	10.77	12.60	14.57	16.74	21.97	28.19	35.43	46.55	61.41	79.50	95.51	113.45	133.43	179.83	337.71
```

### Option B — Editor shows **`lb/min`** (`÷ 60` quirk)

```text
0.0000	0.0213	0.0228	0.0258	0.0293	0.0312	0.0337	0.0347	0.0438	0.0522	0.0605	0.0940	0.1110	0.1292	0.1500	0.1795	0.2100	0.2428	0.2790	0.3662	0.4698	0.5905	0.7758	1.0235	1.3250	1.5918	1.8908	2.2238	2.9972	5.6285
```

### Full 30-Point Reference (`v014` → `v015`)

| Voltage (`V`) | `v014` (`lb/h`) | **`v015` (`lb/h`)** | Change | **`v015` (`lb/min` UI)** |
| :---: | :---: | :---: | :---: | :---: |
| `0.00` | `0.00` | **`0.00`** | `+0.0%` | **`0.0000`** |
| `0.38` | `1.36` | **`1.28`** | `-5.9%` | **`0.0213`** |
| `0.40` | `1.46` | **`1.37`** | `-6.2%` | **`0.0228`** |
| `0.44` | `1.68` | **`1.55`** | `-7.7%` | **`0.0258`** |
| `0.48` | `1.92` | **`1.76`** | `-8.3%` | **`0.0293`** |
| `0.50` | `2.05` | **`1.87`** | `-8.8%` | **`0.0312`** |
| `0.53` | `2.25` | **`2.02`** | `-10.2%` | **`0.0337`** |
| `0.54` | `2.32` | **`2.08`** | `-10.3%` | **`0.0347`** |
| `0.60` | `2.99` | **`2.63`** | `-12.0%` | **`0.0438`** |
| `0.65` | `3.56` | **`3.13`** | `-12.1%` | **`0.0522`** |
| `0.70` | `4.13` | **`3.63`** | `-12.1%` | **`0.0605`** |
| `0.90` | `6.44` | **`5.64`** | `-12.4%` | **`0.0940`** |
| `1.00` | `7.61` | **`6.66`** | `-12.5%` | **`0.1110`** |
| `1.10` | `8.86` | **`7.75`** | `-12.5%` | **`0.1292`** |
| `1.20` | `10.46` | **`9.00`** | `-14.0%` | **`0.1500`** |
| `1.30` | `12.60` | **`10.77`** | `-14.5%` | **`0.1795`** |
| `1.40` | `15.00` | **`12.60`** | `-16.0%` | **`0.2100`** |
| `1.50` | `17.66` | **`14.57`** | `-17.5%` | **`0.2428`** |
| `1.60` | `20.41` | **`16.74`** | `-18.0%` | **`0.2790`** |
| `1.80` | `26.79` | **`21.97`** | `-18.0%` | **`0.3662`** |
| `2.00` | `34.17` | **`28.19`** | `-17.5%` | **`0.4698`** |
| `2.20` | `42.95` | **`35.43`** | `-17.5%` | **`0.5905`** |
| `2.40` | `52.90` | **`46.55`** | `-12.0%` | **`0.7758`** |
| `2.60` | `65.33` | **`61.41`** | `-6.0%` | **`1.0235`** |
| `2.80–4.80` | `79.50–337.71` | **`79.50–337.71`** | `+0.0%` | **`1.3250–5.6285`** |

---

## Verification & Staged Test (`Drive-log-v005.hpl`)

1. Save, reopen `v015-maf-trim.hpt`, and run a **whole-file Compare** against `v014-evap-purge-disable.hpt` to confirm **ONLY `ECM 12163` (`0.38–2.60 V`)** changed. Owner flashes with battery **above `12.4 V`**. [Repository rules](../AGENTS.md)
2. **Staged test:** Parked warm idle + rev catches → closed-area `15–30 mph` rolling clutch-in stops. Confirm `STFT` stays within **`±5%`** across `0.8–2.2 V`, no `9–10 AFR` rich flooding, and clean catches `>= 800 RPM`. Abort on stall, `RPM < 650`, `FP Cmd DC >= 45.0%`, `FRPS < 30 psi`, or `ECT > 220 °F`.

[Drive-log-v004 review](../docs/2026-11-29-drive-v004-review.md) | [v014 build sheet](v014-evap-purge-disable-README.md)
