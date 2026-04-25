# CHANGELOG

All notable changes to BrimstoneComp are documented here.

---

## [2.4.1] - 2026-04-09

- Hotfix for threshold breach alerts not firing correctly when H2S ppm readings came in out of sequence from Modbus TCP feeds — this was causing false negatives on the alert queue and I'm honestly annoyed it took this long to surface (#441)
- Fixed the MSHA Part 50 packet formatter dropping the "Nature of Injury" field when no injury was recorded (the field should populate as N/A, not just vanish from the XML)
- Minor fixes

---

## [2.4.0] - 2026-02-14

- Added support for multi-zone sensor aggregation so a single site with more than 8 monitoring nodes can now roll up into one EPA Form 7630 submission instead of generating a separate packet per zone — this was the most-requested thing from basically every operator I've talked to (#892)
- Rewrote the PLC handshake logic for Allen-Bradley ControlLogix units; the old implementation was timing out on sites running firmware older than v32 and nobody told me until three people emailed in the same week
- Improved real-time dashboard rendering when air quality breach events are firing faster than the UI polling interval — previously it would just stack and stall, now it drains properly
- Performance improvements

---

## [2.3.2] - 2025-11-03

- Patched SO₂ exceedance calculations to use the correct 1-hour NAAQS averaging window instead of the 3-hour window that somehow survived in the config since v2.1 — if you were on 2.3.x please regenerate any reports filed after September 1st (#1337)
- SCADA data import no longer crashes when it encounters a null timestamp in the historian export, it just skips the row and logs a warning like it should have from day one
- Tweaked the incident report cover sheet to match the updated MSHA format revision from October 2025

---

## [2.3.0] - 2025-09-18

- Initial support for OPC-UA alongside the existing OPC-DA integration; most of the newer PLCs people are running don't even ship with DA support anymore so this was overdue
- Auto-detection of sensor feed units (ppm vs mg/m³) during initial calibration handshake — previously you had to set this manually in the config file and everyone got it wrong at least once
- Added a pre-inspection checklist export that bundles the last 30 days of threshold events, calibration logs, and corrective action notes into a single PDF so you actually have something to hand an inspector when they walk in the door