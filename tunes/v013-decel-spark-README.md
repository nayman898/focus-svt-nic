# v013 — Low-RPM Decel & Anti-Stall Spark (`ECM 44583` & `ECM 44605`)

**Status: Ready to build and test (closed-area moving stops -> steady cruise check).**

Build via **File → Save As** from the exact `v012-dashpot-clip.hpt` file used for `Drive-log-v002.hpl`. Save as **`v013-decel-spark.hpt`**. Retain `v012-dashpot-clip.hpt` as immediate rollback and record both filenames, byte counts, and SHA-256 hashes in [`revisions.json`](revisions.json).

---

## Why These Two Spark Edits (`Drive-log-v002.hpl` Findings)

- **Parked catches on `v012` passed cleanly:** `2,176 RPM -> 900.0 RPM` (`+2.18 s`), `2,657 RPM -> 911.0 RPM`, and `2,985 RPM -> 920.0 RPM` (`+3.62 s`). `FRPS` held `39.9 psi` median and `FP Cmd DC` peaked at `36.1%` while driving.
- **Why `Drive-log-v002` stalled at `637.78 s` (`ECM 44583`):** After a `2,198 RPM` throttle lift, draw-through VTA BOV venting/reversion spiked `MAFv` (`1.75–2.01 V`), pushing calculated `Air Load` past `0.80` (`0.874 -> 1.734`) as RPM fell through `805.0 RPM` (`AEM = 12.89 AFR`). `ECM 44583` (`1,000 RPM @ 0.80/2.00 Load = -7.00° / -7.31°`) overrode `Idle Feedback` and slammed timing to **`-7.0°` ATDC**, killing combustion torque.
- **Why the rolling decel dipped to `752.5 RPM` at `614.72 s` (`ECM 44605`):** Above `3 mph`, `Closed Thr. Decel` (`ECM 44605`) held a flat **`5.0°`** across `800–1,000 RPM` (`Row 60 & Row 100`), starving the rolling catch of torque.

---

## Exact Edits in VCM Editor (`2` Low-RPM Spark Tables Only)

Open `v012-dashpot-clip.hpt`, **Save As** **`v013-decel-spark.hpt`**, and edit **ONLY** the cells below. Keep **all boost cells (`1,850–7,200 RPM`)**, `ECM 12163` (MAF), `ECM 32945` (`0.40 lb/min`), `ECM 32916` (`100%`), `ECM 44582` (`+4.00°`), `ECM 44218/44217` (`1,050 RPM`), ERFS/FRPS (`ECM 6950 = 0.484`, `ECM 7596` linear), VCT, and fan cells untouched.

### 1. `ECM 44583` — `Spark Borderline Knock vs. RPM vs. Load` (`1,000 RPM` Column ONLY)
- **Path:** `Engine / Spark / Advance / Borderline / Spark Borderline Knock vs. RPM vs. Load`

| Load Row | `1,000 RPM` (`v012` / `SVTv29.26`) | **`v013` Target** | `1,850–7,200 RPM` Columns |
| :---: | :---: | :---: | :--- |
| `0.10–0.70` | `55.00 .. 6.50°` | Keep untouched | Keep untouched |
| **`0.80`** | `-7.00°` | **`+5.00°`** | Keep untouched (`2.00°..12.00°`) |
| **`2.00`** | `-7.31°` | **`+4.00°`** | Keep untouched (`-9.00°..10.75°`) |

### 2. `ECM 44605` — `Spark Decel vs. RPM vs. ECT` (`800` & `1,000 RPM` at `Row 60` & `Row 100` ONLY)
- **Path:** `Engine / Spark / Advance / Transient / Spark Decel vs. RPM vs. ECT`

| ECT Row | `800 RPM` (`v012 -> v013`) | `1,000 RPM` (`v012 -> v013`) | `2,000–6,000 RPM` Columns |
| :---: | :---: | :---: | :--- |
| `-20`, `20` | `14.00°` (Keep) | `12.00°` (Keep) | Keep untouched |
| **`60`** | `5.00°` -> **`10.00°`** | `5.00°` -> **`10.00°`** | Keep untouched (`5 / 5 / 15 / 16 / 17°`) |
| **`100`** | `5.00°` -> **`10.00°`** | `5.00°` -> **`10.00°`** | Keep untouched (`5 / 5 / 15 / 16 / 17°`) |
| `200` | `14.00°` (Keep) | `12.00°` (Keep) | Keep untouched |

---

## Pre-Flash, Hardware & Scanner Checklist

1. **Whole-File Compare:** Save, reopen `v013-decel-spark.hpt`, and run **Compare -> Open Compare File... -> `v012-dashpot-clip.hpt`** to confirm **only** the `2` cells in `ECM 44583` and `4` cells in `ECM 44605` changed. Owner flashes with battery voltage **above `12.4 V`**. [Repository rules](../AGENTS.md)
2. **Hardware Checks:**
   - **BOV:** Recirculate the BOV back to the pre-turbo intake pipe (between MAF and turbo inlet) or inspect the BOV spring/seat — VTA venting caused the `1.75–2.01 V` MAF / `10.6 AFR` spike before the `637.78 s` stall.
   - **EVAP:** Inspect whether the EVAP canister purge line/check valve (`ECM 45691/45692 = Enabled`) is connected or capped (`Drive-log-v002` showed a `+22.02%` STFT / `17–18 AFR` purge-like event at `t = 205–241 s`).
3. **Add `Vehicle Speed (VSS)` to VCM Scanner:** Keep all 21 channels that populated in `Drive-log-v002.hpl` (`6506 FP Cmd DC`, `6100 O2 B1S1`, `2135 RPM`, `2082 IAC`, `6507 FRPS`, `6304 STFT B1`, `2500 Timing`, `2127 IAT` at `1 s`, and `AEM`) and add `VSS` so rolling stops are separated from in-gear lugging.

---

## Staged Validation

1. **Stage 1 — Closed-Area Moving Stops (`175–195 °F ECT`, no boost):**
   - Test walking-speed maneuvering and `15–25 mph` clutch-in stops.
   - **Pass criteria:** Zero stalls, rolling dips **`>= 800 RPM`**, `Closed Thr. Decel` timing holding **`~10°`** near `1,000 RPM`, and no `-7°` timing events.
2. **Stage 2 — Steady Light-Load Vacuum Cruise (only if Stage 1 passes):**
   - Hold gentle steady 3rd-gear cruise (`0 psi` boost, `1.50–2.00 V` MAF) for `10–15 s` to verify whether `1.60–2.00 V` MAF needs a `-5%` to `-6%` trim in `v014`.
3. **Hard Abort Conditions:** Stall, `RPM < 650`, `FRPS < 30 psi`, `FP Cmd DC >= 45.0%`, `ECT > 220 °F`, knock retard `> 2.0°`, or boost `> 3 psi` with `AFR > 11.8` (`λ > 0.80`).

[Full `Drive-log-v002` review](../docs/2026-11-29-drive-v002-review.md) | [Prior `v012` build sheet](v012-dashpot-clip-README.md)
