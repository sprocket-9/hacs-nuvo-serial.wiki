Instructions contributed by [tofu713](https://github.com/tofu713).

You can push track metadata (artist, title, album) and playback status from any Home Assistant media player to Nuvo zone keypads using the `set_source_display` and `set_source_track` services. This works for non-NuVoNet sources only.

### Prerequisites

- A media source connected to one of the Nuvo's analog inputs (e.g., a HEOS Link, Chromecast Audio, or any streaming device with a corresponding HA media player entity)

- The source must be configured as non-NuVoNet (switch.[source]_nuvonet_source → off)

- The media player entity in HA should expose `media_artist`, `media_title`, `media_album_name`, `media_duration`, and `media_position` attributes

### Services

`nuvo_serial.set_source_display` — Sets up to 4 lines of text on all zone keypads tuned to the source.

```yaml
service: nuvo_serial.set_source_display
data:
  device_id: <nuvo_source_device_id>
  line1: "Artist Name"
  line2: "Track Title"
  line3: "Album Name"
  line4: ""
```

To find your Nuvo source device_id, create an automation in the UI, select the set_source_display service, choose your source from the device dropdown, then switch to YAML mode to copy the ID.


### Automation: Metadata Display + Track Status

This automation watches for track changes on a media player entity and pushes the metadata and playback status to the keypads. It clears the display when playback stops.

Replace media_player.your_player with your media player entity ID and <nuvo_source_device_id> with your Nuvo source device ID.

```yaml
alias: "Nuvo Keypad - Now Playing Metadata"
description: >-
  Pushes currently playing track metadata and playback status
  to Nuvo zone keypads. Clears display when playback stops.
mode: restart
trigger:
  - platform: state
    entity_id: media_player.your_player
    attribute: media_title
    id: track_change
  - platform: state
    entity_id: media_player.your_player
    to: idle
    id: stoppedalias: "Nuvo Keypad - Now Playing Metadata"
description: >-
  Pushes currently playing track metadata and playback status
  to Nuvo zone keypads. Clears display when playback stops.
mode: restart
trigger:
  - platform: state
    entity_id: media_player.your_player
    attribute: media_title
    id: track_change
  - platform: state
    entity_id: media_player.your_player
    to: playing
    id: resumed
  - platform: state
    entity_id: media_player.your_player
    to: idle
    id: stopped
  - platform: state
    entity_id: media_player.your_player
    to: "off"
    id: stopped
  - platform: state
    entity_id: media_player.your_player
    to: paused
    id: paused
action:
  - choose:
      - conditions:
          - condition: state
            entity_id: media_player.your_player
            state: playing
        sequence:
          - delay:
              milliseconds: 500
          - service: nuvo_serial.set_source_display
            data:
              device_id: <nuvo_source_device_id>
              line1: >-
                {{ state_attr('media_player.your_player', 'media_artist')
                   | default('', true) }}
              line2: >-
                {{ state_attr('media_player.your_player', 'media_title')
                   | default('', true) }}
              line3: >-
                {{ state_attr('media_player.your_player', 'media_album_name')
                   | default('', true) }}
              line4: ""
      - conditions:
          - condition: state
            entity_id: media_player.your_player
            state: paused
        sequence:
          - service: nuvo_serial.set_source_display
            data:
              device_id: <nuvo_source_device_id>
              line1: >-
                {{ state_attr('media_player.your_player', 'media_artist')
                   | default('', true) }}
              line2: >-
                {{ state_attr('media_player.your_player', 'media_title')
                   | default('', true) }}
              line3: >-
                {{ state_attr('media_player.your_player', 'media_album_name')
                   | default('', true) }}
              line4: "Paused"
    default:
      - delay:
          seconds: 5
      - condition: not
        conditions:
          - condition: state
            entity_id: media_player.your_player
            state: playing
      - service: nuvo_serial.set_source_display
        data:
          device_id: <nuvo_source_device_id>
          line1: ""
          line2: ""
          line3: ""
          line4: ""
```

**Key details:**

- mode: restart ensures rapid track skips always resolve to the latest track — each new trigger cancels the previous run.

- 500ms delay after a track change lets the media player attributes fully settle before reading them.

- Resume trigger (to: playing) ensures the display updates when unpausing — without it, resuming the same track wouldn't fire since media_title hasn't changed.

- Pause branch keeps the metadata visible and shows "Paused" on line 4.

- 5-second delay before clearing with a re-check handles media players (like Music Assistant with HEOS) that briefly transition through idle between tracks. The mode: restart cancels the pending clear if a new track starts within those 5 seconds.


### Automation: Transport Controls (Keypads → Media Player)

You can forward the keypad transport buttons (Play/Pause, Next, Prev) back to the media player for full bidirectional control. These buttons only fire when the zone is tuned to a non-NuVoNet source.

Add a trigger block per zone — repeat the three trigger entries (play_pause, next, prev) for each zone, updating device_id and entity_id:

```yaml
alias: "Nuvo Keypad - Transport Controls"
description: >-
  Forwards zone keypad Play/Pause, Next, and Prev button presses
  to a media player. Only fires on non-NuVoNet sources.
mode: single
trigger:
  # Repeat this group for each zone
  - platform: device
    device_id: <zone_device_id>
    domain: nuvo_serial
    type: keypad_play_pause
    entity_id: media_player.<zone>
    id: play_pause
  - platform: device
    device_id: <zone_device_id>
    domain: nuvo_serial
    type: keypad_next
    entity_id: media_player.<zone>
    id: next
  - platform: device
    device_id: <zone_device_id>
    domain: nuvo_serial
    type: keypad_prev
    entity_id: media_player.<zone>
    id: prev
action:
  - choose:
      - conditions:
          - condition: trigger
            id: play_pause
        sequence:
          - service: media_player.media_play_pause
            target:
              entity_id: media_player.your_player
      - conditions:
          - condition: trigger
            id: next
        sequence:
          - service: media_player.media_next_track
            target:
              entity_id: media_player.your_player
      - conditions:
          - condition: trigger
            id: prev
        sequence:
          - service: media_player.media_previous_track
            target:
              entity_id: media_player.your_player
```


**Notes**

- The `set_source_display` service will return an error if the selected source is configured as NuVoNet or if the text contains characters that cannot be encoded as Windows-1252.

- The keypad transport button triggers (`keypad_play_pause`, `keypad_next`, `keypad_prev`) only fire when the zone's selected source is non-NuVoNet.

- `set_source_track` drives the progress bar on the keypad OLED — the bar fills proportionally based on track_position / track_duration.
