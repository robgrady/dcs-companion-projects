# Shadow Split

Shadow Split is a self-contained, offline DCS World performance-isolation desk. It turns a vague “this module or scene is slow” complaint into an eight-run, three-factor comparison that separates:

- baseline aircraft versus suspect aircraft;
- a light scene versus a loaded scene; and
- a low shadow setting versus a high shadow setting.

The app calculates the average effect of each factor, highlights the operationally worst matched pair, and recommends one narrow follow-up test. It stores the active contract and run evidence in `localStorage`, exports JSON and CSV, and prints a compact test brief.

## Use

1. Open `index.html` directly in a modern browser. No server, installation, network, or build step is required.
2. Lock the DCS version, display mode, resolution/headset, modules, scenes, shadow settings, and test method.
3. Fly the eight runs in order. Keep weather, mission time, camera, traffic, mirrors, view direction, warm-up, and observation window unchanged except for the named factor changes.
4. Enter average FPS and, when available, the 1% low. Add a short observation and mark each run complete.
5. Review the factor effects and the matched heavy-condition pair. Export the evidence before changing another variable.

## Interpretation and assumptions

- Shadow Split is an experimental organizer, not a hardware benchmark or engine profiler.
- The factor values are simple differences of matched group means. They describe this test contract only.
- “Worst pair” compares the suspect and baseline modules in the loaded scene at the high shadow setting; it is not a full statistical interaction model.
- FPS results are meaningful only when the mission, camera, view direction, display mode, DCS version, and observation window are controlled.
- A small difference should be repeated before drawing conclusions. The app treats a main effect below 3 FPS as inconclusive guidance, not proof of equivalence.
- The prefilled F-14B / F-14B(U) labels are editable. The desk works with any two modules or variants.
- No performance data, hardware information, or mission information leaves the browser unless the user explicitly exports a file.

## Community signal

Live searches on **2026-12-03** found a concentrated set of player reports after the F-14B(U)-era update describing severe or repeatable frame-rate losses, requests to identify whether shadows were responsible, and materially different behavior between the F-14B and F-14B(U). The useful common thread was not a settled root cause; it was the need for controlled, matched evidence that distinguishes aircraft-specific cost from scene load and graphics-setting interaction.

Sources reviewed (accessed 2026-12-03):

- r/hoggit — “F14 poor performance with the new update, anyone?”: https://www.reddit.com/r/hoggit/comments/1pdmz4b/f14_poor_performance_with_the_new_update_anyone/
- r/dcsworld — “Average 16 FPS in F-14B(U)”: https://www.reddit.com/r/dcsworld/comments/1pddkph/average_16_fps_in_f14bu/
- r/hoggit — report that F-14B(U) performance could be “20/30 fps lower than the B”: https://www.reddit.com/r/hoggit/comments/1peevax/f14bu_butters_my_toast/
- r/hoggit — user report that the F-14B remained smooth while the F-14B(U) struggled in the same general setup: https://www.reddit.com/r/hoggit/comments/1pdv90c/f14bu_unplayable_performance/
- r/hoggit — post-patch report of a measurable F-14B(U) FPS increase, reinforcing the value of recording exact build numbers: https://www.reddit.com/r/hoggit/comments/1pf01ys/35_fps_increase_in_f14bu/
- Eagle Dynamics forum — DCS 2.9 performance feedback thread, including repeated requests for reproducible mission/settings evidence: https://forum.dcs.world/topic/389409-29-performance/
- Eagle Dynamics forum — DCS 2.9.22.10709 performance feedback: https://forum.dcs.world/topic/380223-dcs-292210709-performance/

Search results also surfaced older, recurring complaints about shadows and FPS. Those helped frame shadows as a test factor but were not treated as proof that shadows caused the F-14 reports.

## Offline and accessibility notes

- All HTML, CSS, and JavaScript are inline in `index.html`.
- The app uses semantic headings, labeled controls, visible keyboard focus, 44-pixel control targets, responsive layouts, print styling, and reduced-motion handling.
- Useful state persists locally. Reset requires confirmation.
