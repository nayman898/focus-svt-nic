# Drive-log-v006 Review — `v016` Verification & `v017` MAF Mid/High Trim (`2026-12-02`)

**Executive Summary:** `v016` (`ECM 44583` + `ECM 44605`) is **verified active**: `Closed Thr. Decel` spark held **`12.0–15.0°`**, and across `791.58 s` (`0–42.1 mph`, max `4,585 RPM`, max `2.622 V` / `60.55 g/s` MAF) there was **only one** rolling VTA-BOV rich-flood stall (`t = 489.1–491.7 s`, `19.5 mph`, `9.96 AFR`, `IPW 5.90 ms`, `Load 0.99`, restarted at `492.7 s`). Steady-state Closed-Loop fueling is within **`±3%`** across `0.8–1.1 V` and `1.5–2.2 V`, leaving two clear `ECM 12163` refinements for **`v017`**: a **`+11% to +17%`** steady light-cruise lean pocket at `1.2–1.4 V` (`Load 0.17–0.19`) and a **`-3.8% to -10.6%`** rich taper at `2.4–2.6 V` where `v015` returned to `0%`.

---

## 1. Log Provenance & Safety Health

| Field | Value |
| :--- | :--- |
| **Log file** | `logs/Drive-log-v006.hpl` (`791.58 s`, `0–42.1 mph`, max `4,585 RPM`) |
| **ECT / IAT / Vbat** | `ECT 144–182 °F`, `IAT 72–112 °F`, `Vbat 9.50–13.38 V` |
| **Fuel Delivery** | `FRPS >= 30 psi` (`2.55–3.55 V`), `FP Cmd DC < 45%` running (`20.2–34%` driving; `75%` crank/stall only) |
| **Open Loop FMEM** | `0` samples (`No` throughout) |
| **Rolling Dips `< 800 RPM`** | `1` event (`t = 489.1–491.7 s`, `19.5 mph`, `9.96 AFR`, `IPW 5.90 ms`, `Load 0.99` → `0 RPM`, restarted `492.7 s`) |

---

## 2. Steady-State Closed-Loop `ECM 12163` MAF Bins (`v016` → `v017`)

*(Excludes `Closed Thr. Decel` and `|dMAFv| > 0.06 V` over `0.3 s` transients.)*

| MAF Voltage (`V`) | `n` | Median `RPM` | `UI lb/h` | Median `STFT` | Median `AEM (AFR)` | Median `Load` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `0.8` | `2,666` | `1,053` | `5.05` | **`+1.63%`** | `14.22` | `0.21` |
| `0.9` | `1,965` | `1,074` | `5.40` | **`+2.23%`** | `14.43` | `0.23` |
| `1.0` | `390` | `1,115` | `6.72` | **`+2.68%`** | `14.91` | `0.27` |
| `1.1` | `62` | `1,123` | `7.41` | **`+2.80%`** | `15.46` | `0.27` |
| `1.2` | `174` | `2,384` | `9.19` | **`+15.58%`** | `14.80` | `0.17` |
| `1.3` | `138` | `3,008` | `11.03` | **`+17.18%`** | `14.73` | `0.17` |
| `1.4` | `36` | `3,050` | `12.46` | **`+11.43%`** | `14.78` | `0.19` |
| `1.5` | `45` | `1,643` | `15.08` | **`+3.82%`** | `14.40` | `0.40` |
| `1.6` | `176` | `3,040` | `16.35` | **`+1.48%`** | `14.72` | `0.24` |
| `1.8` | `92` | `2,215` | `22.35` | **`+1.45%`** | `14.28` | `0.47` |
| `2.0` | `35` | `2,711` | `28.61` | **`+0.53%`** | `14.57` | `0.46` |
| `2.2` | `13` | `2,553` | `34.45` | **`+1.63%`** | `14.45` | `0.63` |
| `2.3` | `10` | `2,868` | `41.52` | **`-2.87%`** | `14.66` | `0.65` |
| `2.4` | `11` | `3,182` | `47.45` | **`-3.75%`** | `14.20` | `0.67` |
| `2.5` | `15` | `3,634` | `54.05` | **`-6.50%`** | `14.14` | `0.68` |
| `2.6` | `18` | `4,206` | `61.02` | **`-10.59%`** | `14.02` | `0.67` |

---

## 3. Next Step

Build and test **[`v017-maf-mid-high-trim-README.md`](../tunes/v017-maf-mid-high-trim-README.md)** from `v016-decel-anti-flood-spark.hpt` (`9` surgical cells in `ECM 12163`: `1.10–1.50 V` up `+2.6% to +8.3%`, `2.40–3.00 V` down `-5.0% to -11.0%`, leaving `0.00–1.00 V`, `1.60–2.20 V`, and `3.20–4.80 V` untouched for boost safety).
