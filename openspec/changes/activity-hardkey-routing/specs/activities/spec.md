## MODIFIED Requirements

### Requirement: Physical button mapping in an activity
The activity's `button_mapping` SHALL be applied while its screen is open. For each physical key and requested press type, a valid command in the activity's own mapping SHALL take priority. If no valid command exists for that press type, the activity named by `#DEFAULT_BUTTON_MAPPING=<activity_entity_id>` SHALL be checked for the same key and press type. The fallback SHALL be resolved independently for `short_press` and `long_press`; fallback activities SHALL NOT be chained. A `short_press` mapping SHALL send `cmd_id` with `params` to its entity on press and on every auto-repeat; a `long_press` mapping SHALL run after the long-press threshold. For a media player mapped to VOLUME_UP or VOLUME_DOWN with the volume-up/down feature the volume overlay SHALL be shown as well. For a remote entity with a `cmd_id` that does not contain "remote." (a simple IR command), each auto-repeat SHALL send `remote.send` with `command` = cmd_id and `repeat` = 4, and the release SHALL send `remote.stop_send`; a `cmd_id` containing "remote."` SHALL be repeated verbatim without a stop command. A `button_mapping` update from the core SHALL be applied live. A mapping whose target entity is Unavailable SHALL NOT send its command; the refusal names that entity, as specified in `entity-commands`. While the activity itself is Unavailable its whole button mapping SHALL be inactive and BACK and HOME SHALL close the activity screen (see `entity-detail-controls`). Unmapped DPAD_LEFT/RIGHT SHALL NOT change activity pages. POWER SHALL turn the activity off and VOICE long press SHALL start the configured voice assistant only when no activity or fallback command handles that press.

#### Scenario: Activity mapping takes priority
- **WHEN** an activity and its `#DEFAULT_BUTTON_MAPPING` fallback both define the same key and press type
- **THEN** the activity's own command is sent

#### Scenario: Fallback fills a missing press type
- **WHEN** an activity maps a key's `short_press` but has no `long_press`, and its fallback maps that key's `long_press`
- **THEN** a short press runs the activity command and a long press runs the fallback command

#### Scenario: Fallback long press while the activity screen is open
- **WHEN** the activity screen is open and the requested long press exists only in its fallback mapping
- **THEN** the fallback command runs after the long-press threshold

#### Scenario: Mapped button pressed
- **WHEN** the user presses a button whose short press is mapped to a light's `light.toggle`
- **THEN** `light.toggle` is sent to that light

#### Scenario: Held button on an IR command
- **WHEN** the user holds a button mapped to the simple command "VOL+" of an IR remote
- **THEN** `remote.send {command: "VOL+", repeat: 4}` is sent per repeat and `remote.stop_send` on release

#### Scenario: Mapped device is unavailable
- **WHEN** the user presses a mapped button while the remote is awake and the mapped receiver is Unavailable
- **THEN** no command is sent and the notification "<name> is unavailable" names the receiver

#### Scenario: Activity itself is unavailable
- **WHEN** the activity whose screen is open becomes Unavailable and a mapped button is pressed
- **THEN** nothing is sent, and BACK or HOME closes the activity screen
