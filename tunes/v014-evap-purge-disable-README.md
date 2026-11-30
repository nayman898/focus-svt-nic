# v014 EVAP Canister Purge Disable — Rolling Lean-Flameout Fix Build Sheet

**Status: Ready to build and test (parked warmup -> closed-area rolling clutch-in progression).**

Build via **File -> Save As** from the exact `v013` file used for `Drive-log-v003.hpl` (`v013-decel-spark.hpt`). Save as **`v014-evap-purge-disable.hpt`**. Retain that exact `v013-decel-spark.hpt` file as rollback and record its filename, byte count, and SHA-256 alongside `v014-evap-purge-disable.hpt`.

---

## Why This Single Hypothesis (and What Stays Untouched)

`Drive-log-v003` verified `v013` spark (`9.75°` median decel spark, zero `-7°` Borderline events), but newly logged `Injector Pulse Width Cyl 1 (6202)` proved all three rolling clutch-in events (`315 RPM` dip and two `0 RPM` stalls) were **lean flameouts (`PW = 0.716–0.940 ms`, `AEM = 18.01 AFR`)** despite `+9.8°` spark and `55–60%` IAC. With `ECM 230` (`LTFT Enable`) disabled, **`EVAP Canister Purge` (`ECM 45691 / 45692 = Enabled`)** is the active background fuel-deduction loop cutting `base PW/Load` by **`-16% to -55%`** during steady cruise, idle, and closed-throttle decel.

- **Untouched in `v014`:** All `v013` edits (`ECM 44583`, `ECM 44605`), all `v012/v011/v010` edits (`ECM 32945`, `32916`, `44582`, `44218/44217`, `2291`, `32984`, `32988`), `ECM 12163` (MAF), `ECM 12002` (`Cylair Idle Filter Coeff = 0.11`, queued for `v015` only if fast clutch-in drops still dip lean once EVAP purge is off), and all ERFS / FRPS (`ECM 6950 = 0.484`, `ECM 7596`) / Deka 60 / VCT / boost spark (`10.75–11.50°` at `>= 1,850 RPM`) / fan protections.
- **EVAP DTC note:** Disabling `ECM 45691 / 45692` stops active canister purge and phantom vapor fuel cuts (standard on draw-through turbo conversions). If an informational EVAP monitor DTC (`P0443`/`P0455`) appears later, it does not affect fueling.

---

## Exact Edits from `v013-decel-spark.hpt` (`File -> Save As -> v014-evap-purge-disable.hpt`)

| ECM ID | Parameter & Navigator Path | `v013` | **`v014` Target** | Purpose |
| :---: | :--- | :---: | :---: | :--- |
| **`45691`** | `EVAP Canister Purge Switch`<br>`Fuel System / General / EVAP / EVAP Canister Purge Switch` | **`Enabled`** | **`Disabled`** | Stops active EVAP purge vapor-fuel deductions |
| **`45692`** | `EVAP Canister Purge Switch A`<br>`Fuel System / General / EVAP / EVAP Canister Purge Switch A` | **`Enabled`** | **`Disabled`** | Disables secondary EVAP purge control path |

---

## Verification & Flash Safety

1. Save, reopen `v014-evap-purge-disable.hpt`, and run a **whole-file Compare** against the exact `v013-decel-spark.hpt` parent to confirm **ONLY** `ECM 45691` and `ECM 45692` changed.
2. Record parent and candidate filenames, byte counts, and SHA-256 hashes in [`revisions.json`](revisions.json) and retain `v013-decel-spark.hpt` as rollback.
3. Owner performs all ECU writes with battery voltage **above `12.4 V`**. Preserve all returnless ERFS protections and FRPS calibration. [Repository rules](../AGENTS.md)

---

## Scanner Channel Cleanup & Staged Validation (`Drive-log-v004.hpl`)

- **Keep:** `Injector Pulse Width Cyl 1 (6202)`, `AEM 30-(03x0,2340,5130) (40001)`, and `IAT (2127)` at `1.0 s`.
- **Clean up:** Remove the duplicate `Vehicle Speed (8000)` entry; replace blank `Mass Airflow Sensor V (2302)` and `Fuel Source (19047)` with `EVAP Purge` / `Canister Purge DC` (if supported, to verify `0%`) and optional `Bank 1 LTFT`.
- **Stage 1 — Parked warm idle & rev catches (`ECT 175–196 °F`):** Confirm steady idle holds `AEM ~14.4–14.8` with zero multi-second `17–18 AFR` lean drift and rev catches stay `>= 850 RPM`.
- **Stage 2 — Closed-area rolling clutch-in stops (`15 -> 20 -> 25 -> 30 mph`):** Confirm `base PW/Load` stays `>= 4.0` (no `0.7–0.9 ms` collapse), no `18.01 AFR` lean flameout, and RPM catches `>= 800 RPM` cleanly with zero stalls.
- **Decision branch:**
  - If rolling stops pass cleanly -> proceed to `3.0–5.2 lb/min` MAF trim (`v015`).
  - If `base PW/Load` stays healthy (`~4.4–4.6`) yet rapid clutch-in RPM drops (`-1,200 RPM/s`) still dip lean due to `Air Load` lagging `MAF_Load` -> target `ECM 12002` (`Cylair Idle Filter Coeff`: `0.11 -> 0.35–0.50`) as `v015`.
- **Abort criteria:** Stall, `RPM < 650`, `FP Cmd DC >= 45.0%`, `FRPS < 30 psi`, boost `> 3 psi` with `λ > 0.80` (`AFR > 11.8`), knock retard `> 2.0°`, or `ECT > 220 °F`.

[Full Drive-log-v003 review](../docs/2026-11-29-drive-v003-review.md) | [v013 build sheet](v013-decel-spark-README.md)
