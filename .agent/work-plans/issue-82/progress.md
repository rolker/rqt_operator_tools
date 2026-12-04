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

## Plan Review
**Status**: complete
**When**: 2026-12-04 11:08 -05:00
**By**: Claude Code Agent (claude-sonnet-5-5)

**Verdict**: Approve; the plan matches the code and needs no change.
**Must-fix**: none.

**Checks against the code**
- Every RadarControlSet / marine_radar_control_msgs use is covered: control_panel.{hpp,cpp}, test_control_panel.cpp, plugin hpp/cpp (includes, subscription, publisher, on_control_set, publish_control), topic_filter.hpp, test_topic_filter.cpp, scripts/rqt_sonar_waterfall, README, package.xml, CMakeLists (L18, 95, 228, 259) and ci.yml L49-61. No other package in the repo uses them.
- Commit order builds: commit 1 removes the plugin's callers of radar_control_set_topics and derive_change_topic while the filter functions and their tests still exist, so it compiles; commit 2 then removes the now-unused functions and tests; commit 3 touches only the script, README and args[2]; commit 4 drops the msgs dependency after nothing includes it. (Keep the args[2] parse in the plugin out of commit 1 only if control_combo_ is gone there; simplest is to drop args[2] in commit 1 with the combo.)
- Imagery path untouched: port/starboard combos, range_topics and raw_sonar_image_topics stay; the only shared edits are the vbox layout lines and the control_combo_ toolbar entry.
- CI step removal is right: only marine_radar_control_msgs comes from that unh_marine_radar clone; the marine_colormap clone step is separate and stays.
- No workspace launcher or script passes a 3rd CLI argument.

**Minor notes (not blocking)**
- derive_change_topic stays in rqt_marine_control; its removal here is not duplicate loss.
- Drop the unused QScrollArea include if nothing else uses it.

## Checkpoint
**Status**: complete
**When**: 2026-12-04 11:09 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Decided-by**: host (plan review: approve, no must-fix)
**After**: plan
**Decision**: proceed

Fold the two review notes in: drop the args[2] parse in commit 1 with the combo; remove the QScrollArea include if nothing else uses it.

## Implementation
**Status**: complete
**When**: 2026-12-04 11:12 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Branch**: feature/issue-82

**Commits** (each built with `MAKEFLAGS=-j4 ./build.sh --parallel-workers 2 --packages-up-to rqt_sonar_waterfall`)
- 485ddd5 refactor: remove the inline sonar-control panel (ControlPanel + test, Controls combo, sub/pub, args[2] parse, control_topic save/restore, QScrollArea include). Build: OK.
- a1f7de5 refactor: drop kRadarControlSetType, radar_control_set_topics(), derive_change_topic() and their test cases. Build: OK.
- ae30923 docs: launcher drops the control_topic argument; README drops the panel paragraphs and points to Robot Tools / Marine Control (rqt_marine_control). Build: OK.
- 195475a build: drop marine_radar_control_msgs from package.xml, CMakeLists (find_package, target, export) and the CI unh_marine_radar clone step. Build: OK.

**Results**
- Tests: `./test.sh --parallel-workers 2 --packages-select rqt_sonar_waterfall`: 19/19 ctest entries passed (11 gtest + 8 linters); colcon summary 250 tests, 0 errors, 0 failures, 32 skipped.
- Grep for `marine_radar|RadarControl|control_panel|ControlPanel` over `rqt_sonar_waterfall/` and `.github/`: clean.
- Pre-commit: not configured in this repo. No GUI opened.
- Left as is: a comment in `marine_control_widgets/control_set_widget.hpp` (L52-53) still says it generalizes `rqt_sonar_waterfall::ControlPanel`; that class is now gone (history note, outside the package).

## Local Review (Pre-Push)
**Status**: complete
**When**: 2026-12-04 11:14 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Verdict**: changes-requested

**Branch**: feature/issue-82 at `fe3290b`
**Base**: origin/jazzy
**Depth**: Standard (reason: .github/workflows/ci.yml touched; 15 files, +153 -733, mostly deletions)
**Must-fix**: 1 | **Suggestions**: 0
**Round**: 1 | **Ship**: continue — round 1: 1 must-fix; first round always re-reviews after fixes

