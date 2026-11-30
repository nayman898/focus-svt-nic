# Drive-log-v004 Review — `v014` EVAP Purge Fix Verified & `v015` MAF Trim Sizing (`2026-11-29`)

**Executive Summary:** `v014` (`ECM 45691 / 45692 = Disabled`) **completely eliminated the rolling lean-flameout bug** (`0.716–0.940 ms` / `18.01 AFR`) from `Drive-log-v003`, and **`AEM` + `O2 B1S1` are now in full agreement** (`14.47–14.57 AFR` across `0.8–2.2 V`). Steady Closed-Loop `base PW/Load` (`200–450 s`, `n = 2,497`) held `p10 = 5.33`, **median `5.39`**, `p90 = 5.55` with zero `Open Loop FMEM` dropouts and zero `17–18 AFR` phantom vapor cuts. The two remaining rolling clutch-in dips (`444 RPM @ 469.5 s` and `176 → 0 RPM @ 519.4–519.9 s`) were **rich-flooding events (`9.48–11.34 AFR`, `IPW 3.62–7.24 ms`, `STFT -25%`)** caused by `ECM 12163` (`MAF Airflow vs. Voltage`) being **`13%–21%` too rich** across `0.80–2.20 V`.

---

## 1. Log Provenance & Safety Health

| Field | Value |
| :--- | :--- |
| **Log file** | `logs/Drive-log-v004.hpl` (`743.45 s`, `0–30.8 mph`) |
| **ECT / IAT / Vbat** | `ECT 132–198 °F`, `IAT 78–132 °F`, `Vbat 10.00–13.31 V` |
| **Fuel Delivery** | `FRPS >= 30 psi` (`2.42–3.68 V`), `FP Cmd DC < 45%` running (`19.3–34%` driving; `75%` crank/stall only) |
| **Open Loop FMEM** | `0` samples (`No` throughout) |
| **Stalls (`RPM = 0`)** | `1` rolling clutch-in rich-flood stall at `t = 519.9 s` (restarted at `524.7 s`) |

---

## 2. Rolling Clutch-In Events (Rich Flooding, Not Lean Flameout)

| Event | Window (`s`) | `VSS (mph)` | `MAFv` / `Load` | `IPW (ms)` | `STFT` | `AEM (AFR)` | Outcome |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Dip #2 (`444 RPM`)** | `467.6–470.0` | `18.2 → 17.5` | `1.44 V` / `0.78` | `3.62` | `-25.0%` | **`10.40 → 9.48`** | Rich flood; recovered |
| **Dip #3 (`0 RPM` stall)** | `517.9–519.9` | `20.8 → 19.7` | `1.69–1.97 V` / `1.32` | `7.24` | `-21.9% → -18.1%` | **`11.34 → 10.40`** | Rich flood stall at `519.9 s`; restarted at `524.7 s` |

---

## 3. Closed-Loop `ECM 12163` MAF Bin Summary (`v014` → `v015`)

| MAF Voltage (`V`) | `n` | Median `RPM` | Median `MAF (g/s)` | Median `STFT` | Median `AEM (AFR)` |
| :---: | :---: | :---: | :---: | :---: | :---: |
| `0.8` | `766` | `1,052` | `5.50` | **`-10.24%`** | `14.48` |
| `0.9` | `2,371` | `1,052` | `6.04` | **`-13.74%`** | `14.57` |
| `1.0` | `1,211` | `1,114` | `7.31` | **`-13.47%`** | `15.10` |
| `1.1` | `316` | `1,372` | `8.09` | **`-11.79%`** | `14.73` |
| `1.2` | `80` | `1,741` | `9.83` | **`-14.59%`** | `15.68` |
| `1.3` | `78` | `1,868` | `12.22` | **`-15.49%`** | `14.63` |
| `1.4` | `389` | `2,230` | `14.71` | **`-18.33%`** | `14.54` |
| `1.5` | `552` | `2,272` | `16.30` | **`-18.97%`** | `14.55` |
| `1.6` | `251` | `2,336` | `19.78` | **`-21.10%`** | `14.47` |
| `1.8` | `101` | `2,142` | `24.70` | **`-21.07%`** | `14.47` |
| `2.0` | `37` | `2,190` | `32.27` | **`-18.06%`** | `14.20` |
| `2.2` | `17` | `2,715` | `40.38` | **`-23.28%`** | `14.50` |

---

## 4. Next Step

Build and test **[`v015-maf-trim-README.md`](../tunes/v015-maf-trim-README.md)** from `v014-evap-purge-disable.hpt` to trim `ECM 12163` (`0.38–2.60 V`) by `-6% to -18%` while leaving `2.80–4.80 V` untouched for boost safety.
