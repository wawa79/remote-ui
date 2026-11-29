## Context

Current State Analysis against commit `bd1ded8fde952fdec372c6d3e1741934bfe14574`.

- `MainContainer.qml` mixed activity dispatch into individual DPAD and media-key default
  handlers. The same key could therefore be routed by different branches depending on its name.
- `Activity.qml` installed DPAD_LEFT/RIGHT handlers that changed activity pages even when the
  activity mapping or its fallback should own those keys.
- `BaseDetail.qml` exposed the activity fallback through a physical-key hook, but its DPAD guard
  and the screen-specific overrides made long-press fallback detection inconsistent.
- `ButtonNavigation.hasConfig(LongPress)` already supports a `physicalKeyHasHandler` callback;
  this is the intended way to make a fallback long press start the 800 ms timer.
- `Base.qml` already binds tile selection to `uiNavigationMode`; no new highlight mechanism is
  needed.

## Goals / Non-Goals

**Goals:** one explicit activity-key mode outside the detail screen; activity mapping followed by
per-press-type fallback; short and long press work in both the detail screen and retained-focus
mode; native YIO navigation is available only in UI-navigation mode.

**Non-Goals:** changing the physical key set, the 800 ms long-press threshold, Core-API mapping
schema, activity sequences, or hardware input handling.

## Decisions

- **D1 — Keep mode state in MainContainer.** The list is the only place where the user switches
  between activity control and UI navigation. Its `ButtonNavigation` sends every key through one
  router before native defaults. In activity-control mode the router consumes even an unmapped key.
- **D2 — Resolve the requested press type independently.** An activity mapping wins only when it
  contains a valid command for that type; otherwise the activity named by
  `#DEFAULT_BUTTON_MAPPING` is checked for the same key and type.
- **D3 — Use ButtonNavigation's long-press hook.** The fallback's `long_press` availability is
  reported through `physicalKeyHasHandler`, so the existing timer dispatches the same 800 ms
  gesture as a screen-local mapping.
- **D4 — Reserve HOME long press outside the activity screen.** It toggles modes only when the
  active activity retains hardkey focus. `#FOCUS_HARDKEYS=0` releases that context and leaves
  native navigation active.
- **D5 — Keep screen-specific behavior where it is meaningful.** The activity screen retains its
  POWER-off and VOICE-assistant defaults, but tries the configured fallback first. DPAD page
  navigation is removed from the activity screen because those keys belong to the mapping contract.

## Risks / Trade-offs

- **A fallback long press is not detected:** the BaseDetail hook checks the resolved command for
  the exact press type; this is also what starts ButtonNavigation's timer.
- **A mapping-mode key moves the YIO selection:** the MainContainer physical handler consumes every
  key while the retained activity owns focus, including keys without a command.
- **A tile stays highlighted while the activity is controlling hardware:** `Base.qml` derives
  selection from `uiNavigationMode`, which is false in activity-control mode.
- **VOICE starts the assistant instead of sending its mapping:** the activity's local VOICE handler
  tries the activity/fallback resolver first; the global VOICE scope is inactive while mapping mode
  owns the keypad.
- **A stale activity keeps the keypad:** stopping the activity clears the retained context and
  restores UI navigation; `#FOCUS_HARDKEYS=0` clears it on screen close.

## Migration Plan

The implementation is committed on `patch/smartNavigation`. Build and device verification remain
outstanding: on Remote Two, test activity-specific short and long presses, fallback short and long
presses, both HOME-long-press mode transitions, native UP/DOWN, group and page navigation, and
`#FOCUS_HARDKEYS=0`. Also verify that unmapped keys in activity-control mode do not move the UI.

## Open Questions

- None.
