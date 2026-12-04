# rqt_sonar_waterfall

An [rqt](https://wiki.ros.org/rqt) plugin that renders a scrolling **backscatter
waterfall** from `marine_acoustic_msgs/RawSonarImage`, with client-side image
processing.

> **Status:** sidescan support implemented on issue
> [#39](https://github.com/rolker/rqt_operator_tools/issues/39): live
> port/starboard `RawSonarImage` subscriptions, the scrolling waterfall, the
> view controls (color map, gain, contrast, history, manual/auto range,
> freeze) are all in place. Multibeam-backscatter row extraction is deferred to
> [#40](https://github.com/rolker/rqt_operator_tools/issues/40).

## Design

The viewer is built around a geometry-agnostic waterfall (one row per ping) fed
by a `RowExtractor` strategy, so it can cover both sonar geometries from the
same `RawSonarImage` contract:

| Geometry | `beam_count` | Waterfall row | Status |
|----------|--------------|---------------|--------|
| Sidescan | 1 | the per-ping sample series (port\|starboard) | this package (#39) |
| Multibeam backscatter | M | one value per beam (reduce samples) | deferred ([#40](https://github.com/rolker/rqt_operator_tools/issues/40)) |

## Topics

- **Subscribes** (`marine_acoustic_msgs/RawSonarImage`): a port and a starboard
  topic, selected in the toolbar (e.g. `edgetech_sonar`'s
  `sonar_image_{port,starboard}_{low,high}`).

Sidescan settings (transmit, range) are set from the Robot Tools → Marine
Control plugin (`rqt_marine_control`), not from this viewer.

## Usage

```bash
ros2 run rqt_sonar_waterfall rqt_sonar_waterfall
# or load "Sonar Waterfall" from the rqt Plugins → Robot Tools menu
```