Specialists: static (yamllint ci.yml, xmllint package.xml, cppcheck plugin + topic_filter: clean); governance and plan drift (all four planned commits match the plan, owner decisions honoured: control_topic ignored silently, 3rd CLI arg dropped, CI clone step dropped); Claude adversarial (no findings); Codex (2 README suggestions, dropped: the 3rd CLI arg removal and the driver-side ControlSet move are recorded owner decisions with no remaining in-workspace callers). Gemini skipped per handoff.

Imagery path checked: port/starboard/depth combos, subscriptions, args[0]/args[1], save/restore of image/depth topics and vbox order are unchanged; an old perspective's control_topic key is never read, so it loads cleanly. CI still clones marine_colormap, marine_control, udp_bridge_interfaces and marine_interfaces/marine_contacts unchanged; nothing else in the repo used marine_radar_control_msgs.

### Findings
- [ ] (must-fix) Doc comment still says it generalizes `rqt_sonar_waterfall::ControlPanel`, a class this branch deletes; reword to describe the removed panel as history (or drop the reference) — `marine_control_widgets/include/marine_control_widgets/control_set_widget.hpp:52`

## Implementation
**Status**: complete
**When**: 2026-12-04 11:15 -05:00
**By**: Claude Code Agent (claude-haiku-5-5)
**Branch**: feature/issue-82

- [x] Must-fix from Local Review 2ef3fa4: control_set_widget.hpp doc comment no longer names rqt_sonar_waterfall::ControlPanel (41776d9).

## Local Review (Pre-Push)
**Status**: complete
**When**: 2026-12-04 11:15 -05:00
**By**: Claude Code Agent (claude-haiku-5-5)
**Verdict**: approved
**Round**: 2

- Scope commit 41776d9 (doc comment in marine_control_widgets/include/marine_control_widgets/control_set_widget.hpp): pass. Diff is 1 insertion, 2 deletions, all within the `///` comment block; no code lines touched.
- Reworded paragraph: pass. Reads cleanly as "Follows the marine_control contract: one input widget per ControlItem type ..." and no longer names rqt_sonar_waterfall::ControlPanel. Round 1 must-fix resolved.
- Stale-name grep (ControlPanel|RadarControl|marine_radar over *.hpp/*.cpp/*.txt/*.xml/*.md/*.yml, excluding .agent/ and .git/): pass, no matches.
- Working tree clean, HEAD 52d545a: pass.

## Checkpoint
**Status**: complete
**When**: 2026-12-04 11:16 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Decided-by**: host (round 2 approved; branch up to date with origin/jazzy)
**After**: publish
**Decision**: publish

## Checkpoint
**Status**: complete
**When**: 2026-12-04 11:18 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Decided-by**: owner ("Drop the CI edits": the gh token has no workflow scope, so GitHub refused the push)
**After**: publish
**Decision**: publish

The ci.yml hunk of the dependency commit is removed (history rewritten; the commit is now 1b0db76). The CI step that clones unh_marine_radar stays; unused and harmless.

## Integrated Review
**Status**: complete
**When**: 2026-12-04 11:36 -05:00
**By**: Claude Code Agent (claude-haiku-5-5)
**Reviews-read**: none

**PR**: #119 at `d3b8ef3`
**Sources**: 2 (Local Review (Pre-Push) @ `41776d9`, round 2 approved; CI rollup)
**Cross-source confirmations**: 0
**CI**: all-pass

### Findings
No open findings. The round 1 must-fix (stale ControlPanel doc reference in `marine_control_widgets/include/marine_control_widgets/control_set_widget.hpp`) is fixed in 5d359c7 and verified: no ControlPanel reference remains under `marine_control_widgets/`. The Pre-Push entry at `fe3290b` is stale (not an ancestor of head after the history rewrite) and its finding is closed by this triage.

### False positives
- none

## Checkpoint
**Status**: complete
**When**: 2026-12-04 11:41 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Decided-by**: owner ("Merge (Recommended)")
**After**: merge
**Decision**: merge
