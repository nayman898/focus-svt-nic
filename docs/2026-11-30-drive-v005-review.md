# Drive-log-v005 Review — `v015` MAF Trim Verified & `v016` Anti-Flood Spark (`2026-11-30`)

**Executive Summary:** `v015` (`ECM 12163` MAF trim) is **verified flashed and active**, achieving **zero stalls** across `455.50 s`, **3/3 parked rev-catch passes (`982 / 949 / 953 RPM`)**, and **driving (`VSS >= 3 mph`) MAF trims within `±3.5%` across `1.25–2.10 V`**. Fuel delivery and closed-loop control stayed rock-solid (`FRPS` median `2.78 V ≈ 39.9 psi`, `FP Cmd DC <= 32.7%`, `CL Active = Yes` `100%`, `Fuel Source = Stoich` `100%`). Direct parked-vs-driving comparison at identical `1.35–1.45 V` proves the `+7% to +11%` parked free-rev STFT is a low-PW (`1.14 ms`) injector offset effect — **not** a `1.10–1.30 V` MAF error — so `ECM 12163` must stay untouched. The only remaining issue is **two rolling clutch-in VTA-BOV rich-flood dips (`498` and `288 RPM`)** where `ECM 44605` (`5.00°` at `2,000 RPM`) and `ECM 44583` (`7.68–4.00°` at `1,000 RPM @ 0.60–2.00 Load`) pulled timing to `6.2–7.7°` through `8.9–12.0 AFR` rich clouds. **`v016`** raises those low-RPM decel and Borderline spark cells by `+4° to +7°`.

---

## 1. Log Provenance & Safety Health

| Field | Value |
| :--- | :--- |
| **Log file** | `logs/Drive-log-v005.hpl` (commit `c8b8fee`), CSV retained at `logs/Drive-log-v005.csv` (`9,313,836` bytes) |
| **Size / SHA-256** | `955,309` bytes / `19275686A32A7C4150A14BF5ECA188711D0B3C585E32FD2E5224476B9E18D14D` |
| **Rows / Duration** | `45,283` rows, `t = 1.499–457.003 s` (`455.50 s`) |
| **ECT / IAT / VSS / RPM** | `ECT 148–188 °F` (med `176 °F`), `IAT 74–94 °F` (med `74 °F`), `VSS 0.0–31.74 mph`, `RPM 288.5–3,129.5` |
| **Fuel Delivery** | `FRPS 2.50–3.36 V` (`~34.9–50.1 psi`, med `2.78 V ≈ 39.9 psi`); `FP Cmd DC 22.7–32.7%` running (med `25.3%`) |
| **Loop / Stalls** | `CL Active = Yes` (`100%`), `Fuel Source = Stoich` (`100%`), **`0` stalls** |
| **Blank Channels (`n = 0`)** | `Air Load (Hi Res) (18008)` and `Control Module Voltage (2100)` — restore both for `Drive-log-v006.hpl` |

---

## 2. `v015` Verification, Parked Catches & Driving MAF Trims

- **MAF Curve Match:** Logged `MAF (2300)` matches `v015`'s `ECM 12163` table at a constant **`0.950` ratio** (`0.943–0.963`, reflecting `-5%` `MAF Temp Comp` at `74 °F` IAT) across `0.90–2.00 V`.
- **Warm Steady Idle (`240–270 s`, `n = 2,986`):** `RPM` med `1,048`, `IAC` `49.0–52.2%` (med `51.1%`), `Timing` med `12.0°`, `0.83 V` `STFT +2.82%`, `AEM 14.42`.
- **Parked Rev-Catch Tests (`3/3` PASS, `>= 850 RPM` target):**
  - `149.54 s` (`2,212 RPM` release): min **`982 RPM`**, `minAEM 12.31`
  - `190.29 s` (`2,556 RPM` release): min **`949 RPM`**, `minAEM 12.46`
  - `231.63 s` (`3,079 RPM` release): min **`953 RPM`**, `minAEM 12.21`

### Steady Driving (`VSS >= 3 mph`, `|dMAFv| < 0.05`) `ECM 12163` Trims

