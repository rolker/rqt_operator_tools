## Issue Review

**When**: 2026-12-04 11:07 -05:00
**Who**: Claude Code Agent (claude-sonnet-5-5)
**Status**: complete

**Verdict**: Scope clear and correct; proceed to plan. Several removals beyond the issue's checklist are needed.

**What the inline panel is** (all in `rqt_sonar_waterfall`):
- `ControlPanel` class: `include/rqt_sonar_waterfall/control_panel.hpp`, `src/control_panel.cpp` (listed in CMake lib sources), unit test `test/test_control_panel.cpp` (+ `ament_add_gtest(test_control_panel)` block).
- Wiring in `src/sonar_waterfall_plugin.cpp`/`.hpp`: `control_panel_`, `control_section_` (scroll area), `control_combo_` toolbar combo, `on_control_topic_changed`, `on_control_set`, `control_sub_`/`control_pub_`, the `control_topic` perspective setting, and the 3rd CLI arg.
- `topic_filter.{hpp,cpp}`: `kRadarControlSetType`, `radar_control_set_topics`, change-topic derivation helper, plus their cases in `test/test_topic_filter.cpp`.
- `scripts/rqt_sonar_waterfall` (`control_topic` argument), `README.md` (control-panel paragraphs, ~L11, L31-38).
- `package.xml` (`<depend>` L31 and description L10), `CMakeLists.txt` (find_package L18, target deps L95, test L228, export deps L259).

**Dependency check**: `marine_radar_control_msgs` is used only by `rqt_sonar_waterfall` in this repo (grep across all packages; `rqt_marine_sonar` only mentions sidescan in prose; `marine_control_widgets/control_set_widget.hpp` only mentions it in a comment). No real radar plugin here, so the dependency can be dropped entirely. Also drop the "Clone marine_radar_control_msgs source dependency" step in `.github/workflows/ci.yml` (L49-61), which the issue does not list. Other docs mentioning it (`.agent/work-plans/issue-39,58,79,86`) are history; leave.

**marine_control panel**: yes, `rqt_marine_control` already exists (`plugin.xml`, "Robot Tools / Marine Control"), generic: selects a `marine_control_interfaces/ControlSet` state topic and publishes `ControlValue` on the derived change topic. Its topic-filter test already uses a `.../sidescan/state` -> `.../sidescan/change` example. So garmin_sidescan's `~/control/state` is covered with no new panel. (Not run against a live garmin_sidescan; that is an on-boat check.) Matches the owner decision: no standalone sidescan panel.

**Issue accuracy notes**: body says "~L517 on_control_set"; it is now ~L631. The body says "standalone rqt_marine_control dock", which is correct. Coordination: driver side (marine_tools#64, PR 105) already merged, so this removal is no longer "land close together" but a catch-up; the waterfall's control combo currently finds nothing.

**Open points for the plan**: (1) whether to keep a one-line README pointer to `rqt_marine_control` for sidescan settings (suggest yes); (2) old saved perspectives containing `control_topic` / old CLI 3rd argument: ignore silently vs reject (suggest ignore; argument removal could break launch scripts, so grep the workspace for callers); (3) verify imagery path unaffected via existing tests plus build.

## Plan Authored
**Status**: complete
**When**: 2026-12-04 11:08 -05:00
**By**: Claude Code Agent (claude-sonnet-5-5)

**Plan**: `.agent/work-plans/issue-82/plan.md`
**Branch**: feature/issue-82
**Phases**: 1 (four atomic commits: panel + wiring; topic filter + tests; CLI/README; deps + CI)

### Open questions
- [ ] None blocking. Live sidescan check via Marine Control is an on-boat item.
