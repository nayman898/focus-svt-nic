# v016 — Low-RPM Decel & Anti-Flood Spark (`ECM 44583` & `ECM 44605`)

**Status: Ready to build and test (closed-area `15–30 mph` rolling clutch-in stops -> gentle road check).**

Build via **File -> Save As** from the exact `v015-maf-trim.hpt` file used for `Drive-log-v005.hpl`. Save as **`v016-decel-anti-flood-spark.hpt`**. Retain `v015-maf-trim.hpt` as immediate rollback and record both filenames, byte counts, and SHA-256 hashes in [`revisions.json`](revisions.json).

---

## Why This Single Hypothesis (and What Stays Untouched)

`Drive-log-v005` verified `v015` (`ECM 12163`) achieved **zero stalls**, **3/3 parked rev-catch passes (`982 / 949 / 953 RPM`)**, and **driving MAF trims within `±3.5%`** across `1.25–2.10 V`. Only two rolling clutch-in dips (`498` and `288 RPM`) remained, both triggered when the VTA BOV vented `14–17.4 g/s` of metered air on closed throttle (`8.9–12.0 AFR`) while `ECM 44605` (`5.00°` at `2,000 RPM`) and `ECM 44583` (`7.68–4.00°` at `1,000 RPM @ 0.60–2.00 Load`) pulled timing to `6.2–7.7°`. Raising those low-RPM decel and Borderline spark cells adds `+4° to +7°` of burn advance through rich BOV clouds without adding dashpot hang or disturbing `v015` fueling.

- **Untouched in `v016`:** **`ECM 12163` (`v015` MAF curve)**, **all `>= 1,850 RPM` boost cells in `ECM 44583`** (`10.75–11.50°` boost ceiling), all dashpot tables (`32945 / 32984 / 32988`), `ECM 45691 / 45692` (`Disabled`), `ECM 32916` (`100%`), `ECM 44582` (`+4.00°`), `ECM 44218 / 44217` (`1,050 RPM`), `ECM 2291` (`1,100 RPM`), ERFS / FRPS (`ECM 6950 = 0.484`, `ECM 7596`), Deka 60 injectors, VCT, and fans.

---

## Exact Edits in VCM Editor (`2` Low-RPM Spark Tables Only)

### 1. `ECM 44583` — `Spark Borderline Knock vs. RPM vs. Load` (`1,000 RPM` Column ONLY)
- **Path:** `Engine / Spark / Advance / Borderline / Spark Borderline Knock vs. RPM vs. Load`

| Load Row | `1,000 RPM` (`v015`) | **`v016` Target** | `1,850–7,200 RPM` Columns |
| :---: | :---: | :---: | :--- |
| `0.10–0.50` | `55.00 .. 12.50°` | Keep untouched | Keep untouched |
| **`0.60`** | `7.68°` | **`12.00°`** | Keep untouched |
| **`0.70`** | `6.50°` | **`11.00°`** | Keep untouched |
| **`0.80`** | `5.00°` | **`10.00°`** | Keep untouched |
| **`2.00`** | `4.00°` | **`9.00°`** | Keep untouched (`-9.00°..10.75°`) |

### 2. `ECM 44605` — `Spark Decel vs. RPM vs. ECT` (`Row 60` & `Row 100` ONLY)
- **Path:** `Engine / Spark / Advance / Transient / Spark Decel vs. RPM vs. ECT`

| ECT Row | `800 RPM` (`v015 -> v016`) | `1,000 RPM` (`v015 -> v016`) | `2,000 RPM` (`v015 -> v016`) | `3,000–6,000 RPM` Columns |
| :---: | :---: | :---: | :---: | :--- |
| `-20`, `20` | `14.00°` (Keep) | `12.00°` (Keep) | `13.00°` (Keep) | Keep untouched |
| **`60`** | `10.00°` -> **`14.00°`** | `10.00°` -> **`14.00°`** | `5.00°` -> **`12.00°`** | Keep untouched (`5 / 15 / 16 / 17°`) |
| **`100`** | `10.00°` -> **`14.00°`** | `10.00°` -> **`14.00°`** | `5.00°` -> **`12.00°`** | Keep untouched (`5 / 15 / 16 / 17°`) |
| `200` | `14.00°` (Keep) | `12.00°` (Keep) | `13.00°` (Keep) | Keep untouched |

---

## Pre-Flash Verification, Hardware Note & Scanner Checklist (`Drive-log-v006.hpl`)

1. **Whole-File Compare:** Save, reopen `v016-decel-anti-flood-spark.hpt`, and run **Compare -> Open Compare File... -> `v015-maf-trim.hpt`** to confirm **ONLY** the `4` cells in `ECM 44583` and `6` cells in `ECM 44605` changed. Owner flashes with battery voltage **above `12.4 V`**. [Repository rules](../AGENTS.md)
2. **Scanner Channel Fix:** Restore **`Air Load (Hi Res) (18008)`** and **`Control Module Voltage (2100)`** (both logged blank in `Drive-log-v005.hpl`), and keep `MAF V (2302)`, `MAF (2300)`, `IPW (6202)`, `AEM (40001)`, `IAT (2127)` at `1.0 s`, `FRPS (6507)`, `FP Cmd DC (6506)`, and `VSS (8000)`.
3. **Hardware Action:** Recirculate the VTA BOV back into the pre-turbo intake (behind the MAF) or check for a too-soft BOV spring opening off-boost during gentle `18 mph` shifts to permanently eliminate the `14–17 g/s` (`8.9 AFR`) draw-through airflow phantom.
4. **Staged Validation & Abort Criteria:**
   - **Stage 1:** Closed-area `15–30 mph` clutch-in stops (including right after gentle `2,000–2,500 RPM` 2nd-gear pulls). **Pass:** zero stalls, rolling dips **`>= 750–800 RPM`**, `Closed Thr. Decel` timing `12–14°` across `1,000–2,000 RPM`, zero `< 9°` Borderline clips.
   - **Stage 2:** Once rolling stops pass cleanly, advance to steady `30–45 mph` vacuum/0-psi cruise (`2.0–2.6 V` MAF check) before starting the `3–5 psi` boost ramp.
   - **Abort:** Stall, `RPM < 650`, `FP Cmd DC >= 45.0%`, `FRPS < 30 psi`, boost `> 3 psi` with `λ > 0.80` (`AFR > 11.8`), knock retard `> 2.0°`, or `ECT > 220 °F`.

[Full `Drive-log-v005` review](../docs/2026-11-30-drive-v005-review.md) | [Prior `v015` build sheet](v015-maf-trim-README.md)