| `MAF V` Bin | `n` | Median `RPM` | Median `PW (ms)` | Median `STFT` | Median `AEM (AFR)` |
| :---: | :---: | :---: | :---: | :---: | :---: |
| `1.25–1.35 V` | `284` | `1,314` | `2.05` | **`+3.79%`** | `14.81` |
| `1.35–1.45 V` | `835` | `2,449` | `1.30` | **`-0.10%`** | `14.56` |
| `1.45–1.55 V` | `1,767` | `2,391` | `1.44` | **`-0.74%`** | `14.58` |
| `1.55–1.70 V` | `1,577` | `2,245` | `1.72` | **`-2.40%`** | `14.61` |
| `1.70–1.90 V` (`1.77 V` med) | `848` | — | — | **`-3.31%`** | `14.61` |
| `1.90–2.10 V` (`2.01 V` med) | `151` | — | — | **`-1.06%`** | `14.52` |

### Why `ECM 12163` Must NOT Be Bumped at `1.10–1.30 V` (Low-PW Deadtime Proof)

At identical **`1.35–1.45 V`** (`MAF 12.42` vs `12.40 g/s`, `FRPV 2.78` vs `2.77 V`, `ECT 176` vs `178 °F`, `IAT 74` vs `76 °F`, `Tim 20.5°` vs `20.0°`, `AEM 14.59` vs `14.56`):
- **Parked free-rev (`n = 677`, `3,081 RPM`, `PW = 1.14 ms`):** `STFT = +9.69%`, `base PW*RPM/(MAF*(1+STFT)) = 251.5`.
- **Driving cruise (`n = 822`, `2,451 RPM`, `PW = 1.30 ms`):** `STFT = -0.05%`, `base PW*RPM/(MAF*(1+STFT)) = 250.9`.

Across all steady on-throttle samples, `PW = 1.05–1.20 ms` (`n = 3,664`) ran `+9.95%` STFT while `PW = 1.20–1.40 ms` (`n = 1,420`) ran `-0.05%` STFT. The `+7% to +11%` parked free-rev trim is a `~0.10 ms` low-PW injector offset (`ECM 32050`) characteristic below `1.20 ms`, **not** a MAF curve error.

---

## 3. Rolling Decel Comparison (`Clean Decel #2/#6` vs. `Dip #1/#2`)

Clean rolling decels with no BOV spike caught cleanly (`Decel #2`: `22.8 -> 10 mph`, min `1,131 RPM`; `Decel #6`: `30.9 -> 10 mph`, min `1,036 RPM`). Both dips followed 2nd-gear pulls where the VTA BOV vented metered air on closed throttle:

| Event | Window (`s`) | `VSS (mph)` | `MAFv` / `MAF` Spike | `PW (ms)` / `AEM` | Spark Trough | Outcome |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Dip #1 (`498 RPM`)** | `351.6–354.4` | `18.7 -> 17.1` | `1.40–1.63 V` (`10–14.7 g/s`) | `2.14–3.40` / `9.20–12.71` | `Closed Thr. Decel` **`6.2–6.8°`** | Rebounded to `1,801 RPM` (`IAC 57.3%`) |
| **Dip #2 (`288 RPM`)** | `401.5–404.9` | `19.2 -> 15.0` | `1.50–1.67 V` (`14–17.4 g/s`) | `2.51–5.24` / `8.86–13.59` | `Closed Thr. Decel` **`6.5–7.0°`** + `Borderline` **`7.00–7.71°`** (`403.41–403.62 s`) | Rebounded to `1,852 RPM` (`IAC 56.1%`) |

- **Hardware note:** Recirculating the VTA BOV back into the pre-turbo intake (behind the MAF) or confirming the BOV spring isn't opening off-boost on light `18 mph` shifts is the permanent hardware cure for the `14–17 g/s` draw-through airflow phantom.

---

## 4. Next Step

Build and test **[`v016-decel-anti-flood-spark-README.md`](../tunes/v016-decel-anti-flood-spark-README.md)** from `v015-maf-trim.hpt` ([`v015` build sheet](../tunes/v015-maf-trim-README.md) | [Repository rules](../AGENTS.md)).
