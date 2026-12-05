# Drive-log-v008 Review — `v017` Verification & `v018` WOT/Boost Fueling (`2026-12-04`)

**Executive Summary:** `Drive-log-v007.hpl` (`758.68 s`, `0–46.3 mph`) and `Drive-log-v008.hpl` (`703.67 s`, `0–61.7 mph`, max `6,350.5 RPM`, max `3.789 V` / `175.66 g/s` MAF, max `Load 1.448`) confirm **`v017` nailed both the cold-start fix and Closed-Loop MAF (`0.8–2.7 V`)**:
- **Cold start (`82 °F`) fixed:** Caught cleanly at `1,440 → 1,680 RPM` (`IAC 80–86%`) with zero `3,180 RPM` flare.
- **Closed-Loop MAF (`0.8–2.7 V`) dialed in:** Steady-state STFT held within **`-3.74% to +4.95%`** across `0.8–2.7 V` (`AEM 14.3–14.8 AFR`).
- **First real WOT / boost pulls:** Fuel pressure held **`35.5–39.1 psi`** (`Load 1.44`, `5,700–6,344 RPM`) and `FP Cmd DC` peaked at **`42.6%`** (below the `45.0%` limit), while `AEM` ran overly rich at **`9.28–10.49 AFR`** (`Spk 9.0–12.5°`, zero knock).

---

## 1. Log Provenance & Safety Health (`Drive-log-v008.hpl`)

| Field | Value |
| :--- | :--- |
| **Log file** | `logs/Drive-log-v008.hpl` (`703.67 s`, `0–61.7 mph`, max `6,350.5 RPM`) |
| **ECT / IAT / Vbat** | `ECT 82–184 °F`, `IAT 78–122 °F`, `Vbat 9.75–13.06 V` |
| **Fuel Delivery** | `FRPS 35.5–39.6 psi` under boost (`28.7 psi` ticks were key-on before crank only); `FP Cmd DC` max **`42.6%`** |
| **Open Loop FMEM** | `0` samples (`No` throughout) |
| **Stalls (`RPM = 0`)** | `0` stalls |

---

## 2. WOT / Boost Pulls (`v017` → `v018`)

| Pull | Window (`s`) | `RPM` | `TPS` | `MAFv` | `Load` | `AEM (AFR)` | `Spk` | `FRPS (psi)` | `FPDC` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Pull A** | `564.5–565.9` | `5,675–6,344` | `394–405` | `3.61–3.69 V` | `1.24–1.32` | **`10.89–11.60`** | `11.8–12.5°` | `37.2–39.1` | `38.5–39.6%` |
| **Pull B** | `605.0–608.2` | `3,942–5,732` | `450–498` | `3.04–3.75 V` | `1.06–1.44` | **`9.28–10.49`** | `9.0–12.5°` | `35.5–39.6` | `36.9–42.6%` |

---

## 3. Next Step

Build and test **[`v018-wot-boost-fuel-README.md`](../tunes/v018-wot-boost-fuel-README.md)** from `v017-maf-mid-high-trim.hpt`: trim `ECM 12163` (`3.00–4.80 V`) by `-3.6% to -7.0%` and raise `ECM 44511` (`39.1%–68.4%` TPS at `>= 2,500 RPM`) to **`0.76 λ` (`11.13 AFR`)**, bringing WOT cleanly to `~11.0–11.4 AFR` while dropping peak `FP Cmd DC` from `42.6%` down to `~38–39%`.
