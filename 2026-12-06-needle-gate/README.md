# Needle Gate

Needle Gate is a self-contained offline energy-test deck for the forthcoming Aerges DCS: F-104. It helps a pilot define a personal test contract, time and mark a six-stage profile, capture fuel/altitude/IAS/Mach observations, protect a recovery reserve, compare saved runs, and export the local record.

## Use

1. Open `index.html` directly in a modern browser. No server, installation, or network connection is required.
2. Replace the supplied example contract values with values appropriate to the released module manual, payload, weather, field, and mission.
3. Start a run, keep the four live readings current, and use **Mark stage** at Ramp, Launch, Accelerate, Climb, Apex, and Recovery.
4. Log warnings, trend changes, control cues, and decisions in the event wire.
5. Finish after at least two marks. Saved runs stay in browser `localStorage`; use Export for a portable JSON backup and Print for a paper/PDF test card.

Keyboard shortcuts outside form fields: **Space** starts or pauses the timer; **M** marks the current stage.

## Important assumptions

- This is a DCS simulation aid, not a real-world flight tool.
- Needle Gate deliberately contains no claimed F-104 limits, guaranteed performance, or authoritative procedures. The initial numeric values are an editable example test contract, not F-104 data.
- The current Aerges/ED module manual and in-simulator indications are the authority. Keep units consistent within a run.
- Comparisons are meaningful only when aircraft configuration, atmosphere, technique, and route are sufficiently similar.
- The live interpretation reports observed arithmetic from the user's marks; it does not model the F-104 flight envelope.

## Why this project now

Recent community discussion showed a strong F-104 signal: Aerges identifies the F-104 as its next DCS product, late-November teaser discussion intensified at the same time as a numbered screenshot sequence began in early December, and r/hoggit users repeatedly framed the appeal in terms of a distinctive, demanding flight experience—especially zoom-climb performance, fuel consequences, and unforgiving handling. That combination suggested a useful companion should help pilots gather disciplined evidence without inventing pre-release numbers.

Sources reviewed on **2026-12-06**:

- Aerges Engineering, project overview: https://aergesengineering.com/ — identifies DCS: F-104 as the company's next project.
- Aerges Engineering, company page: https://aergesengineering.com/index.php/about-us/ — describes the F-104 as under development.
- r/hoggit, “F-104 looks like it's near release,” posted 2026-12-04: https://www.reddit.com/r/hoggit/comments/1ycqydp/f104_looks_like_its_near_release/ — concentrated current excitement, handling jokes/cautions, and a widely upvoted zoom-climb/fuel comment.
- r/hoggit, “New F-104 teaser is out,” posted 2026-11-28: https://www.reddit.com/r/hoggit/comments/1y78242/new_f104_teaser_is_out_by_ismael_jorda_dcs_world/ — recent teaser discussion and development interest.
- r/DCSExposed, “F-104 Screenshot 1,” posted 2026-12-03: https://www.reddit.com/r/DCSExposed/comments/1ybzfjc/f104_screenshot_1_posted_by_aerges_engineering_on/ — discussion of Aerges beginning a numbered screenshot sequence and what that might signal.
- Eagle Dynamics F-104 forum: https://forum.dcs.world/forum/1188-dcs-f-104/ — the module's dedicated discussion area.

## Data and privacy

All app data remains in the current browser profile unless the user exports it. The project makes no network requests and has no external runtime dependencies.
