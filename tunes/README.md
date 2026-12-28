# Tune Revision Catalog

All tune binaries (`.hpt`) and calibration documentation live here.

### Revision Guides

- **Current Final Street Tune (`v029` — Validated):** [Mid-Cruise MAF Polish + DFCO Gate Audit Build Sheet](v029-mid-maf-dfco-audit-README.md). Validated in `logs/WOT-v013.hpl` (`0` stalls in `17.5 min`, steady CL `STFT` `-1.01% to +1.58%`, Pull 1 `2,670 -> 5,919 RPM` nailed `12.0–12.4` off-boost -> `11.08–11.40 AFR` in boost with `0.0°` KR and `34.1–37.6 psi FRPS`, `FPDC 44.5% @ 5,560 RPM`). Complete for current hardware; enforce `<= 5,500–5,600 RPM` shift cap until fuel pump upgrade.

- **Latest Logged (`v028` — Validated):** [Spool-In Fueling + VCT Polish Build Sheet](v028-spool-fuel-vct-README.md). Logged in `logs/WOT-v012.hpl` (`68 °F` cold start clean, `v028` `0.80/0.76 λ` step verified via `IPW/Load`, Pull 1 to `5,701 RPM` / `Load 1.640` held `43.3% FPDC` / `34.1 psi FRPS` / `max Blk-Spk 1.23°`, `v027` decel spark `13.5–13.8°`; `AEM` wideband logged `0` samples, steady `1.6–2.4 V` `STFT +3.0% to +6.0%`, `DFCO 1` engaged at `2,240 RPM / 20.7 mph`); parent and rollback for `v029`.

- **Current Final Street Tune (`v027` — Validated):** [Post-WOT Decel Spark + Extended DFCO Delay Polish Build Sheet](v027-decel-spark-dfco-polish-README.md). Validated in `logs/WOT-v011.hpl` (`Closed Thr. Decel` spark @ `2,500–3,400 RPM` fixed to `min 12.0° / med 14.2°`, WOT `2.8–4.0 V` nailed at `10.85–11.21 AFR`, Pull 1 in-gear DFCO clean with `0` stall, Pull 2 at `6,606 RPM` pegged stock pump at `48.0% FPDC / 31.6 psi FRPS`). Complete for current hardware; enforce `<= 5,400–5,500 RPM` shift cap until fuel pump upgrade.

- **Latest Logged (`v026` — Validated):** [Boost Fuel Ramp + Anti-Shuffle Fix Build Sheet](v026-boost-ramp-antishuffle-README.md). Logged in `logs/WOT-v010.hpl` (`0` boost lean ticks `> 11.8 AFR`, `0.50 s` OL ramp, `0` driving/WOT `Torque Control` chop, WOT `10.71–11.10 AFR`, `FRPS 33.6–35.5 psi`, `FPDC 45.1–45.5%` at `5,600 RPM`); parent and rollback for `v027`.

- **Prior Logged (`v025`):** [Upper WOT Fuel Safety Enrich + Off-Boost VCT Build Sheet](v025-upper-wot-fuel-safety-README.md). Logged in `logs/WOT-v009.hpl` (`3.8–4.2 V` WOT fixed at `10.97 AFR`, `FRPS >= 34.1 psi`, `Blk - Spk <= 1.25°`, `STFT -1.66% to +1.33%`, uncovered `2.0–2.4 s` OL fuel ramp lag and `72` `Torque Control` spark-chop events); parent and rollback for `v026`.

- **Prior Logged (`v024`):** [Pre-Boost Spark Restoration Build Sheet](v024-preboost-spark-README.md). Logged in `logs/WOT-v008.hpl` (pre-boost spark `14.0–18.5°` passed with `0` KR and boost `Blk - Spk <= 1.42°`, but `FRPS` sagged to `31.6–32.9 psi` above `5,100 RPM`, leaning `3.8–4.2 V` to `11.75–12.36 AFR`); parent and rollback for `v025`.

- **Current Final Street Tune (`v023` — Validated):** [WOT Borderline Spark Safety Trim Build Sheet](v023-wot-borderline-spark-trim-README.md). Validated in `tunes/WOT-v006.hpl` (`CL MAF 0.8–2.5 V` `14.49–14.70 AFR`, `WOT 3.0–4.16 V` `10.98–11.47 AFR`, `FRPS >= 34.5 psi`, clean in-gear DFCO, safe `9.0–10.2°` actual WOT spark) and hot-soak validated in `logs/WOT-v007.hpl` (`120 °F IAT / 196 °F ECT`, `STFT -4.35% to +2.07%`, `WOT 10.6–11.65 AFR`, `FPDC 43.3%` med). Complete for current hardware; enforce `<= 5,500–5,600 RPM` shift cap in cool `< 80 °F` weather (`<= 5,800 RPM` warm) until fuel pump upgrade, and stay in gear `2–3 s` on WOT lift until VTA BOV is converted to recirculating BPV / blow-through MAF.

