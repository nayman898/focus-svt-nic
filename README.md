# Nic's 2003 Focus SVT Turbo — Returnless Tuning Repository

**Base Tune:** [`tunes/SVTv29.26.hpt`](tunes/SVTv29.26.hpt) (`212,349` bytes, `UJAHAS3 / ZED0`)  
**Initial Start Tune (`v000`):** Nic writes `tunes/v000-initial-start.hpt` himself in **HP Tuners VCM Editor** from [`SVTv29.26.hpt`](tunes/SVTv29.26.hpt) using exact **Parameter Navigator `ECM` numbers**.

> [!IMPORTANT]
> Start from **`tunes/SVTv29.26.hpt`**, NOT `tunes/SVT Tune.hpt` (factory 30 lb NA read).  
> Never edit `SVTv29.26.hpt` in place — always **`File -> Save As...`** `tunes/v000-initial-start.hpt` first.

---

## Tune Build Sheets

The latest review is [WOT-v011](docs/2026-12-19-wot-v011-review.md) on **[v027](tunes/v027-decel-spark-dfco-polish-README.md)**, signing off **`v027` as complete for the current hardware** (`Closed Thr. Decel` spark fixed to `min 12.0° / med 14.2°`, WOT `2.8–4.0 V` nailed at `10.85–11.21 AFR`, Pull 1 in-gear DFCO clean with `0` stall; Pull 2 at `6,606 RPM` pegged stock pump at `48.0% FPDC / 31.6 psi FRPS`). An optional spool-in fueling + VCT trial is ready at [v028 Spool-In Fueling + VCT Polish](tunes/v028-spool-fuel-vct-README.md). Enforce a **`<= 5,400–5,500 RPM` shift cap** until the in-tank fuel pump is upgraded.

Nic confirmed **`v006`** for the November 23 logs after the upstream O₂ replacement. Warm parked idle held near 950 RPM. The first light-throttle drive had three closed-throttle dips below 650 RPM. Nic subsequently confirmed the combined `v007` + `v008` edits for `Datalog-v019`; recovery remains unstable. Use that combined file as the parent and rollback for `v009`.

For the next parked capture, log key-on through warm idle and mark the AEM comparison and throttle releases. [Diagnostic plan](docs/2026-11-23-idle-diagnostic-plan.md) · [Idle diagnostic Scanner profile](profiles/Focus_SVT_Idle_Diagnostic.Channels.xml)

- **[`tunes/v007-idle-handoff-README.md`](tunes/v007-idle-handoff-README.md)** — Earlier recipe with two low-flow decay edits in ECM 32984.
- **[`tunes/v008-low-rpm-dashpot-catch-README.md`](tunes/v008-low-rpm-dashpot-catch-README.md)** — Separate parked trial from `v006` if the first catch still undershoots, with one pre-position edit in ECM 32988.
- **[`tunes/v006-idle-fuel-README.md`](tunes/v006-idle-fuel-README.md)** — Current post-sensor baseline with about 12% more modeled airflow in the 0.70–0.90 V idle range than `v003`.
- **[`tunes/v005-dashpot-decay-README.md`](tunes/v005-dashpot-decay-README.md)** — Dashpot decay trial on hold while the recurring idle AFR reading is investigated.
- **[`tunes/v004-dashpot-catch-README.md`](tunes/v004-dashpot-catch-README.md)** — Separate pre-position trial from `v003`, with one edit at 3,150 RPM in `ECM 32988`.

- **[`tunes/v000-initial-start-README.md`](tunes/v000-initial-start-README.md)** — **Everything in one doc to build `v000-initial-start.hpt` and get the car started safely** (`ECM` numbers, exact current vs target values, copy-paste VCT matrix, verify-only table, Compare self-check, first-crank warmup log & abort rules).
- **[`tunes/v001-mafia-pos2-README.md`](tunes/v001-mafia-pos2-README.md)** — **`v001`: `ECM 12163` MAF curve for Diablo MAFia Position `2` + 20-channel VCM Scanner XML import** (fixes the `~2.2x` rich overfueling/FMEM lockout seen in `v000`/`v001` logs).
- **[`tunes/v002-idle-maf-bump-README.md`](tunes/v002-idle-maf-bump-README.md)** — **Prior bump (`v002`): smooth `+15%` low-end `ECM 12163` bump (`0.70–1.20 V`, tapering to `0%` at `>= 2.40 V`)** after `v003` lean cutoff + pre-O2 exhaust leak & Scanner XML checklist.
- **[`tunes/v003-low-end-maf-curve-README.md`](tunes/v003-low-end-maf-curve-README.md)** — **`v006` parent:** strictly convex `0.38–1.10 V` `ECM 12163` reshape (`1.20–4.80 V` untouched) calibrated from `Datalog-v005.hpl` Closed Loop trims (`+21.1%` at `0.678 V` -> `+2.7%` at `1.044 V`), plus 18-channel Scanner XML reminder and parked `1,500–2,500 RPM` test protocol.

