## Why

Activity mappings were handled by several competing paths. DPAD defaults could navigate
instead of reaching an activity mapping, and a fallback long press was not consistently
detected once the activity screen had closed.

## What Changes

- Resolve each physical key and press type against the active activity first, then its
  `#DEFAULT_BUTTON_MAPPING=<activity_entity_id>` fallback.
- Keep the last active activity as the physical-key owner after its screen closes, unless
  `#FOCUS_HARDKEYS=0` opts out.
- In the activity list, reserve HOME long press for switching between activity-control mode
  and native YIO navigation mode.
- In activity-control mode, consume unmapped keys rather than leaking them into UI navigation.
  In UI-navigation mode, retain native tile, group and page navigation and show the selected tile.

## Capabilities

### New Capabilities

<!-- None. -->

### Modified Capabilities

- `activities`: per-press-type activity mapping fallback, including long press, and focus retention.
- `key-navigation`: the two physical-key modes outside an activity screen.

## Impact

- **Hardware models:** Remote Two and Remote 3; no model-specific hardware path changes.
- **Core dependency:** none. The change uses the existing activity description directives and
  button mappings.
- **Code:** `MainContainer.qml`, activity and base detail QML, the activity bar, global VOICE
  ownership, and the branch documentation.
- **Verification:** compile and walk both modes on a Remote Two; verify short and long press with
  both activity-specific and fallback mappings, including `#FOCUS_HARDKEYS=0`.
