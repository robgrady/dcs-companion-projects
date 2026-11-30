# Nine-Line Relay

**Nine-Line Relay** is a self-contained, offline DCS World close-air-support scratchpad and readback trainer. It presents fictional controller traffic in paced chunks, gives the pilot a structured nine-line form, checks critical readback fields, saves recent results locally, and produces a copyable or printable card.

Open `index.html` directly in a current browser. No server, account, internet connection, package install, or build step is required.

## How to use

1. Select one of the five fictional traffic sets, choose manual or timed transmission pacing, and enter your callsign.
2. Select **Start reception**. Copy each chunk into the numbered form; use **Next chunk**, **Repeat**, and **Back** as needed.
3. Preserve uncertainty instead of silently repairing it. The training contract recommends entering `?` when a value was missed.
4. Enter line 4, line 6, and the restriction in the **Readback contract**.
5. Select **Check readback**. The score combines the three readback values with the copied line 4, line 6, and restriction.
6. Use **Reveal / compare** to inspect all nine answers, then repair the card and re-check.
7. Save the result locally, copy the card as text, or print the briefing form.

The **Free scratchpad** mode removes scripted traffic and grading so the form can be used beside a live DCS session. The current traffic set, pace, callsign, and up to ten completed runs persist in `localStorage`; no data leaves the browser.

Keyboard shortcuts outside form fields: `Left Arrow` / `Right Arrow` change chunks and `Space` pauses or resumes the mission clock.

## Important assumptions

- This is a listening, note-taking, and readback rehearsal—not a simulation of DCS AI JTAC logic, a specific aircraft's avionics, a human controller, a multiplayer server's procedures, or real-world CAS qualification.
- All target geometry, callsigns, grids, frequencies, control types, restrictions, and scenarios are fictional training content created for this app.
- The grading deliberately checks exact normalized content for a narrow training contract. Real communication can use valid wording that this simple checker would not accept.
- The app uses a familiar nine-line-shaped worksheet because the community repeatedly asks how to receive and act on CAS/JTAC information. It does not claim that every DCS mission, module, server, or historical setting uses one universal format.
- Use current DCS module documentation, mission briefing material, server rules, and the controller's actual instructions during play.

## Community signal

Built on **2026-11-30** after reviewing current and recurring requests for practical air-to-ground and JTAC/CAS learning aids:

- A recent r/dcsworld thread, **“I need some help with the JF-17 targeting system,”** shows a new pilot specifically struggling with air-to-ground employment and asking for practical help. Accessed 2026-11-30: https://www.reddit.com/r/dcsworld/comments/1omwvrv/i_need_some_help_with_the_jf17_targeting_system/
- Another r/dcsworld discussion, **“Best module to learn A2G combat,”** asks which aircraft best teaches air-to-ground work, reflecting continued demand for approachable training rather than another reference-only page. Accessed 2026-11-30: https://www.reddit.com/r/dcsworld/comments/1n2bmv8/best_module_to_learn_a2g_combat/
- The r/hoggit post **“The Community A-10 Guide has been updated”** points pilots to a large updated guide and generated substantial engagement, signaling both active A-10/CAS interest and the value of smaller practice tools that sit beside long-form documentation. Accessed 2026-11-30: https://www.reddit.com/r/hoggit/comments/1nql985/the_community_a10_guide_has_been_updated/
- The Eagle Dynamics forum thread **“Cold War CAS Guide Series”** collected a multi-part guide around practical CAS execution, including nine-line use, visual talk-ons, maps, and threat-aware attacks. Accessed 2026-11-30: https://forum.dcs.world/topic/396804-cold-war-cas-guide-series/
- A recurring r/hoggit question, **“JTAC / FAC(A) 9 Line guide for Hog pilots,”** demonstrates the durable need for a concise way to understand and practice the information flow. It is older than the other signals, so it was treated as evidence of recurrence rather than current module news. Accessed 2026-11-30: https://www.reddit.com/r/hoggit/comments/4oyvby/jtac_faca_9_line_guide_for_hog_pilots/

Community posts are demand signals, not technical authority. Nine-Line Relay therefore keeps its scenarios fictional, labels its scope, and trains copy/readback discipline rather than presenting itself as official procedure.

## Design notes

**Surface:** Operate is primary, with Configure as a narrow secondary layer. The active radio traffic and paper-like nine-line form dominate the composition; setup stays in a left rail and readback evidence stays in a right rail. This is not a marketing surface, so it has no centered hero or equal-weight feature cards.

**System:** near-black field desk, olive equipment panels, warm paper worksheet, amber transmission state, restrained green/red comparison cues, Georgia display type, humanist UI text, and monospaced radio/form data. Borders and type hierarchy provide structure without glass, excessive radii, or decorative icons. Motion is limited to transmission state, progress, and notifications and respects `prefers-reduced-motion`.

**Slop diagnostic before implementation: 0/10.** No tech gradient, generic indigo, feature-tile grid, accent rail, unearned blur, monument stat, icon topper, center stack, default Inter, or wrong-surface composition was planned.

**Slop diagnostic after implementation: 0/10.** The final layout remains an action-first three-rail operating desk at wide viewports and a coherent single-column form on mobile; none of the ten tells fired.

## Files

- `index.html` — complete offline app with inline CSS and JavaScript
- `README.md` — instructions, assumptions, demand signals, sources, and design audit