### Modular Navigator Reference Guides
1. **[Master Build & Navigator Guide](docs/NIC_TUNE_BUILD_README.md)** — Hardware pre-flight, VCM Editor units, Navigator workflow, Compare check & abort thresholds.
2. **[01 — Returnless Fuel, Closed Loop & DTCs](docs/01-FUEL-ERFS-AND-DTC-README.md)** — Detailed walkthrough for `ECM 7596`, `ECM 44519`, `ECM 32731`, `ECM 44511`, and `ECM 50`.
3. **[02 — VCT Lockout, Idle/Dashpot & Cooling Fans](docs/02-VCT-IDLE-AND-FANS-README.md)** — Detailed walkthrough for `ECM 44412`, `44218`, `44217`, `47996`, `32984`, `32988`, `24030`, `24031`, `24035`.
4. **[03 — Verify & Keep Checklist](docs/03-VERIFY-AND-KEEP-CHECKLIST-README.md)** — Existing `SVTv29.26.hpt` values (`6950 = 0.484`, Deka 60s, FPDM PID, `10.75°–11.50°` boost spark, `12163` MAF curve) to confirm intact and **never overwrite**.

---

## Quick `v000` ECM Number Cheat Sheet (`SVTv29.26.hpt` -> `v000-initial-start.hpt`)

| Search ECM ID | Parameter Name | Current (`SVTv29.26`) | Set `v000` To |
| :---: | :--- | :---: | :---: |
| **`7596`** | `Fuel Pressure Sensor Transfer Function` | All `40` psi | `0, 0, 0, 0, 0.00, 70.00, 78.72` psi |
| **`44519`** | `Fuel Cranking vs. ECT` | `64–150°F`: `0.335–0.764` | `0.930, 0.950, 0.970, 0.985` lambda |
| **`32731`** | `Open Loop Fuel TPS Thresh vs. RPM` | `0.00` across all RPM | `200, 200, 350, 350, 0, 0, 0` |
| **`44511`** | `Fuel Base vs. RPM vs. TPS` | `2,500 RPM @ 15.6/19.5%`: `1.07 / 1.14` | `1.00 / 1.00` lambda |
| **`50`** | `Master DTC List` (`P0190/P0192/P0193/P0132`) | Disabled / No MIL | `MIL Light` |
| **`44412`** | `VCT Angle vs. RPM vs. Load` | `-49.5°` boost / active at 6k | `v037` table (`0.00°` across `4,500–7,200`) |
| **`44218` / `44217`** | `Target Idle Speed` (`P/N` & `Drive`) | `850` RPM | `950` RPM |
| **`47996`** | `Idle Spark Proportional Gain` | `2.000` | `1.000` |
| **`32984`** | `Idle Dashpot Decay vs. Dashpot Airflow` | `0.0–0.6 lb/min`: `0.00` | `0.02, 0.03, 0.04, 0.05` |
| **`32988`** | `Idle Dashpot Pre-Position vs. RPM` | `2150/3150/4150`: `0.78/1.11/1.50` | `0.55 / 0.80 / 1.00` |
| **`24030` / `24031` / `24035`** | `Fan High Speed` ECT thresholds | `225 / 215 / 235°F` | `205.0 / 199.0 / 205.0°F` |

---

## Reference & Tooling Docs

- **[Hardware & Build Profile](VEHICLE_INFO.md)** — Stock 10.2:1 Focus SVT bottom end, SPA .64 turbo, ERFS, Deka 60 lb injectors, MAFia setup.
- **[Tuning Priorities & Safety Boundaries](TUNING_PRIORITIES.md)** — Phased tuning progression and hard abort thresholds.
- **[SVTv29.26 Deep Calibration Reference](docs/SVTv29.26_CALIBRATION_REFERENCE.md)** — Verified table/scalar dump of `tunes/SVTv29.26.hpt`.
- **[First Connection Guide](docs/first-connection.md)** & **[Next Steps](docs/next-steps.md)** — Pull untouched backup, setup Scanner channels, warm idle validation.
- **[Visual Diff Viewer (`docs/index.html`)](docs/index.html)** — Browser compare page (`SVTv29.26.hpt` vs `v000-initial-start.hpt`).
- **[VCM Scanner Profile](profiles/Focus_SVT_Returnless_Boost.Channels.xml)** — Proven 18-channel `UJAHAS3` Black Oak layout (`2135` RPM, `2500` Timing, `6304` STFT B1, `6502` Fuel Pressure psi, `6506` FP Cmd DC, `2300/2302` MAF, `2082` IAC, `2240` STIT, `2127` IAT, `12947` FMEM).
- **Privacy Check:** Run `python tools/verify-privacy.py --all` before committing any logs or docs.
