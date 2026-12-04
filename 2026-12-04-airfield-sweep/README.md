# Airfield Sweep

Airfield Sweep is a self-contained, offline execution desk for assigning many DCS World airfields, heliports, and FARPs to coalitions without losing your place in a large mission. It does **not** modify a `.miz` archive; it turns a tedious Mission Editor sweep into an explicit, resumable roster with bulk planning, a one-airfield-at-a-time runner, completion tracking, undo, keyboard controls, and portable exports.

## Use

1. Open `index.html` directly in a modern browser. No server, account, install, or internet connection is required.
2. Choose **Import roster** and paste one exact Mission Editor location name per line. Add an optional region after a pipe, for example `Airfield name | Northern sector`.
3. Select any set of entries and assign them Blue, Red, or Neutral with the batch controls.
4. Keep Airfield Sweep beside DCS Mission Editor. For each current location, make the matching assignment in DCS, then choose **Mark applied & next**.
5. Export JSON to preserve or move the working roster. **Copy run sheet** creates a plain-text audit; if direct clipboard access is unavailable under `file://`, the app downloads a text file instead.

Keyboard controls outside text fields:

- `B`, `R`, `N`: set the current location to Blue, Red, or Neutral
- `Space`: mark the current location applied and advance
- `J`, `K`: next or previous pending location
- `/`: focus the roster filter

## Assumptions and limits

- Coalition ownership is applied manually in DCS Mission Editor; the app deliberately does not rewrite undocumented or version-sensitive `.miz` internals.
- Imported names should match the mission's map labels so the external roster remains auditable.
- Re-importing the same name, case-insensitively, preserves its assignment and applied status while allowing its region label to be updated.
- Browser state is saved in `localStorage` under `dcs-airfield-sweep-v1`. Resetting the desk deletes that browser-local state.
- The interface is an **Operate** surface: the execution queue, selection state, and next action dominate; there is no marketing hero or decorative data.

## Community signal

The project responds to a recurring 2026 DCS community complaint: useful Mission Editor work is possible, but repetitive setup and opaque workflows make it slow and error-prone.

- A recent r/dcsworld user specifically asked for a way to mass-select airfields and assign a whole area's locations to one coalition on maps with many airfields. Replies described manual workarounds and direct archive editing, underscoring the missing batch workflow: https://www.reddit.com/r/dcsworld/comments/1vsz70d/dcs_mission_editor/ (accessed 2026-12-04).
- Another recent r/dcsworld discussion described the Mission Editor as capable but difficult, with users recommending generators, tutorials, scripts, and learning from existing missions rather than expecting a short built-in workflow: https://www.reddit.com/r/dcsworld/comments/1wyf77n/is_it_easy_to_create_missions_like_growling/ (accessed 2026-12-04).
- A December 2026 r/dcsworld support thread showed how easy it is for a mission builder to lose control of AI behavior because an earlier task silently overrides the intended instruction. Although Airfield Sweep addresses ownership rather than AI task precedence, it applies the same community lesson: make the intended state and execution proof explicit: https://www.reddit.com/r/dcsworld/comments/1y2gjet/ai_planes_disobeying_my_direct_orders/ (accessed 2026-12-04).

## Design and privacy

All CSS and JavaScript are inline in `index.html`. There are no remote dependencies, analytics, network calls, or invented map data. The layout is responsive, uses semantic controls and visible focus states, supports reduced-motion preferences, and keeps all mission information on the local device unless the user explicitly exports it.
