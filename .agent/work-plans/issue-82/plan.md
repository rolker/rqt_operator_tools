# Plan: rqt_sonar_waterfall — remove the inline sonar-control panel

## Issue

https://github.com/rolker/rqt_operator_tools/issues/82

## Context

Sidescan settings now live in the generic `rqt_marine_control` panel
("Robot Tools / Marine Control"). The waterfall's inline `RadarControlSet`
panel is dead (driver side already merged). Removal is configuration and
deletion only; no new code. Details are in the `## Issue Review` (b8874df).

Owner decisions: README keeps a one-line pointer to Marine Control; a saved
perspective's `control_topic` is ignored silently; the 3rd CLI argument is
removed (nothing in the workspace passes it); `marine_radar_control_msgs` is
dropped entirely, including the CI clone step.

## Approach (atomic commits, all in `rqt_sonar_waterfall` unless noted)

1. **Panel + wiring.** Delete `control_panel.{hpp,cpp}` and
   `test/test_control_panel.cpp`; remove them from the CMake lib sources and
   the `test_control_panel` gtest block. In `sonar_waterfall_plugin.{hpp,cpp}`
   remove `control_panel_`, `control_section_`, `control_combo_` (toolbar
   combo), `on_control_topic_changed`, `on_control_set`, `publish_control`,
   `control_sub_`/`control_pub_`, the radar msg includes, and the
   `control_topic` save/restore (no read, no write). Keep the imagery path
   untouched.
2. **Topic filter + tests.** Remove `kRadarControlSetType`,
   `radar_control_set_topics`, the change-topic helper from
   `topic_filter.{hpp,cpp}` and their cases in `test/test_topic_filter.cpp`.
   Keep image-topic filtering tests.
3. **CLI + README.** `scripts/rqt_sonar_waterfall`: drop the `control_topic`
   argument; plugin arg parsing drops `args[2]`. README: remove the
   control-panel paragraphs (~L11, L31-38), add one line pointing to Robot
   Tools / Marine Control (`rqt_marine_control`) for sidescan transmit/range.
4. **Deps + CI.** `package.xml` (`<depend>` and description line),
   `CMakeLists.txt` (find_package, target deps, test dep, export deps),
   `.github/workflows/ci.yml` clone step (~L49-61) and its comment.

Commits 1 and 2 may not build alone if the plugin still calls the filter;
order them so each builds (do the plugin wiring and filter functions in
commit 1 if needed, tests in commit 2).

## Verification

- `grep -rn "marine_radar\|control_panel\|RadarControl"` over the package and
  `.github` is clean (history in `.agent/work-plans` stays).
- `MAKEFLAGS=-j4 ./build.sh --parallel-workers 2 --packages-up-to rqt_sonar_waterfall`
- `./test.sh --parallel-workers 2 --packages-select rqt_sonar_waterfall`;
  record the pass count; remaining tests (waterfall widget, gpu color map,
  topic filter, etc.) must still pass.
- No GUI window. Live check on the boat (garmin_sidescan via Marine Control)
  is out of scope here.

## Out of scope

Any new sidescan panel; changes to `rqt_marine_control`; rewriting old
work plans that mention the radar messages.
