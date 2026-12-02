# Yardstick 63

Yardstick 63 is a self-contained, offline air-to-air TACAN setup and rendezvous rehearsal desk for DCS World. It turns the paired-channel rule into a fast crew contract, checks slant-range geometry, estimates time to a range gate, records an execution wire, and provides a short channel-pair recall drill.

## Use

1. Open `index.html` directly in a modern browser. No server, build step, or internet connection is required.
2. Enter Station A's TACAN channel and select X or Y. The desk assigns Station B the same-band channel 63 positions away.
3. Select whether the expected source is another paired aircraft or a bearing-capable beacon/tanker. Brief the expectation shown by the app.
4. Enter observed slant range, altitude separation, reference bearing, closure, and the desired range gate. Review the horizontal-distance estimate and timing.
5. Complete the readiness gates and mark acquisition, dropouts, gate crossings, or the join on the execution wire.
6. Use **Crew card** to copy or print the brief. Use **63 drill** to practice paired-channel recall.
7. Export mission state from **Data** when a portable backup is useful.

Useful state is persisted in browser `localStorage`. Mission data never leaves the browser unless the user deliberately copies, prints, or exports it.

## Assumptions and limits

- The paired A/A TACAN channel rule used here is a separation of 63 channels while keeping the same X/Y band; channels are limited to 1–126.
- Both stations must use their module's correct A/A transmit-receive mode. Switch names and cockpit workflows vary by aircraft.
- A paired aircraft provides distance measuring information; do not assume that it provides bearing. Bearing can be available from a suitably equipped transmitting station such as a tanker beacon, subject to DCS and module implementation.
- TACAN distance is slant range. The app estimates horizontal distance from entered altitude separation using a right-triangle model.
- Time-to-gate assumes constant closure and is only a briefing/rehearsal estimate. It is not intercept steering, collision avoidance, navigation, or identification guidance.
- Verify current behavior against the current aircraft manual and mission briefing. DCS updates can change module behavior.

## Why this project now

The November 26, 2026 DCS 2.9.32.30490 update generated immediate discussion because it included TACAN-related fixes across several current modules: F-14 A/A Y-band operation, F-4E A/A mode and X/Y selection plus bearing from stations that transmit it, and A-6E TACAN behavior. The cross-module concentration is a useful community signal: TACAN setup and expected indications are active friction points, and a compact offline pairing/rehearsal tool can prevent a cockpit switchology problem from becoming a rendezvous problem.

Recent DCS community threads also show players actively parsing the large update, reporting module-specific TACAN trouble, and asking how Yardstick ranging should be interpreted. Yardstick 63 deliberately avoids reproducing module-specific switch procedures; it provides one shared crew contract while telling users to verify the current manual for their airframe.

## Sources

Accessed December 2, 2026:

- Eagle Dynamics, **DCS release changelog** (November 26, 2026 section for 2.9.32.30490) — https://www.digitalcombatsimulator.com/en/news/changelog/
- r/dcsworld, **2026/11/26 – DCS Update Change log 2.9.32.30490** — https://www.reddit.com/r/dcsworld/comments/1y5zqg1/20261126_dcs_update_change_log_293230490/
- Eagle Dynamics Forums, **F-14A/B TACAN Issue** — https://forum.dcs.world/topic/390883-f-14ab-tacan-issue/
- r/dcsworld, **Oddball Yardstick Question** — https://www.reddit.com/r/dcsworld/comments/1bgeog7/oddball_yardstick_question/
- Heatblur F-14 manual, **TACAN** — https://f14.manuals.heatblur.se/f14ab/systems/nav_com/tacan.html
- Eagle Dynamics, **DCS F-5E-3 Flight Manual** (A/A TACAN paired-channel table and operating description) — https://www.digitalcombatsimulator.com/upload/iblock/528/DCS%20F-5%D0%95-3%20Flight%20Manual_ENG.pdf

## Files

- `index.html` — complete app with inline HTML, CSS, and JavaScript
- `README.md` — usage, assumptions, and source record
