# Torque Sentinel

**Torque Sentinel** is a self-contained, offline AH-64D power-discipline trainer for DCS World. It presents a six-phase synthetic mission profile, dual-engine torque instruments, a collective control, continuous overtorque timing, live evidence, scoring, locally saved run history, copyable event wires, and a printable debrief.

Open `index.html` directly in a current browser. No server, internet connection, package install, or build step is required.

## How to use

1. Choose a profile, power-demand condition, and phase duration.
2. Select **Begin rehearsal**.
3. Move the collective slider, or use `Up` / `Down` for one-point changes and `Page Up` / `Page Down` for five-point changes.
4. Anticipate each phase's target band and make smooth power changes.
5. If torque enters 101–115%, unload before the continuous exposure timer reaches six seconds. Crossing 115% ends the run immediately.
6. Review in-band time, maximum torque, smoothness, score, event wire, and locally saved recent runs.

The space bar pauses or resumes when focus is not inside another control. Settings and up to 12 recent runs persist in `localStorage`; no data leaves the browser.

## Important assumptions

- This is an attention and control-discipline rehearsal, not a simulation of the AH-64D flight model, engine model, drivetrain, rotor system, weight, temperature, altitude, TGT, rotor RPM, cockpit controls, or aircraft performance.
- The four profiles, phase demands, disturbances, target bands, smoothness measure, and scoring model are invented training mechanics.
- The synthetic torque value follows the page's collective command with lag and small disturbances; it is not calculated from aircraft state.
- The 101–115% continuous six-second window and above-115% immediate-damage guardrail reflect an Eagle Dynamics staff explanation of the current DCS AH-64D drivetrain damage implementation. They are not presented as real-aircraft operating procedures and may change with later DCS updates.
- Always use current official DCS documentation, cockpit indications, and a safe simulation mission for actual module procedures.

## Community signal

Built on **2026-11-29** after reviewing a fresh AH-64D flight-model update and the resulting power-management discussion:

- DCS update **2.9.32.30490**, dated November 26, 2026, lists an updated AH-64D flight model and adds drivetrain damage from excessive torque. Accessed 2026-11-29: https://www.digitalcombatsimulator.com/en/news/changelog/stable/2.9.32.30490/
- In the Eagle Dynamics forum thread **“AH-64 Engine Damage Issues,”** an ED team response explains that 101–115% torque can damage the drivetrain after more than six continuous seconds and that above 115% can cause damage at any duration. The same discussion shows players actively trying to understand what changed and how transient exceedances are treated. Accessed 2026-11-29: https://forum.dcs.world/topic/396048-ah-64-engine-damage-issues/
- The r/hoggit discussion **“DCS AH-64D new flight model unofficial leaked”** shows strong current interest in the revised handling model, desktop-control technique, hover behavior, SCAS, and the practical learning burden introduced by major flight-model changes. Accessed 2026-11-29: https://www.reddit.com/r/hoggit/comments/1z7ul5v/dcs_ah64d_new_flight_model_unofficial_leaked/
- The r/dcsworld discussion **“My expectations for the new AH-64 FM”** similarly centers on handling difficulty, responsiveness, and the consequences of a revised model for ordinary players. Accessed 2026-11-29: https://www.reddit.com/r/dcsworld/comments/1ptj7tk/my_expectations_for_the_new_ah64_fm/

Community posts are demand signals, not technical authority. Torque Sentinel uses the official changelog and ED forum response only to define a narrow rehearsal guardrail; everything else is explicitly synthetic.

## Design notes

**Surface:** Operate is primary, with Monitor as the secondary layer. Setup stays in a narrow rail while the collective, dual torque instruments, phase contract, and exposure state dominate the composition. There is no marketing hero or equal-weight feature grid.

**System:** charcoal/olive instrument surfaces, amber action emphasis, restrained green/red state colors, Georgia numeric instruments, humanist controls, hard borders, small radii, and no decorative blur. Motion is limited to instrument response and respects `prefers-reduced-motion`.

**Slop diagnostic before repair: 0/10.** None of the ten tells fired: no tech gradient, generic indigo, feature-tile grid, accent rail, unearned blur, monument stat, icon topper, center stack, default Inter, or wrong-surface composition.

**Slop diagnostic after implementation: 0/10.** The responsive layout remains action-first; every card supports setup, control, evidence, or review.

## Files

- `index.html` — complete offline app with inline CSS and JavaScript
- `README.md` — instructions, assumptions, demand signals, sources, and design audit
