# When a custom interface is useful

“I need an on/off button” usually points to a [device card](app.md). “I want a branded room screen with a trend chart, controls and a separate diagnostics page” points to Studio. Studio is the editor. Flova App is where people use the published experience.

## Plan a screen around the user's task

For a room controller, a useful first screen answers “How warm is it?”, “What temperature did I ask for?” and “Is heating active?” The trend can live on a second page. Separate setup pages from everyday controls.

| UI element | Source | What to check |
| --- | --- | --- |
| Current temperature | Template numeric datastream | Unit, precision, missing and stale readings |
| Target temperature | Writable numeric state | Allowed range and step; display requested vs actual clearly |
| Heating indicator | Reported Boolean state | Unknown feedback must not appear as off |
| Seven-day chart | Historical series or saved FlovaQL result | Device parameter, time window, grouping and units |
| Readings table | Saved FlovaQL query | Output column names and table mapping |

## Reusable versus fixed sources

A template binding lets the same interface follow the current device. A specific device source intentionally pins the value to one unit. If every room shows the same temperature, check for a fixed source or query parameter. On a widget with several inputs, check the slot as well as the stream key. A display transform can change units or shape, but cannot recover missing data.

## “It works in preview”

Studio's saved draft, the published dashboard, and the published device template are distinct. Compare the app's version with the preview, then check the selected device, permissions, and published keys. A display binding supplies a value; a control also needs the intended interaction and writable destination.

For a design review, consider narrow phones, large screens, loading, empty history, lost connectivity, and a read-only user. A missing sample should not look like a measured zero. A chart with no results needs a meaningful date range and empty state.

Official guides: [Editor](https://docs.flova-cloud.xyz/en/docs/studio/editor) · [Pages](https://docs.flova-cloud.xyz/en/docs/studio/pages) · [Bindings and queries](https://docs.flova-cloud.xyz/en/docs/studio/data) · [Interactions](https://docs.flova-cloud.xyz/en/docs/studio/interactions) · [Responsive layouts](https://docs.flova-cloud.xyz/en/docs/studio/responsive) · [Publication](https://docs.flova-cloud.xyz/en/docs/studio/publish)