- **Latest Logged (`v022`):** [DFCO RPM Window Fix Build Sheet](v022-dfco-rpm-exit-README.md). Logged in `WOT-v005` (WOT `2.8–4.02 V` nailed at `10.92–11.45 AFR`, `FPDC max 44.8% < 45%`, `FRPS 35.2–39.3 psi`, clean in-gear DFCO on Pull 1, `1.0–1.35°` active knock retard at warm WOT, clutch-in stalls confirmed as draw-through MAF + VTA BOV venting); parent and rollback for `v023`.

- **Latest Logged (`v021`):** [O2 Temp Control Disable + Upper WOT MAF Trim Build Sheet](v021-o2-temp-dfco-wot-maf-README.md). Logged in `WOT-v004` (`0.9–2.5 V` CL MAF `14.39–14.77 AFR`, WOT `2.8–4.09 V` nailed at `10.88–11.56 AFR` to `5,860 RPM` / `186.7 g/s`, `FRPS 34.3–39.2 psi`, `0` `Exhaust Temp Enrich`, clean in-gear DFCO on Pull 2, clutch-in DFCO stall on Pull 4); parent and rollback for `v022`.

- **Latest Logged (`v020`):** [Fast DFCO + Exhaust Temp Enrich Disable Build Sheet](v020-fast-dfco-anti-stall-README.md). Logged in `WOT-v003` (`0.9–2.6 V` CL MAF `-0.61% to +3.80%`, WOT `3.0–4.0 V` `11.57–10.79 AFR`, `FPDC` `45.3–46.8%` at `5,538–5,919 RPM`, `Exhaust Temp Enrich` via `ECM 44554` blocked fast DFCO and caused 1 rolling stall at `368.4 s`); parent and rollback for `v021`.

- **Latest Logged (`v019`):** [WOT MAF Trim Build Sheet](v019-wot-maf-trim-README.md). Logged in `WOT-v002` (`0.8–2.6 V` CL MAF `-0.29% to +2.55%`, WOT `2.8–4.4 V` nailed at `10.68–11.03 AFR` to `6,873 RPM` / `4.32 V` / `230.6 g/s`, stock pump maxed at `47.5–48.0%` FPDC above `5,900 RPM`, 4 post-WOT clutch-in stalls); parent and rollback for `v020`.

- **Prior Logged (`v018`):** [WOT/Boost Fueling Build Sheet](v018-wot-boost-fuel-README.md). Logged in `WOT-V001` (`0.8–2.6 V` CL MAF `±1.76%`, 3 WOT pulls to `5,756 RPM` / `4.00 V` / `184.5 g/s`, `10.14–10.71 AFR` rich across `3.0–4.0 V`, `FRPS` `31.8–33.2 psi` at peak, `FP Cmd DC` unlogged); parent and rollback for `v019`.

- **Prior Logged (`v017`):** [MAF Mid/High Trim + Cold-Start Fix Build Sheet](v017-maf-mid-high-trim-README.md). Logged in `Drive-log-v007` and `Drive-log-v008` (`82 °F` cold start fixed, `0.8–2.7 V` MAF within `-3.7% to +4.9%`, WOT `9.28–10.49 AFR` at `42.6%` FPDC); parent and rollback for `v018`.

- **Prior Logged (`v016`):** [Low-RPM Decel & Anti-Flood Spark Build Sheet](v016-decel-anti-flood-spark-README.md). Logged in `Drive-log-v006` (`Closed Thr. Decel` `12–15°`, 1 VTA-BOV rich-flood stall at `491.7 s`, steady `STFT ±3%` at `0.8–1.1 V` & `1.5–2.2 V`, `+11–17%` lean pocket at `1.2–1.4 V`, `-3.8% to -10.6%` rich at `2.4–2.6 V`); parent and rollback for `v017`.

- **Prior Logged (`v015`):** [MAF Curve Trim Build Sheet](v015-maf-trim-README.md). Logged in `Drive-log-v005` (`0` stalls, parked catches `982 / 949 / 953 RPM` PASS, driving MAF trims `±3.5%` across `1.25–2.10 V`, `FP Cmd DC <= 32.7%`, 2 VTA-BOV rich-flood dips `498`/`288 RPM` at `6.2–7.5°`); parent and rollback for `v016`.

- **Prior Logged (`v014`):** [EVAP Canister Purge Disable Build Sheet](v014-evap-purge-disable-README.md). Logged in `Drive-log-v004` (EVAP lean flameouts eliminated, `base PW/Load` `5.39`, `AEM`/`O2` aligned `14.5 AFR`, rich flooding on 2 rolling dips due to `-13% to -21%` MAF bias); parent and rollback for `v015`.

- **Prior Logged (`v013`):** [Low-RPM Decel & Anti-Stall Spark Build Sheet](v013-decel-spark-README.md). Logged in `Drive-log-v003` (`9.75°` median decel spark, zero `-7°` Borderline events, `FP Cmd DC <= 34.3%`, 2 rolling lean-flameout stalls at `PW = 0.716–0.940 ms`); parent and rollback for `v014`.

- **Prior Logged (`v012`):** [Low-Speed Dashpot Clip Build Sheet](v012-dashpot-clip-README.md). Logged in `Drive-log-v002` (`900 / 911 / 920 RPM` parked PASS, `36.1%` max driving `FP Cmd DC`, `637.8 s` `-7°` stall / `752.5 RPM` `5°` rolling dip); parent and rollback for `v013`.

