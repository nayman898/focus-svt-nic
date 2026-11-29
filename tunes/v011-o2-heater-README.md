# v011 — `O2S1` Heater Duty Cycle (`ECM 32916`)

**Status: Ready to build and test (after hardware exhaust/wiring checks).**

Build via **File → Save As** from the exact `v010-recovery.hpt` file used for `Datalog-v024`–`Datalog-v026`. Save as **`v011-o2-heater.hpt`**. Retain `v010-recovery.hpt` as rollback.

---

## Pre-Flash Hardware Checks (Do First)

In `Datalog-v026.hpl`, the brand-new downstream `O2 B1S1` showed a compressed `0.304–0.605 V` (`p10–p90`, median `0.464 V`) swing instead of crisp `~0.15 ↔ 0.85 V` switching, while the brand-new upstream AEM wideband read `17.2–17.99 AFR`. Before flashing `v011`:
1. **Cold-start exhaust leak check:** Spray soapy water around the turbo outlet V-band, downpipe flange, and wideband bung. Fix any leak first.
2. **`O2 B1S1` heater & ground check (key ON):** Confirm `~12 V` on the `B1S1` heater power pin and clean ground (`< 1 Ω` / near `0 V` drop) on the signal-return pin to battery negative.

---

## Exact Edit (`ECM 32916`)

In VCM Editor Parameter Navigator, search **`32916`**:
- **Path:** `Engine / Fuel / Oxygen Sensors / Heaters / O2S1 Heater Duty Cycle`
- Keep all `v010` edits (`ECM 32945`, `44582`, `44218/44217`, `2291`) and all ERFS / FRPS / MAF / VCT / spark / fan cells unchanged.

| Row | `v010` (`SVTv29.26`) | **`v011` Target** |
| :---: | :---: | :---: |
| `0` | `100.00` | `100.00` (Keep) |
| `30` | `100.00` | `100.00` (Keep) |
| `31` | `75.00` | **`100.00`** |
| `72` | `50.00` | **`100.00`** |
| `73` | `35.00` | **`100.00`** |
| `255` | `35.00` | **`100.00`** |
| `255` | `35.00` | **`100.00`** |

---

## Verification & Parked Test

1. Save, reopen `v011-o2-heater.hpt`, and run a **whole-file Compare** against `v010-recovery.hpt` to confirm only `ECM 32916` changed. Owner flashes with battery voltage **above `12.4 V`**. [Repository rules](../AGENTS.md)
2. **Parked warm-idle log:** Record `O2 B1S1`, `AEM`, `STFT`, `Injector PW`, `MAFv`, `RPM`, `ECT`, and `FRPS` from startup to `180 °F` (`EVAP Purge` and `LTFT` if available).
   - **Success criteria:** `O2 B1S1` switching crisply **`~0.15 ↔ 0.85 V`** and `AEM` agreeing near **`14.5–15.0 AFR`** in Closed Loop.
   - **Abort criteria:** `RPM < 650`, `FRPS < 30 psi`, `FP Cmd DC >= 45%`, or `ECT > 220 °F`.

[v010 build sheet](v010-recovery-README.md)
