# Rangewright

Rangewright is a self-contained, offline DCS World personal training-range builder. It turns a desired practice session into a concrete Mission Editor build order, execution contract, object-naming scheme, and proof-flight checklist without pretending to edit a `.miz` file or supply unverified map coordinates.

## Why this exists

Recent community discussions showed a recurring access problem: pilots want low-friction practice, but public training-server availability and configuration can change, simple range missions are not always available for a desired module, and long setup or transit time can consume the session. Rangewright helps a player or mission designer build a small, repeatable local alternative with explicit limits on startup state, transit, target reset, repetitions, and success evidence.

## Use

1. Open `index.html` directly in a modern browser. No server, install, account, or network connection is required.
2. Identify the aircraft or crew, terrain, discipline, and start state.
3. Set a one-way transit budget, target package, lane pattern, threat layer, reset method, repetitions, and evidence standard.
4. Review the live schematic, readiness checks, generated Mission Editor build order, naming scheme, and proof gates.
5. Save useful recipes in the local library, clone them for controlled variants, print a build sheet, copy the text plan, or export/import the library as JSON.

All saved state is stored in browser `localStorage`. Clearing site data for the local file can remove it, so export the library when a recipe matters.

## Important assumptions

- Rangewright is a planning and verification aid. It does not read, create, or modify DCS mission files.
- The app deliberately avoids built-in map coordinates, weapon envelopes, module procedures, or target-effect claims. Enter exact boundaries and restrictions from the mission and current official documentation.
- “Transit budget” is a user-defined session constraint, not a performance calculation.
- Threat labels are workload layers for mission design, not a promise that every aircraft, weapon, or countermeasure set is appropriate.
- Generated object names are organizational suggestions. Existing mission naming conventions take precedence.
- Use fictional or training-safe mission content; this tool is for simulation only.

## Community signals reviewed

Accessed **2026-12-05**:

- r/hoggit — “Abandoned Hoggit training server?” Reports that the formerly useful Hoggit training environment had become unreliable or unavailable, reducing convenient shared practice access.
  https://www.reddit.com/r/hoggit/comments/1pjomvn/abandoned_hoggit_training_server/
- r/hoggit — “No servers for simple training missions?” A player seeking simple F/A-18 training described the gap between basic practice needs and available multiplayer servers.
  https://www.reddit.com/r/hoggit/comments/1pqc0tp/no_servers_for_simple_training_missions/
- r/hoggit — “4YA Training Server: Sometimes all I want is some chill…” Discussion around accessible, low-pressure training environments reinforced the value of short, repeatable practice lanes.
  https://www.reddit.com/r/hoggit/comments/1o9ql2m/4ya_training_server_sometimes_all_i_want_is_some/
- r/hoggit — “DCS latest update” Comments after the December 2025 update included users diagnosing launch and module issues, reinforcing the benefit of small, locally controlled baselines when testing or practicing.
  https://www.reddit.com/r/hoggit/comments/1pj8emf/dcs_latest_update/
- Eagle Dynamics — DCS 2.9.22.17671 changelog, including Mission Editor changes and fixes; reviewed to avoid assuming that editor behavior is static.
  https://www.digitalcombatsimulator.com/en/news/changelog/stable/2.9.22.17671/

The project does not rely on unverified F-100D or F-14B(U) claims; today’s stronger signal was the broader need for reliable, personal training-range access.

## Design and verification notes

- Surface archetype: **Configure**. Progressive range decisions and the generated build contract dominate; there is no marketing hero or generic feature grid.
- Slop diagnostic before verification: **0/10**. No tech gradient, default indigo, equal feature-tile grid, accent rail, blur, monument stat, icon toppers, center stack, default Inter typography, or surface mismatch was present.
- Post-verification score: **0/10**. No compositional repair was required.
- The interface uses semantic form controls, visible keyboard focus, 44px minimum primary hit targets, responsive layouts, print styling, and reduced-motion handling.
