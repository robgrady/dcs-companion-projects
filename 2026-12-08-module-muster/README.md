# Module Muster

Module Muster is a self-contained, offline readiness desk for tracking DCS World aircraft, terrains, campaigns, asset packs, and utilities through four separate proof gates: **entitled**, **downloaded**, **enabled**, and **visible in DCS**. It is designed for the common case where a purchase exists but the user cannot tell whether the platform is downloading it, DCS has activated it, or the simulator can actually see it.

## Use

1. Open `index.html` directly in any modern browser. No server, account, build step, or network connection is required.
2. Add the exact content name, its type, the install channel (Standalone or Steam), estimated download size, and priority.
3. Select an item and click each readiness gate only after proving it. Module Muster identifies contradictions and gives the next controlled check.
4. Enter current free disk space to compare it with the not-yet-downloaded queue.
5. Record exact messages and observations in Evidence notes.
6. Copy the support handoff, print it, or export a JSON backup. Imports replace the current local roster only after confirmation.

All useful state is stored in the browser's `localStorage`. The app does not inspect the computer, access DCS files, authenticate an account, estimate actual download progress, or modify the simulator.

## Important assumptions

- Platform UI and menu wording can change. The app separates logical gates rather than claiming to reproduce every current launcher screen.
- A checked Steam DLC item and an installed Standalone item use different delivery paths; users should stay inside the channel that owns the content.
- Download size is user-entered planning data, not an official module specification.
- “Visible in DCS” means the content can be selected or otherwise positively identified in the simulator after launch; a store advertisement does not count.
- Repair or verification is deliberately recommended only after entitlement, download, and activation evidence are collected. Back up or remove user modifications before cleanup.

## Community signal

Accessed **2026-12-08**:

- r/dcsworld — “How to see progress of install?” (2026-12-04): a Steam user reported that a purchased aircraft said it was downloading but offered no obvious progress indication. This is the clearest signal for separating entitlement from platform download state.
  https://www.reddit.com/r/dcsworld/comments/1ph5sb6/how_to_see_progress_of_install/
- r/hoggit weekly questions thread (week of 2026-12-02): recurring installation, setup, and beginner questions continue to be routed into a high-volume shared help thread, favoring a compact evidence handoff instead of vague “it does not work” reports.
  https://www.reddit.com/r/hoggit/comments/1pgnr5v/weekly_questions_thread_dec_02/
- r/dcsworld — “DCS Master Server Down” (2026-12-05): reports of modules becoming unavailable during an account/server problem reinforce that files present on disk, authorization, and in-game availability are distinct states.
  https://www.reddit.com/r/dcsworld/comments/1phdeu0/dcs_master_server_down/
- r/dcsworld — “Newer Player and wanting to expand my horizons” (2026-12-07): a newer player asked where to go beyond tutorials, another current signal that ownership and learning libraries grow quickly and benefit from an explicit readiness roster.
  https://www.reddit.com/r/dcsworld/comments/1pik0cm/newer_player_and_wanting_to_expand_my_horizons/
- Eagle Dynamics support — Steam account/license transfer guidance: official background for why account binding and purchase channel must be proven before reinstalling.
  https://www.digitalcombatsimulator.com/en/support/faq/steam/

## Design posture

This is an **Operate** surface: the roster, selected item, readiness gates, and next action dominate. It intentionally avoids a marketing hero, decorative statistics, external fonts, remote assets, and runtime dependencies. The palette and typography support a compact maintenance-desk feel while retaining responsive layout, keyboard focus states, 44-pixel controls, print styling, and reduced-motion handling.