- **Prior Logged (`v011`):** [O2 Heater Duty Cycle Build Sheet](v011-o2-heater-README.md). Logged in `Datalog-v027` (`O2` swing restored `0.30–0.89 V`) and `Datalog-v028` (`STFT +0.55%`, `AEM 14.59 AFR`, zero stalls, catches `955 / 913 / 832 RPM`).

- **Prior Logged (`v010`):** [Recovery Build Sheet](v010-recovery-README.md). Unclips low-speed dashpot (`ECM 32945`), raises idle spark floor (`ECM 44582`), sets `1,050 RPM` idle (`ECM 44218/44217`), and raises DFCO exit (`ECM 2291`) on `v009`.

- **Latest Assumed Logged Recipe (`v009`):** [Return-to-Idle Airflow Build Sheet](v009-return-to-idle-README.md). Add earlier and longer dashpot airflow support from the exact combined v007 + v008 file used for Datalog-v019; includes a staged path to a controlled moving test.
- **Earlier Decay Recipe (`v007`):** [Idle Handoff Build Sheet](v007-idle-handoff-README.md). Test two low-flow dashpot decay edits from the exact `v006` file, with `v006` as rollback.
- **Earlier Pre-Position Recipe (`v008`):** [Low-RPM Dashpot Catch Build Sheet](v008-low-rpm-dashpot-catch-README.md). Test more pre-position at 2,150 RPM from the exact `v006` file if the first idle catch still undershoots.
- **Current Baseline (`v006`):** [Idle Fuel Build Sheet](v006-idle-fuel-README.md). Confirmed after the upstream O₂ replacement in `Datalog-v016.hpl` and `Drive-log-v001.hpl`.
- **Trial on Hold (`v005`):** [Low-Airflow Dashpot Decay Build Sheet](v005-dashpot-decay-README.md). Idle AFR briefly improved on `v003` before the lean reading recurred. The `v012` capture gives the Scanner reference for the parked fuel trial.
- **Pre-Position Trial (`v004`):** [Dashpot Catch Build Sheet](v004-dashpot-catch-README.md). Test a single `ECM 32988` adjustment from `v003`.
- **Fresh `v000` README Doc:** **[`v000-initial-start-README.md`](v000-initial-start-README.md)**
- **MAFia Position `2` Base (`v001`):** **[`v001-mafia-pos2-README.md`](v001-mafia-pos2-README.md)** — `ECM 12163` 30-point Position `2` MAF curve (`lb/h` & `lb/min` tables) and 20-channel VCM Scanner XML import steps.
- **Low-End Bump (`v002`):** **[`v002-idle-maf-bump-README.md`](v002-idle-maf-bump-README.md)** — Smooth `+15%` low-end `ECM 12163` bump (`0.70–1.20 V`, tapering to `0%` at `>= 2.40 V`) after `v003` lean cutoff + pre-O2 exhaust leak & Scanner XML checklist.
- **`v006` Parent (`v003`):** **[`v003-low-end-maf-curve-README.md`](v003-low-end-maf-curve-README.md)** — Strictly convex `0.38–1.10 V` `ECM 12163` reshape (`1.20–4.80 V` untouched) calibrated from `Datalog-v005.hpl` Closed Loop trims (`+21.1%` at `0.678 V` -> `+2.7%` at `1.044 V`), plus mandatory 18-channel XML import & parked `1,500–2,500 RPM` test protocol.
- **Starting Base Tune:** [`SVTv29.26.hpt`](SVTv29.26.hpt) (`212,349` bytes) — **DO NOT modify in place.**
- **Target Output Files:** `tunes/v000-initial-start.hpt` (`File -> Save As` from `SVTv29.26.hpt`) -> `tunes/v001-mafia-pos2.hpt` -> `tunes/v002-idle-maf-bump.hpt` -> `tunes/v003-low-end-maf-curve.hpt`.

### Modular Navigator Docs (`docs/`)
1. [Master Build & Navigator Guide](../docs/NIC_TUNE_BUILD_README.md)
2. [01 — Returnless Fuel, Closed Loop & DTCs](../docs/01-FUEL-ERFS-AND-DTC-README.md)
3. [02 — VCT Lockout, Idle/Dashpot & Cooling Fans](../docs/02-VCT-IDLE-AND-FANS-README.md)
4. [03 — Verify & Keep Checklist](../docs/03-VERIFY-AND-KEEP-CHECKLIST-README.md)

### Versioning Rules
1. **`v000` (`v000-initial-start.hpt`)** is Nic's initial self-built startup & idle tune derived from `SVTv29.26.hpt`. Future MAF, drivability, and boost revisions increment cleanly from **`v001`**, **`v002`**, etc.
2. **Never edit an existing `.hpt` file in place.** Always `Save As` the next revision before making changes and record its SHA-256 hash in [`revisions.json`](revisions.json).
3. Keep an untouched ECU read from the vehicle in `../backups/` per [`docs/first-connection.md`](../docs/first-connection.md).
