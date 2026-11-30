# Drive-log-v003 Review — `v013` Verification & Rolling Lean-Flameout Root Cause (`2026-11-29`)

**Executive Summary:** `v013` (`ECM 44583` + `ECM 44605`) is **verified flashed and active**: all `-7°` Borderline timing events were eliminated and `Closed Thr. Decel` spark at `<= 1,200 RPM` rose to a **`9.75°` median**. Fuel delivery and electrical health remained solid (`FRPS` median `2.777 V ≈ 39.85 psi`, `FP Cmd DC <= 34.3%` driving, `Vbat 12.25–13.25 V` running). Newly logged **`Injector Pulse Width Cyl 1 (6202)`** proved that all three rolling clutch-in events (`315 RPM` dip and two stalls to `0 RPM`) were **severe lean flameouts (`PW = 0.716–0.940 ms`, `O2 = 0.01–0.08 V`, `AEM = 16.6–18.01 AFR`)** despite `+9.8°` spark and `55–60%` IAC. Steady-state analysis with `ECM 230` (`LTFT Enable`) disabled proves **`EVAP Canister Purge` (`ECM 45691 / 45692 = Enabled`)** is subtracting **`-16% to -55%`** phantom vapor fuel during cruise, idle, and closed-throttle decel. **`v014`** isolates disabling `ECM 45691` and `ECM 45692`.

---

## 1. Log Provenance & Channel Coverage

| Field | Value |
| :--- | :--- |
| **Log file** | `logs/Drive-log-v003.hpl` (commit `275a7c0`) |
| **Size** | `1,020,940` bytes |
| **SHA-256** | `AFB0840A3859965FE994287464EA7CAE9780A9F964E23AA3FC49596883551700` |
| **Creation Time** | `11/29/2026 11:40:33 PM` |
| **Rows / Duration** | `47,256` rows, `t = 1.508–475.758 s` (`474.2 s`) |
| **ECT / IAT / VSS** | `ECT 150–196 °F`, `IAT 76–120 °F`, `VSS 0.0–29.5 mph` |
| **Electrical (`Vbat`)** | `12.25–13.25 V` running (`9.62–10.44 V` cranking) |
| **Fuel Delivery** | `FRPS 2.53–3.27 V` (`~35.4–49.3 psi`, median `2.777 V = ~39.85 psi`); `FP Cmd DC <= 34.3%` driving (`75.0%` crank/stall only) |
| **Populated Channels (21)** | Includes `Injector Pulse Width Cyl 1 (6202)` and `AEM 30-(03x0,2340,5130) (40001)` |
| **Blank / Duplicate Channels** | Blank (`n = 0`): `Mass Airflow Sensor V (2302)`, `Fuel Source (19047)`. Duplicate: `Vehicle Speed (8000)` logged twice (columns 13 & 14). |

---

## 2. `v013` Spark Verification

| Spark Source | `n` | Timing Range | Median | Verdict |
| :--- | :---: | :---: | :---: | :--- |
| **`Closed Thr. Decel` (`<= 1,200 RPM`)** | `829` | `7.61–10.00°` | **`9.75°`** | Confirms `ECM 44605` (`800/1,000 RPM` = `10.00°`) is active |
| **`Borderline`** | `15` | `12.25–21.75°` | — | **Zero `-7°` timing events anywhere in the log** |
| **Overall Log Minimum Timing** | — | `-0.50°` | — | Occurred in `Idle Feedback` only |

---

## 3. Rolling Clutch-In Lean-Flameout Events (`Injector PW 6202` Proof)

Normal steady warm idle (`t = 150–190 s`, `CL = Yes`, `|dLoad| < 0.015`, `|dRPM| < 60`) runs **`actual PW/Load = 4.79 ms/Load`** (`base PW/(Load*(1+STFT)) = 4.79`, `STFT ~ 0%`, `AEM = 14.61 AFR`; overall steady-state median `base PW/Load = 4.61` across `n = 11,886` samples).

