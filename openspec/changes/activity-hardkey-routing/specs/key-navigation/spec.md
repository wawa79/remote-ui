## ADDED Requirements

### Requirement: Physical-key modes outside an activity screen
When an activity screen closes while its activity remains active, the activity SHALL retain physical-key focus by default. If its description contains `#FOCUS_HARDKEYS=0`, the focus SHALL be released and the UI SHALL remain in native navigation mode. While an activity retains focus, HOME long press in the activity list SHALL toggle between two exclusive modes. In activity-control mode every physical key SHALL be routed to the activity mapping first and its `#DEFAULT_BUTTON_MAPPING` fallback second; an unmapped key SHALL be consumed and SHALL NOT move the UI selection. The selected tile SHALL NOT be highlighted in this mode. In UI-navigation mode the native YIO navigation handlers SHALL control the list, groups and pages, and the selected tile SHALL be highlighted.

#### Scenario: Activity keeps physical-key focus after closing
- **WHEN** the activity screen closes while the activity is still active and `#FOCUS_HARDKEYS=0` is absent
- **THEN** the activity remains the target of physical-key mappings and no tile is highlighted

#### Scenario: HOME long press switches to UI navigation
- **WHEN** the user long-presses HOME in the activity list while the activity owns physical-key focus
- **THEN** native YIO navigation is enabled and the selected tile is highlighted

#### Scenario: HOME long press switches back to activity control
- **WHEN** the user long-presses HOME in UI-navigation mode while the activity still owns physical-key focus
- **THEN** the activity mapping resumes and the tile highlight disappears

#### Scenario: Focus opt-out
- **WHEN** the activity description contains `#FOCUS_HARDKEYS=0` and its screen closes
- **THEN** the activity no longer receives physical keys and HOME long press cannot switch to activity-control mode

#### Scenario: Long-press fallback outside the activity screen
- **WHEN** the activity retains physical-key focus and a key's long press exists only in `#DEFAULT_BUTTON_MAPPING`
- **THEN** the fallback command runs after the long-press threshold without triggering native UI navigation

#### Scenario: Unmapped key in activity-control mode
- **WHEN** the activity and its fallback have no command for a pressed key
- **THEN** the key does not move the tile, group or page selection
