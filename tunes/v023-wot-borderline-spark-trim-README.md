# `v023` — WOT Borderline Spark Safety Trim

- **Base / Rollback File:** `v022-dfco-rpm-exit.hpt`
- **Target File Name:** `v023-wot-borderline-spark-trim.hpt`
- **Based On:** [`docs/2026-12-06-wot-v005-review.md`](../docs/2026-12-06-wot-v005-review.md) (`logs/WOT-v005.hpl`)

## 1. Exact Calibration Change (`ECM 44583`, `Load 0.80` & `2.00` at `3,250–7,200 RPM` Only)

- **Navigator Path:** `Engine / Spark / Advance / Borderline / Spark Borderline Knock vs. RPM vs. Load` (`ECM 44583`)
- **Leave `1,000–2,800 RPM` and `Load 0.10–0.70` 100% untouched** (preserves `v013`/`v016` anti-stall low-RPM spark).
- **Pull `-1.00°` across `3,250–7,200 RPM` on `Load 0.80` and `Load 2.00`:**

| Load \ RPM | `3,250` | `5,000` | `5,750` | `6,000` | `6,250` | `6,500` | `7,200` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`0.80` (old -> new)** | `9.28 -> 8.25` | `12.00 -> 11.00` | `12.00 -> 11.00` | `12.00 -> 11.00` | `12.00 -> 11.00` | `12.00 -> 11.00` | `12.00 -> 11.00` |
| **`2.00` (old -> new)** | `8.00 -> 7.00` | `11.50 -> 10.50` | `11.50 -> 10.50` | `11.50 -> 10.50` | `11.25 -> 10.25` | `11.00 -> 10.00` | `10.75 -> 9.75` |

**Copy-Paste (`3,250–7,200 RPM` columns only):**
```text
Load 0.80:	8.25	11.00	11.00	11.00	11.00	11.00	11.00
Load 2.00:	7.00	10.50	10.50	10.50	10.25	10.00	9.75
```

**Leave 100% Untouched:** `ECM 12163` (MAF), `ECM 44511` (Fuel Base), `v022` DFCO (`ECM 2290 = 3,000`, `ECM 2291 = 2,600`, `ECM 44491 = 25`), `ECM 44554 = Disabled`, and ERFS (`ECM 6950 = 0.484`, `ECM 7596`).

## 2. Pre-Flash & Verification Checklist
- Run **Compare** against `v022-dfco-rpm-exit.hpt`: confirm **ONLY** `ECM 44583` (`Load 0.80` & `2.00`, `3,250–7,200 RPM`) differs.
- Owner performs ECU flash with battery **`> 12.4 V`**.
- Add **`Knock Retard`** to VCM Scanner and confirm `FP Cmd DC` remains active.

## 3. Test Protocol & Hard Abort Limits
- **Test:** 1 warm 3rd-gear WOT pull (`ECT >= 184 °F`) to `5,800 RPM`, lift **in gear** for `2–3 s` (workaround for draw-through MAF + VTA BOV).
- **Success Criteria:** `Timing Advance` tracks `Borderline Knock` within `<= 0.25°` (`0°` knock retard), `AFR 11.0–11.5`, `FP Cmd DC < 45.0%`.
- **Hardware Roadmap:** Keep **`<= 5,800–6,000 RPM` shift cap** until the in-tank fuel pump is upgraded; convert VTA BOV to a recirculating BPV (or blow-through MAF) to permanently eliminate clutch-in stalls.
- **Hard Abort Limits:** `FP Cmd DC >= 45.0%`, `FRPS < 30 psi`, `AFR > 11.8` (`λ > 0.80`) above `3 psi` boost, `KR > 2.0°`, `ECT > 220 °F`, `RPM < 650`.