| Event | Window (`s`) | `VSS (mph)` | Preceding Mixture | Min `PW (ms)` | Min `base PW/Load` | `O2 (V)` / `AEM (AFR)` | Outcome |
| :--- | :---: | :---: | :--- | :---: | :---: | :---: | :--- |
| **Event 1 (`315 RPM` dip)** | `233.16–234.71` | `18.5 -> 16.4` | VTA-BOV rich (`9.73–11.35`, `STFT -8.3%`) | `0.716–0.947` | `2.09` (`-55%`) | `0.02 V` / `18.01` | `PW` snapped `0.796 -> 1.517 -> 2.978 ms` at `560–557 RPM`; saved at `315 RPM` |
| **Event 2 (Stall #1)** | `285.02–286.49` | `25.0 -> 24.3` | Mild rich decel (`11.7–13.1`, `STFT -4.3%`) | `0.735–0.830` | `2.24` (`-51%`) | `0.03 V` / `18.01` | `PW` snapped `0.735 -> 1.450 -> 2.120 ms` at `502 RPM` (`Load 0.366`) — too late, **stalled (`0 RPM`)** despite `Tim = +9.8°`, `IAC = 55.9%` |
| **Event 3 (Stall #2)** | `393.45–395.86` | `29.4 -> 26.6` | **Zero BOV rich spike (`STFT +0.5% -> +4.0%`)** | `0.843–0.940` | `2.42` (`-45%`) | `0.01–0.03 V` / `18.01` | `PW` collapsed for `1.2 s` down to `484 RPM`, snapped `0.940 -> 1.735 -> 3.105 ms` at `411 RPM` (`Load 0.385`) — **stalled (`0 RPM`)** despite `Tim = +9.8°`, `IAC = 59.4%` |

- **Contrast with non-stalling decels:** In `Ep 14` (in-gear decel, no fast clutch-in drop) and at `t = 434.2–435.7 s` (`VSS 0.3–1.0 mph`, where `base PW/Load` stayed `4.33–4.60`), the engine caught cleanly at `899 RPM`.

---

## 4. Steady-State Root-Cause Proof (`EVAP Purge` vs. `LTFT` vs. `Transient`)

Because `ECM 230` (`LTFT Enable`) is **`Disabled`**, Long Term Fuel Trim cannot shift base fueling. Yet in **three completely steady-state windows** (`|dLoad| < 0.015`, `|dRPM| < 60` over `0.3 s`, `CL = Yes`, zero throttle transient), `base PW/Load` still dropped **`-16% to -33%`**:

| Steady-State Window (`s`) | `n` | Operating Point | `base PW/Load` | `STFT` | `AEM (AFR)` | Note |
| :--- | :---: | :--- | :---: | :---: | :---: | :--- |
| `150.0–190.0` (baseline) | — | Warm idle (`0 mph`) | **`4.79`** | `~0%` | `14.61` | Clean reference |
| `249.8–250.4` | — | Part throttle (`TPS 197–206`, `1,590 RPM`, `14.6 mph`) | **`3.23`** (`-33%`) | `-6.9%` | `18.01` | Steady throttle |
| `377.9–388.9` | `390` | Steady `29 mph` cruise (`2,295 RPM`, `TPS 204`) | **`3.75`** (`-22%`) | `-6.9% -> +9.0%` | `15.61–17.38` | Steady cruise |
| `437.7–449.1` | `253` | Steady `0 mph` idle (`1,069 RPM`) | **`4.03`** (`-16%`) | `-6.4% -> +6.8%` | `17.07–18.01` | Steady idle |
| `330.0–350.0` (post-restart) | — | Post-hot-restart driving | **`5.58`** (`+17%`) | `-22.0%` (`-25.0%` peak) | `14.51` | Rich purge/restart phase |

With `LTFT` disabled, **`EVAP Canister Purge` (`ECM 45691 / 45692 = Enabled`)** is the active background fuel-deduction loop mis-learning vapor concentration from VTA-BOV rich spikes and post-restart rich phases, subtracting phantom vapor fuel during high-vacuum cruise, idle, and closed-throttle decel until manifold vacuum collapses at `Load ~ 0.37–0.38` / low RPM.

- **Secondary compounding factor (queued for `v015` only if needed):** `ECM 44325` (`Cylair Use Idle Filter Coeff = Enabled`) + `ECM 12002` (`0.11`) cause logged `Air Load (18008)` to lag `24%–53%` behind instantaneous `MAF_Load` during rapid clutch-in RPM drops (`0.259` vs `0.339` at `1,037 RPM`; `0.332` vs `0.656` at `561 RPM`; `0.374` vs `0.789` at `484 RPM`). Because `434.2–435.7 s` caught cleanly at `899 RPM` when `base PW/Load` was `4.33–4.60`, EVAP purge disable is isolated first in `v014`.

---

## 5. Steady Closed-Loop MAF Trim Summary (`ECM 12163` Held for `v014`)

| Window | MAF Bin (`lb/min`) | `n` | Median `RPM` / `Load` | Median `STFT` | Median `AEM (AFR)` |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Pre-stall (`90–282 s`)** | `0.6–0.9` | `8,246` | `1,054 RPM` | `-0.12%` | `14.64` |
| **Pre-stall (`90–282 s`)** | `1.6–2.2` | `3,524` | `2,007 RPM` / `0.37` | `-0.06%` | `14.56` |
| **Pre-stall (`90–282 s`)** | `2.2–3.0` | `2,320` | `1,865 RPM` / `0.50` | `-2.97%` | `14.72` |
| **Pre-stall (`90–282 s`)** | `3.0–4.0` | `520` | `1,956 RPM` / `0.60` | `-7.60%` | `13.91` |
| **Post-restart (`320–392 s`)** | `3.0–4.0` | `1,165` | — | `-8.05%` | `14.60` |
| **Post-restart (`320–392 s`)** | `4.0–5.2` | `321` | — | `-7.40%` | `14.53` |

`ECM 12163` is left untouched in `v014` so EVAP fuel corruption is removed before trimming the `3.0–5.2 lb/min` region.

---

## 6. Next Step

Build and test **[`v014-evap-purge-disable-README.md`](../tunes/v014-evap-purge-disable-README.md)** from the exact `v013-decel-spark.hpt` file ([`v013` build sheet](../tunes/v013-decel-spark-README.md) | [Repository rules](../AGENTS.md)).
