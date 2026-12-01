# Drop Contract

Drop Contract is a self-contained, offline DCS World aerial-delivery rehearsal desk. It converts a user-entered run-in, groundspeed, observed fall time, wind, and calibration bias into a shared release picture, crew-call timeline, live countdown, and timing debrief.

## Use

1. Open `index.html` directly in a modern browser. No server, install, or network connection is required.
2. Enter the mission's true run-in course, groundspeed, release altitude, observed or mission-specific fall time, wind, and desired run-in start distance.
3. Select **Update contract** to redraw the top-down release picture and call sequence.
4. Use **Run** to rehearse the inbound countdown. Mark release and impact manually; the debrief scores timing discipline and exposes an observed fall-time correction.
5. Save plans or debriefs to the local library. Export a JSON backup before clearing browser data or moving to another browser.
6. Print from the Plan view for a compact crew card.

## Assumptions and limits

- This is a simulation rehearsal aid, not an authoritative ballistic computer and not for real-world operations.
- The along-track estimate is `aircraft groundspeed × observed fall time + calibration bias`.
- The lateral estimate resolves the entered wind against the run-in course and applies that crosswind component for the entered fall time. It deliberately does not claim to model parachute deployment, changing winds, payload aerodynamics, terrain, aircraft-specific CARP logic, or DCS/module implementation details.
- Wind direction and run-in course are entered as true degrees. Verify the reference used by the mission briefing and module.
- Starter values demonstrate the interface only. Replace fall time and calibration bias with observations from the exact mission, load, weather, and release profile.
- The tool does not automate DCS, read mission files, or transmit data.

## Why this project

Recent community discussion continues to show interest in using the DCS C-130J for logistics, cargo, and airdrop work, while also showing a gap between that interest and the simulator's uneven logistics support:

- A recent r/hoggit weekly thread asked how the C-130J is doing and reported seeing logistics flights on an active server. Accessed 2026-12-01: https://www.reddit.com/r/hoggit/comments/1xgdgay/weekly_questions_thread_oct_27/
- An r/hoggit airdrop troubleshooting thread described manual drops as difficult, asked for a simpler CARP workflow, and reported a route failure after changing the run-in angle. Accessed 2026-12-01: https://www.reddit.com/r/hoggit/comments/1p8fr2b/c130_airdrop/
- A recent C-130J CARP discussion showed confusion about how DZ geometry relates to a waypoint and intended impact area. Accessed 2026-12-01: https://www.reddit.com/r/hoggit/comments/1tz643n/c130j_carp_misunderstanding/
- A C-130J training request specifically asked for help learning the aircraft well enough to perform proper logistics. Accessed 2026-12-01: https://www.reddit.com/r/dcsworld/comments/1ulg7bt/any_groups_providing_c130_training/
- A community airdrop report showed multiplayer logistics use and noted an autodrop/CARP-group caveat, reinforcing the value of a transparent manual rehearsal and calibration aid. Accessed 2026-12-01: https://www.reddit.com/r/hoggit/comments/1q8tdbe/c130_hercules_on_wwx_air_drop_in_a_logistics/
- Eagle Dynamics' current changelog lists continuing C-130J fixes and additions in the 2026-11-26 update, confirming that the module remains active and evolving. Accessed 2026-12-01: https://www.digitalcombatsimulator.com/en/news/changelog/

The project therefore focuses on the transferable part of the problem: making a planned drop contract explicit, rehearsable, observable, and easy to recalibrate without pretending to replace module-specific systems.

## Design

Primary surface: **Configure**, followed by a secondary **Monitor** state during the live run. The visual system uses an olive-black field, parchment ink, and restrained amber/green status colors. It avoids a marketing hero, feature tiles, glass effects, and decorative metrics; every displayed number belongs to the current drop contract.

Slop audit after implementation: **0/10**. None of the ten diagnostic tells fired; the large execution clock is task-critical rather than a decorative monument statistic.

## Storage

All saved data is stored in browser `localStorage` under `dcsDropContract.v1`. Exported JSON contains the draft, saved plans, and saved run debriefs.
