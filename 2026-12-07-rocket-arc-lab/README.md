# Rocket Arc Lab

Rocket Arc Lab is a self-contained, offline DCS World test desk for building an **empirical** rocket-lob release bracket. It records controlled passes, measures pop-up exposure, plots release range against signed impact error, and recommends the strongest observed bracket without pretending to be a universal ballistic computer.

## Why this project

Recent DCS community discussions show a specific, repeated need rather than a generic interest in weapons calculators:

- A November 11, 2026 r/dcsworld post asked for help understanding Mi-24P S-8/S-13 lob parameters, inconsistent long/short impacts, lateral slip during pull-up, setup, and trajectory estimation.
- A December 3, 2026 r/hoggit request specifically wanted a convenient Mi-24 Hind slot to practice rocket lob attacks at a hard-target training range while reducing anti-aircraft exposure; replies also raised uncertainty about the future availability of that community training server.
- An older Eagle Dynamics forum thread asks directly for rocket-lobbing tables or procedures, showing that the information gap predates the current request.
- Eagle Dynamics' current Mi-24P product page confirms that the simulated aircraft supports S-8, S-13, and S-24B unguided rockets. The app defaults to Mi-24P/S-8 but remains airframe- and rocket-agnostic.

Rocket Arc Lab answers the gap with a repeatable personal test method that works in any local mission, even when a preferred multiplayer practice server or aircraft slot is unavailable.

## Use

1. Open `index.html` directly in a modern browser. No server, account, build step, or network connection is required.
2. Define a test contract: aircraft, rocket, range, target elevation, desired standoff, exposure ceiling, release reference, and conditions held constant.
3. Press **Pop-up** at exposure, **Release** at weapon release, and **Mask / safe** after returning to cover. The measured exposure time is transferred into the pass form.
4. Enter release speed, AGL height, pitch, range, signed impact error (`+` long, `-` short), result, and notes; then commit the pass.
5. After several comparable passes, use **Next test** and the evidence plot to refine one variable at a time.
6. Back up or restore all data as JSON, export the current set as CSV, or print a compact evidence card.

All useful state is stored in browser `localStorage`. Starting a new set preserves prior passes in the JSON backup but switches the visible ledger and analysis to a fresh test set.

## Important assumptions

- This is a **DCS simulation training aid**, not real-world weapons guidance.
- Recommendations are descriptive statistics from the user's own recorded DCS passes. They are not a physical trajectory model, official table, or guaranteed solution.
- A useful test set requires reasonably stable weather, load, target, ingress, and control technique.
- The signed error convention is positive for long and negative for short. Lateral error can be described in the pass note; the current evidence map intentionally focuses on the long/short bracket requested in community discussions.
- The exposure timer measures the interval from the user's pop-up mark to mask/safe mark. It does not read telemetry from DCS.
- The app's default Mi-24P/S-8 labels reflect the strongest current community signal. Both fields are editable.

## Community signals and sources

Accessed December 7, 2026:

- r/dcsworld — “Mi-24P lob tossing rockets help” (November 11, 2026): https://www.reddit.com/r/dcsworld/comments/1xtjno6/mi24p_lob_tossing_rockets_help/
- r/hoggit — “Hoggit Training Server Request” (December 3, 2026): https://www.reddit.com/r/hoggit/comments/1yc7iby/hoggit_training_server_request/
- Eagle Dynamics Forums — “Table, procedures for rocket lobbing” (March 6, 2023): https://forum.dcs.world/topic/320584-table-procedures-for-rocket-lobbing/
- Eagle Dynamics — DCS: Mi-24P Hind product page: https://www.digitalcombatsimulator.com/en/products/helicopters/hind/

## Files

- `index.html` — complete application with inline CSS and JavaScript
- `README.md` — usage, assumptions, and provenance
