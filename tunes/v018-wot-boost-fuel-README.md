# v018 WOT / Boost Fueling (`ECM 12163` `3.00–4.80 V` & `ECM 44511`) — Build Sheet

**Status: Ready to build and test (2nd/3rd-gear WOT boost roll-on).**

Build via **File → Save As** from the exact `v017-maf-mid-high-trim.hpt` file used for `Drive-log-v008.hpl`. Save as **`v018-wot-boost-fuel.hpt`**. Retain `v017-maf-mid-high-trim.hpt` as rollback.

---

## Why These 2 Edits

`Drive-log-v008` verified `v017` nailed cold start (`82 °F`: `1,440 → 1,680 RPM`) and Closed-Loop MAF (`0.8–2.7 V` within `-3.7% to +4.9%`). On the first real WOT boost pull (`t = 605–608.2 s`, `3,942–5,732 RPM`, `MAFv 3.04–3.75 V`, `Load 1.06–1.44`), `AEM` ran overly rich at **`9.28–10.49 AFR`** and pushed `FP Cmd DC` to **`42.6%`**.

`v018` trims `ECM 12163` (`3.00–4.80 V`) by `-3.6% to -7.0%` and raises `ECM 44511` (`39.1%–68.4%` TPS at `>= 2,500 RPM`) to **`0.76 λ` (`11.13 AFR`)**, targeting **`11.0–11.4 AFR`** under boost and freeing up FPDM headroom.

- **Untouched in `v018`:** `0.00–2.80 V` MAF cells, all `v017/v016/v014` cold-start/spark/EVAP edits, `ECM 44583` (`10.75–11.50°` boost spark ceiling), ERFS/FRPS (`ECM 6950 = 0.484`, `ECM 7596`), Deka 60 injectors, VCT, and fans.

---

## Exact Edits in VCM Editor (`2` Tables)

### Table 1 — `ECM 12163`: `MAF Airflow vs. Voltage` (`3.00–4.80 V` Only)
Search **`12163`** (`Engine / Airflow / General / MAF Calibration / MAF Airflow vs. Voltage`), click **`0.00 V`**, and paste (`Ctrl + V`) the row matching your Editor's units (`0.00–2.80 V` stay 100% identical to `v017`):

**Option A — `lb/h`:**
```text
0.00	1.28	1.37	1.55	1.76	1.87	2.02	2.08	2.63	3.13	3.63	5.64	6.66	7.95	9.75	11.60	13.35	15.10	16.74	21.97	28.19	35.43	44.22	54.65	71.55	87.50	105.50	124.10	167.25	314.05
```

**Option B — `lb/min` (`÷ 60` quirk):**
```text
0.0000	0.0213	0.0228	0.0258	0.0293	0.0312	0.0337	0.0347	0.0438	0.0522	0.0605	0.0940	0.1110	0.1325	0.1625	0.1933	0.2225	0.2517	0.2790	0.3662	0.4698	0.5905	0.7370	0.9108	1.1925	1.4583	1.7583	2.0683	2.7875	5.2342
```

| Voltage (`V`) | `v017` (`lb/h`) | **`v018` (`lb/h`)** | Change | **`v018` (`lb/min` UI)** |
| :---: | :---: | :---: | :---: | :---: |
| `3.00` | `90.73` | **`87.50`** | `-3.6%` | **`1.4583`** |
| `3.20` | `113.45` | **`105.50`** | `-7.0%` | **`1.7583`** |
| `3.40` | `133.43` | **`124.10`** | `-7.0%` | **`2.0683`** |
| `3.80` | `179.83` | **`167.25`** | `-7.0%` | **`2.7875`** |
| `4.80` | `337.71` | **`314.05`** | `-7.0%` | **`5.2342`** |

### Table 2 — `ECM 44511`: `Fuel Base vs. RPM vs. TPS` (`39.1%–68.4%` Rows)
- **Path:** `Engine / Fuel / Open Loop / Base / Base Fuel / Fuel Base vs. RPM vs. TPS`
- Keep `1,000 RPM` column (`0.80`) and all `15.6%–35.2%` rows untouched.

| TPS Row | `1,000 RPM` | **`2,500–7,400 RPM` (`v017 → v018`)** |
| :---: | :---: | :--- |
| **`39.1%`** | `0.80` (Keep) | `0.73–0.74` → **`0.76`** (`11.13 AFR`) |
| **`53.7%`** | `0.80` (Keep) | `0.73–0.75` → **`0.76`** (`11.13 AFR`) |
| **`68.4%`** | `0.80` (Keep) | `0.74–0.75` → **`0.76`** (`11.13 AFR`) |

---

## Verification & Boost Validation (`Drive-log-v009.hpl`)

1. Save, reopen `v018-wot-boost-fuel.hpt`, and run a **whole-file Compare** against `v017-maf-mid-high-trim.hpt` to confirm **ONLY** `ECM 12163` (`3.00–4.80 V`) and `ECM 44511` (`39.1%–68.4%` at `>= 2,500 RPM`) changed. Owner flashes with battery **above `12.4 V`**. [Repository rules](../AGENTS.md)
2. **Boost check:** Do one clean 2nd/3rd-gear WOT pull (`3,500 → 6,300 RPM`), confirming `AEM` holds **`11.0–11.5 AFR`**, `FP Cmd DC < 42%`, `FRPS >= 35 psi`, and zero knock. **Abort immediately** if `AFR > 11.8` (`λ > 0.80`) above `3 psi` boost, `FP Cmd DC >= 45.0%`, `FRPS < 30 psi`, `KR > 2.0°`, or `ECT > 220 °F`.

[Drive-log-v008 review](../docs/2026-12-04-drive-v008-review.md) | [v017 build sheet](v017-maf-mid-high-trim-README.md)
