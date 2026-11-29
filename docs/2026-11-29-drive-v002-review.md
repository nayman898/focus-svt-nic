# `Drive-log-v002` Review and `v013` Decision

This review covers Nic's November 29, 2026 parked-plus-driving log on **`v012`** ([`v012-dashpot-clip-README.md`](../tunes/v012-dashpot-clip-README.md)).

---

## 1. Recording Lineage & Channel Coverage

- **File:** [`logs/Drive-log-v002.hpl`](../logs/Drive-log-v002.hpl) (`1,481,261` bytes, SHA-256 `5336A3C9FBDF591BBBF052D90B454EF23DE8B9476773E995C74BA8B1577B7E74`)
- **Recorded:** `2026-11-29 22:34:12`, `699.6 s` (`1.474–701.091 s`), `69,380` rows, `ECT 100–196 °F`, `IAT 76–118 °F`
- **All 21 logged channels populated (`n = 69,380`):** Including `Fuel Pump Commanded DC (6506)`, `O2 Voltage B1S1 (6100)`, `Engine RPM (2135)`, `IAC DC (2082)`, `Air Load (18008)`, `FRPS (6507)`, `STFT Bank 1 (6304)`, `Timing Advance (2500)`, `Injector PW (6202)`, `Control Module Voltage (2100)`, `ECT (2124)`, `IAT (2127)`, and `AEM 30-(03x0,2340,5130)`. `Vehicle Speed (VSS)` was not in the channel list.
- **Calibration verification:**
  - `ECM 12163` (`v006` MAF curve): `logged / v006` ratio `0.9946–1.0079` across `0.749–1.872 V`.
  - `Idle Desired RPM`: `1,040 RPM` warm.
  - `Idle Feedback Min. Clip`: `+4.00°` during warm parked holds (`t = 270–510 s`).
  - **Fuel & Electrical:** `FRPS (6507)` held `39.9 psi` median (`36.6–49.4 psi` driving), and `Fuel Pump Commanded DC (6506)` peaked at **`36.1%` while driving** (`75.0%` only during cranking/stall).

---

## 2. Parked Releases (`t = 270–400 s`, `1,040 RPM` Target) — `v012` Verified

Raising `ECM 32945` (`0 / 10 / 15 mph`: `0.25 -> 0.40 lb/min`) eliminated the `831.5 RPM` / `9.20 s` dip seen in `Datalog-v028`:

| Release (`t_close`) | Hold / Closure RPM | Min RPM (Time) | Settle (`±75 RPM`) | Result |
| :---: | :---: | :---: | ---: | :---: |
| **#1 (`296.98 s`)** | `2,176` / `2,176` | `900.0` (`+1.21 s`) | `+2.18 s` | **PASS** |
| **#2 (`342.60 s`)** | `2,657` / `2,656` | `911.0` (`+2.29 s`) | `+8.07 s` | `>= 911 RPM` |
| **#3 (`384.04 s`)** | `2,985` / `2,968` | **`920.0`** (`+3.19 s`) | **`+3.62 s`** | **PASS** |

---

## 3. Driving Segment (`t = 510–638 s`) & Two Spark-Driven Anomalies

1. **Stall (`t = 635.22–637.78 s`, Decel #13):**
   - Throttle closed at `t = 635.22 s` (`2,198 RPM`, `TPS = 168.8`, `MAFv = 1.330 V`).
   - Draw-through VTA BOV venting/reversion spiked `MAFv` to **`1.750–2.007 V`** (`AEM = 10.62–10.81 AFR`, `STFT = -10.66%`).
   - As RPM passed through **`805.0 RPM`** (`t = 636.43 s`, **`AEM = 12.89 AFR`**, combustible), calculated `Air Load` crossed `0.80` (`0.874 -> 1.180 -> 1.734`). **`ECM 44583` (`Spark Borderline Knock`: `1,000 RPM @ 0.80 Load = -7.00°`, `1,000 RPM @ 2.00 Load = -7.31°`)** overrode `Idle Feedback` and pulled timing to **`-1.0° -> -7.0°` ATDC**, killing combustion torque and causing the `0.0 RPM` stall at `t = 637.78 s`.
2. **Rolling Decel Dip (`t = 613.07–627.27 s`, Decel #11):**
   - During a `14.2 s` rolling closed-throttle decel (`1,776 -> 752.5 RPM` at `t = 614.72 s`), `VSS > 3 mph` (`ECM 44214`) kept the PCM in `Closed Thr. Decel` (`ECM 44605`) at a flat **`5.0°`** across `800–1,000 RPM` (`Row 60 & Row 100 = 5.00°`), starving the rolling catch of torque.

---

## 4. Secondary Observations (Deferred — Not Bundled Into `v013`)

- **`EVAP Canister Purge` signature (`t = 205–241 s`, `ECT = 158–160 °F`):** `IAC` closed `49.4% -> 43.7%` and `MAFv` dropped `0.786 -> 0.630 V` while `O2` dropped to `0.03 V` / `AEM 17.1–18.00 AFR` and `STFT` climbed to `+22.02%` for `24 s` before snapping back at `t = 229 s` (`11.2 AFR`). Inspect the physical EVAP purge line/check valve; reserve EVAP isolation for a potential `v014` if needed.
- **Mid-range MAF (`1.65–1.85 V`):** Strict steady driving samples (`n = 1,478`, `~15 s` total) showed `-6.16%` to `-6.61%` STFT (`AEM 14.34–14.57 AFR`). Hold MAF edits until steady 3rd-gear light cruise (`0 psi` vacuum) confirms across `1.50–2.00 V` with `VSS` logged.

---

## 5. `v013` Calibration Decision

Build [`v013-decel-spark-README.md`](../tunes/v013-decel-spark-README.md) from `v012-dashpot-clip.hpt` with **two low-RPM decel/anti-stall spark edits only** (leaving all `>= 1,850 RPM` boost spark, MAF, ERFS, VCT, and fan cells untouched):
- **`ECM 44583` (`1,000 RPM` column only):** `Load 0.80` `-7.00° -> +5.00°`, `Load 2.00` `-7.31° -> +4.00°`.
- **`ECM 44605` (`800 & 1,000 RPM` at `Row 60` & `Row 100` only):** `5.00° -> 10.00°`.
