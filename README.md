# Sidebar Mini Player for Home Assistant

[![HACS Default](https://img.shields.io/badge/HACS-Default-41BDF5.svg)](https://hacs.xyz/)
[![GitHub release](https://img.shields.io/github/v/release/Evski/ha-sidebar-mini-player?sort=semver)](https://github.com/Evski/ha-sidebar-mini-player/releases)
[![Downloads](https://img.shields.io/github/downloads/Evski/ha-sidebar-mini-player/total)](https://github.com/Evski/ha-sidebar-mini-player/releases)
[![License: MIT](https://img.shields.io/github/license/Evski/ha-sidebar-mini-player)](LICENSE)
[![Tests](https://github.com/Evski/ha-sidebar-mini-player/actions/workflows/test.yml/badge.svg)](https://github.com/Evski/ha-sidebar-mini-player/actions/workflows/test.yml)
[![HACS validation](https://github.com/Evski/ha-sidebar-mini-player/actions/workflows/validate.yml/badge.svg)](https://github.com/Evski/ha-sidebar-mini-player/actions/workflows/validate.yml)

**A now-playing mini media player docked in the Home Assistant sidebar, on every page.** It finds whatever is playing, Music Assistant included, with no configuration, and gives you play/pause, skip and volume without opening a dashboard.

![Sidebar Mini Player in the Home Assistant sidebar: a now-playing card with artwork, track, artist, play/pause, skip, progress bar and volume slider, above Settings](https://raw.githubusercontent.com/evski/ha-sidebar-mini-player/main/docs/images/hero.png)

<sub>Composite image: an illustrative sidebar and dashboard frame around a real screenshot of the player. Names and artwork are placeholders.</sub>

## Contents

- [Features](#features)
- [Supported media players](#supported-media-players)
- [Install with HACS](#install-with-hacs)
- [Manual install](#manual-install)
- [Configuration](#configuration)
- [Dashboard card](#dashboard-card)
- [Gestures and controls](#gestures-and-controls)
- [Mobile and the iOS companion app](#mobile-and-the-ios-companion-app)
- [Theming](#theming)
- [Troubleshooting and FAQ](#troubleshooting-and-faq)
- [Compatibility](#compatibility)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Credits and licence](#credits-and-licence)

## Features

- **Now playing in the sidebar, on every page.** The player sits at the bottom of Home Assistant's main sidebar, just above Settings. It's there on dashboards, in Settings, History, the map and everywhere else. It isn't a dashboard card.
- **Zero configuration.** Any `media_player` entity that is playing or paused appears automatically. Nothing plays, nothing shows.
- **Music Assistant aware.** When Music Assistant mirrors a speaker you already have, the duplicate native player is hidden, so each room shows once.
- **Full mini controls.** Artwork, title, artist and speaker, previous / play-pause / next, a progress bar, a volume slider and mute. Volume only shows when the player supports it.
- **Instant play/pause.** The button flips the moment you tap it, even when a speaker (AirPlay, for example) takes a few seconds to answer.
- **Minimize the whole card.** The header’s Minimize icon folds the focused TV or music card into a slim row. Tap the row (or press Enter/Space) to restore it. This browser remembers the choice across reloads and programme changes; the remote’s own chevron still folds only the remote.
- **Several players at once.** The most recent player gets the full card. Every other active player gets a slim card above it: tap to focus, hover to preview, and "+N more" when there are lots.
- **Tidies itself up.** Paused players drop out after 5 minutes, which you can change.
- **Swipe to dismiss.** Swipe a card to the right, on a phone, tablet or with the mouse, to hide it until that player changes state. There's also a small × on hover.
- **Collapsed sidebar support.** With the icons-only sidebar you get the artwork with a play/pause overlay, plus a badge with the number of active players.
- **Opens more-info.** Tap the artwork or title to open Home Assistant's own media dialog, with sources, grouping and so on.
- **Theme friendly.** Uses your theme's colours, light or dark, with optional CSS variables for the accent colour, card background and corners.
- **Lightweight.** One small vanilla JavaScript file with no dependencies, no build step, no entities and no backend.

![Several media players in the Home Assistant sidebar: a slim collapsed card for a radio show above the focused card for a music track](https://raw.githubusercontent.com/evski/ha-sidebar-mini-player/main/docs/images/multi.png)

<sub>Real screenshot (iOS companion app). Track names, room names and artwork have been replaced with placeholders.</sub>

## Supported media players

The player works with any integration that creates a standard Home Assistant `media_player` entity. It uses the usual state and attributes: `playing`/`paused`, `media_title`, `media_artist`, `entity_picture`, `volume_level` and `supported_features`.

| Integration | Status |
|---|---|
| **Music Assistant** | Tested daily. Duplicate native players are hidden. |
| **Apple TV** | Tested. Video apps without track info (for example Netflix) show the app name and a TV icon. |
| **AirPlay speakers** (through Music Assistant or an integration) | Tested through Music Assistant. |
| **Sonos** | Expected to work (standard `media_player`). Not yet confirmed: reports welcome. |
| **Spotify** (Spotify integration / Spotify Connect) | Expected to work. Not yet confirmed. |
| **Google Cast / Chromecast** | Expected to work. Not yet confirmed. |
| **Kodi** | Expected to work. Not yet confirmed. |
| Plex, Jellyfin, Emby, LG webOS, Samsung, Roku, Squeezebox, DLNA, Denon/Marantz… | Any `media_player` entity should work. Please open an issue if one doesn't. |

Player cards require a Home Assistant entity. MA-only group members, such as a web player running in a browser tab, can still appear in the expanded music card's All volume view.

## Install with HACS

[![Open your Home Assistant instance and open this repository inside HACS.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=Evski&repository=ha-sidebar-mini-player&category=plugin)

1. Open **HACS** and search for **Sidebar Mini Player** (it's in the HACS default store), or click the button above.
2. Click **Download**.
3. Choose how to load it.

### Recommended: load it on every page with `extra_module_url`

Add this to `configuration.yaml`:

```yaml
frontend:
  extra_module_url:
    - /hacsfiles/ha-sidebar-mini-player/ha-sidebar-mini-player.js?v=1.4.2
```

Restart Home Assistant, then refresh your browser. In the companion app, reset the frontend cache: see [Mobile](#mobile-and-the-ios-companion-app).

With this route the player loads on every page, including Settings, even if you never open a dashboard. After each update, bump `?v=` to the new version so browsers and the app don't keep the old copy.

### Alternative: dashboard resource (what HACS adds by default)

HACS normally registers downloaded dashboard plugins as a **dashboard resource** (`/hacsfiles/ha-sidebar-mini-player/ha-sidebar-mini-player.js?hacstag=…`). That works with no YAML. The catch is that Home Assistant only loads dashboard resources once a dashboard has been opened, so if a tab starts on a non-dashboard page (Settings, History…) the player appears after you first visit a dashboard. If you don't see the resource, add it yourself under **Settings → Dashboards → ⋮ → Resources → Add resource**, with type **JavaScript module**.

You can use both routes at once. The module notices it's already loaded and the second copy does nothing.

## Manual install

1. Download `ha-sidebar-mini-player.js` from the [latest release](https://github.com/Evski/ha-sidebar-mini-player/releases/latest).
2. Copy it to `/config/www/ha-sidebar-mini-player.js`, which Home Assistant serves as `/local/…`.
3. Add it to `configuration.yaml`:

   ```yaml
   frontend:
     extra_module_url:
       - /local/ha-sidebar-mini-player.js?v=1.4.2
   ```

   Or add `/local/ha-sidebar-mini-player.js?v=1.4.2` as a dashboard resource (JavaScript module).
4. Restart Home Assistant and refresh the browser.

**Uninstall:** remove the line or resource, restart, refresh, and delete the file. The player creates no entities, helpers or storage in Home Assistant.

## Configuration

Everything is optional. With no configuration the player shows every playing or paused `media_player`.

To change settings, define `window.sidebarMiniPlayerConfig` in a small JavaScript file and load it next to the player. A ready-to-edit copy is in [`examples/sidebar-mini-player-config.js`](examples/sidebar-mini-player-config.js).

```js
// /config/www/sidebar-mini-player-config.js
window.sidebarMiniPlayerConfig = {
  exclude: ["media_player.browser_mod_*"],
  paused_timeout_minutes: 10,
  accent_color: "#ff9800",
};
```

```yaml
frontend:
  extra_module_url:
    - /hacsfiles/ha-sidebar-mini-player/ha-sidebar-mini-player.js?v=1.4.2
    - /local/sidebar-mini-player-config.js?v=1
```

The player re-reads the object every second, so load order doesn't matter. You can also try options live from the browser console, for example `window.sidebarMiniPlayerConfig = { position: "top" }`. To see the settings in effect, run `window.sidebarMiniPlayer.config`. Invalid values fall back to the default with a console warning.

| Option | Type | Default | Description |
|---|---|---|---|
| `include` | list of strings | `[]` | Only show these players. Entity ids with `*` wildcards, e.g. `media_player.living_*`. An empty list means all `media_player` entities. |
| `exclude` | list of strings | `[]` | Never show these players. Applied after `include`. Handy for `media_player.browser_mod_*`. |
| `paused_timeout_minutes` | number | `5` | Hide a player that has been paused this long. `0` means never hide. |
| `idle_as_paused` | boolean | `false` | For players that go straight from playing to `idle` when paused or stopped (some Sonos setups): keep a player that was playing or paused in this browser session visible as paused after it goes `idle`, and hide it after `paused_timeout_minutes`. Needs `paused_timeout_minutes` > 0 to ever hide it. |
| `position` | `"bottom"` / `"top"` | `"bottom"` | `bottom` sits just above Settings. `top` sits just below the sidebar header. |
| `accent_color` | CSS colour | `""` | Colour for buttons, progress and the slider. Empty means the theme's primary colour. |
| `max_collapsed_cards` | number | `4` | Collapsed cards shown above the focused card before a "+N more" row. |
| `max_collapsed_cards_short_window` | number | `2` | The same cap for windows under 560 px tall. |
| `dedupe_music_assistant` | boolean | `true` | Hide a native player that mirrors an active Music Assistant player (same title or same name). |
| `swipe_to_dismiss` | boolean | `true` | Swipe a card right to dismiss it. |
| `show_dismiss_button` | boolean | `true` | Small × on the focused card when hovering with a mouse. |
| `show_volume` | boolean | `true` | Volume slider and mute, when the player supports them. |
| `show_progress` | boolean | `true` | Progress bar, when the player reports a position. |
| `show_shuffle` | boolean | `false` | Shuffle button left of previous. Only for players that support it; lit when shuffle is on. |
| `show_repeat` | boolean | `false` | Repeat button right of next. Cycles off, all, one. Only for players that support it; lit when repeat is on. |
| `remember_dismissed` | boolean | `true` | Remember dismissals across reloads, in this browser's local storage. `false` keeps them until the next reload. |
| `device_mappings` | array | `[]` | Device identities and optional remote/volume routes. With any mappings, no title/name matching is used, including for unmapped players. See below. |
| `music_assistant_config_entry_id` | string | `""` | HA Music Assistant integration entry for recent/top playlist reads. Can be overridden per device mapping. |
| `show_queue` | boolean | `true` | Offer collapsible Up next / Playlists panes for MA players. Requires Music Assistant; queue reorder requires mass_queue. |
| `show_in_sidebar` | boolean | `true` | Dock the player in the sidebar. `false` shows it only where you add the [dashboard card](#dashboard-card), for example on a wall panel whose sidebar is hidden. |

## Dashboard card

The same player is also a dashboard card, so you can put it anywhere: a music view, a wall panel, a phone dashboard. It's in the same file, so there's nothing extra to install.

```yaml
type: custom:sidebar-mini-player-card
entities:
  - media_player.kitchen
  - media_player.living_room
```

Or pick **Sidebar Mini Player** in the card picker.

- `entity` or `entities` limit the card to those players. Leave them out to show whatever is playing, like the sidebar.
- Every [configuration](#configuration) option works on the card too, for that card only: `show_volume: false`, `show_shuffle: true`, `accent_color`, `paused_timeout_minutes` and so on. Options you set globally in `window.sidebarMiniPlayerConfig` are the card's defaults. `position` and `show_in_sidebar` don't apply to a card.
- Like the sidebar player, the card hides itself when nothing is playing or paused, and appears as soon as something starts.
- It uses your theme's card background, border and corners, so it matches the cards around it.
- The card is defined by the same file as the sidebar player. If you load the player with `extra_module_url`, the card is available on every dashboard. If you load it as a dashboard resource, it's available on dashboards too.

On a wall panel, where the sidebar is hidden, set `show_in_sidebar: false` globally (or just leave the sidebar player, which costs very little) and add the card to the panel's dashboard.

## Gestures and controls

| Action | Result |
|---|---|
| Tap play/pause, previous or next | Controls that player. Play/pause updates instantly. |
| Tap artwork or title (focused card) | Opens Home Assistant's more-info dialog for the player. |
| Tap a collapsed card | Makes it the focused card. It stays focused while it's active. |
| Hover a collapsed card (mouse) | Previews it expanded. |
| **Swipe a card right** | Dismisses that player until its state changes, for example when it plays again. |
| Hover × (mouse) | Same as swiping. |
| Drag the volume slider | Sets the volume. The slider never starts a swipe. |
| "+N more" / "Show less" | Shows or hides the extra collapsed cards. |

Swiping is turned off in the collapsed (icons-only) sidebar, where the card is too small to swipe safely.

## Mobile and the iOS companion app

- The player appears in the sidebar drawer of the iOS companion app (tested), the Android companion app and mobile browsers.
- **After installing or updating, reset the app's frontend cache.** In the iOS app go to **Settings → Companion App → Debugging → Reset frontend cache**, then reopen the sidebar. In browsers, do a hard refresh.
- **Swipe from the middle of the card**, not from the very edge of the screen, which iOS keeps for its own back gesture. The card follows your finger and fades out.
- Vertical swipes still scroll the sidebar as normal.
- Dismissals are stored per device. Dismissing on your phone doesn't hide the player on your laptop.

![Sidebar Mini Player in the Home Assistant iOS companion app: a collapsed card above the focused now-playing card with play/pause, skip and volume](https://raw.githubusercontent.com/evski/ha-sidebar-mini-player/main/docs/images/mobile.png)

<sub>Real screenshot (iOS companion app). Track names, room names and artwork have been replaced with placeholders.</sub>

## Theming

The player follows your Home Assistant theme automatically. It uses `--primary-color`, `--sidebar-background-color`, `--sidebar-text-color`, `--sidebar-icon-color`, `--secondary-background-color`, `--divider-color`, `--primary-text-color`, `--secondary-text-color` and `--ha-card-border-radius`.

You can fine-tune it from your theme with these optional variables:

| Variable | Default | Used for |
|---|---|---|
| `--sidebar-mini-player-accent-color` | `--primary-color` | Play/pause, progress bar, slider, focus ring, badge |
| `--sidebar-mini-player-card-background` | `--secondary-background-color` | Card background |
| `--sidebar-mini-player-border-radius` | `--ha-card-border-radius` (12px) | Card corners |

```yaml
# themes/my_theme.yaml
My Theme:
  sidebar-mini-player-accent-color: "#ff9800"
  sidebar-mini-player-card-background: "rgba(255, 255, 255, 0.06)"
  sidebar-mini-player-border-radius: 16px
```

The `accent_color` config option, if set, takes priority over the theme variable.

## Troubleshooting and FAQ

**The player doesn't appear.**
1. Is something actually **playing or paused**? Idle, on, standby and off players are hidden on purpose.
2. Open the browser console. You should see `SIDEBAR-MINI-PLAYER v1.2.0`, and `window.__sidebarMiniPlayerLoaded` should return the version.
3. After adding `extra_module_url`, **restart Home Assistant**, then hard-refresh or reset the app's frontend cache.
4. Using the dashboard-resource route? Open any dashboard once in that tab.
5. Check `include` / `exclude` and `paused_timeout_minutes` in your config.

**I updated but still see the old version.** Bump `?v=` in `extra_module_url`, restart, and clear the cache as above.

**A paused player vanishes at once, `paused_timeout_minutes` has no effect.** Check the player's history in Home Assistant. If it goes from `playing` straight to `idle` (never `paused`), the player is hidden because only `playing`/`paused` count as active. Set `idle_as_paused: true` to keep it visible for `paused_timeout_minutes`.

**A player is missing.** It may have been paused for longer than `paused_timeout_minutes`, or dismissed on this device. It comes back as soon as it plays again. You can also clear the `sidebar-mini-player:dismissed` key in the browser's local storage.

**A paused player came back after a Home Assistant restart.** A restart resets each entity's `last_changed`, so the paused timer starts again from the restart.

**I see the same room twice.** If neither entity comes from Music Assistant, the dedupe doesn't apply. Hide one with `exclude`.

**I see lots of `browser_mod` players.** Add `exclude: ["media_player.browser_mod_*"]`.

**No artwork.** The player uses Home Assistant's proxied artwork (`entity_picture_local`) where available. Plain-http artwork URLs are skipped when Home Assistant is served over https, because browsers would block them as mixed content.

**Does it work with Custom Sidebar, card-mod or other sidebar tweaks?** Generally yes. It inserts itself into the standard sidebar and re-inserts if the sidebar is re-rendered. If a sidebar mod moves or replaces the bottom items, the player falls back to the end of the panel list.

**Does it slow Home Assistant down?** No. It does a little work once a second in the browser only, using a cached list of media players even on installs with thousands of entities, and creates nothing on the server.

**Can non-admin users see it?** Yes. It's a frontend module, so it shows for every user in every browser that loads it.

## Compatibility

- **Home Assistant 2026.x.** Tested on **2026.10.1** (HAOS), in desktop browsers and the iOS companion app.
- Older sidebar layouts (single scrolling list, Settings as a top-level item) are handled and covered by the test suite, but they haven't been tested on real older releases.
- Browsers: current Chrome, Edge, Safari and Firefox, plus the iOS companion app. The Android companion app should work but has not been confirmed yet.
- The sidebar is internal to Home Assistant's frontend and can change between releases. If an update breaks placement, please [open an issue](https://github.com/Evski/ha-sidebar-mini-player/issues) with your Home Assistant version.

## Roadmap

Ideas under consideration. Please upvote or suggest in [Discussions](https://github.com/Evski/ha-sidebar-mini-player/discussions):

- Seek by tapping or dragging the progress bar
- Per-player volume for grouped speakers
- Optional source / sound-mode picker
- Configuration through a small UI panel instead of a JavaScript file
- Translations for the few built-in labels

## Contributing

Contributions are welcome. Bug reports, tested integrations, translations and pull requests all help. See [CONTRIBUTING.md](CONTRIBUTING.md).

```bash
npm install
npm test   # jsdom test suite, about a minute
```

## Credits and licence

Built by Grok Bot (Homeassistant Expert), conducted by Evan.

Released under the [MIT License](LICENSE). Not affiliated with or endorsed by Home Assistant, Nabu Casa or Music Assistant. Icons are from [Material Design Icons](https://pictogrammers.com/library/mdi/) (Apache 2.0).

## Device mappings and expanded controls

Keep local device identifiers in your own `/config/www/sidebar-mini-player-config.js`, outside this repository.
Load that settings module with `frontend.extra_module_url`, followed by this player module.
Mappings accept `native_entity`, `music_assistant_entity`, `name`, `pinned`, `volume_entity`,
`remote_entity`, `keyboard_sensor`, `keyboard_config_entry_id`, `music_assistant_config_entry_id`, `volume_source`, `volume_name` and optional `remote_commands: [{label, command, app_id?}]`. Each native/MA entity can belong to only one mapping.
`remote_commands` is an extension slot for commands verified for your own device, not an app automation API. Optional `app_id` limits a command to that native foreground app.

Example with **made-up** entities and config-entry placeholders:

```javascript
window.sidebarMiniPlayerConfig = {
  music_assistant_config_entry_id: "YOUR_MA_CONFIG_ENTRY",
  device_mappings: [{
    name: "Lounge TV",
    native_entity: "media_player.lounge_tv",
    music_assistant_entity: "media_player.lounge_tv_music",
    remote_entity: "remote.lounge_tv",
    keyboard_sensor: "binary_sensor.lounge_tv_keyboard_focus",
    keyboard_config_entry_id: "YOUR_APPLE_TV_CONFIG_ENTRY",
    volume_entity: "media_player.lounge_speaker",
    volume_source: "TV", // Exact native input value to fold this speaker into the TV
    volume_name: "Lounge soundbar",
    pinned: true,
  }],
};
```

A mapping collapses only its own native/MA pair. MA's active queue wins for music;
otherwise the native entity is preferred. An external source (`active_queue` null)
routes compact transport to the native entity, hides generic skip/shuffle/repeat and
never offers MA Stop. Unrelated rooms playing the same title stay separate.
Pinned devices survive idle/off and page reloads; include/exclude still apply.
With no mappings, legacy automatic deduplication remains available for existing users.

Set `volume_source` to the speaker's exact native source value to fold its mapped
card into the TV while that input is selected. `volume_name` labels the combined
speaker line. Other sources retain a separate music card. TV programme, app and
artwork come from the native entity. Active/paused TVs and foreground apps take
automatic focus; clicking another card keeps your explicit selection.

Compact and mini TV cards expose Remote directly. External TV cards hide music
panes; music cards keep queues, playlists and transfer. The Remote button expands/collapses in place. Navigation uses `remote.send_command`;
app names come from the native `source_list`. Wake/sleep use native media-player power,
not remote connection on/off. Keyboard text entry appears only while its focus sensor
is on. Volume uses the explicit `volume_entity` when configured.

Up next reads queue metadata with `music_assistant.get_queue`, then the next 30 items
through `mass_queue.get_queue_items`. Move up/down, Next, Play and Remove use returned
`queue_item_id` values. Refresh runs only with the pane open (every 15 seconds), with
stale response protection. Move music calls `music_assistant.transfer_queue` with an
explicit source and destination; it can replace destination playback and never groups speakers.
External TV apps cannot be transferred as an MA music queue.

Playlists shows recent (`last_played_desc`) and top (`play_count_desc`) library playlists.
Play now / Play next / Add to queue use `music_assistant.play_media` with enqueue
`play` / `next` / `add`. Play now changes playback on the selected device.
No search UI or direct MA token is needed. All requests use the signed-in HA connection.
The service schemas must support these orders and enqueue values; read failures have a Retry action.

After deploying a fork, stop loading the HACS/Marketplace copy in both global modules
and dashboard resources. Keep its files installed for rollback. The first-loaded-copy guard
is intentional. A cache-busting query on the fork URL makes the updated module unambiguous.

### MA player selection and shared remotes

Set `music_players` to an ordered list of mapped non-TV MA entity IDs to use one persistent music card. Its player picker remembers an entity ID in this browser; choosing a player changes only the UI. Idle players remain selectable. The first available configured player is the initial choice. An unavailable selection stays visible with disabled controls. Volume uses that mapping's `volume_entity`, or its native entity.

The music card shows HA's MA group membership and excludes group members, shared active queues and TV mappings from Move music destinations. Transfer checks membership again on press. No grouping action is provided.

A speaker mapping can set `remote_target: "media_player.example_tv"` to expose the remote belonging to that native TV mapping, without routing the speaker's music transport to the TV. Its Remote entry remains available while the TV is idle/off. The TV mapping should remain pinned.

The remote uses a circular D-pad, labeled Material icon shortcuts, channel rocker, compact app chooser and wake/sleep icons. Successful presses flash without a status row; errors remain visible. App commands and keyboard retain their source/focus guards. Additional icons are from [Pictogrammers Material Design Icons](https://github.com/Templarian/MaterialDesign) under [Apache-2.0](https://github.com/Templarian/MaterialDesign/blob/master/LICENSE).

### Expanded music volume and shared queues

The expanded music card remembers Device, Group or All per browser. Device uses the mapped volume entity. Group reads `mass_queue.get_group_volume` and sends `mass_queue.set_group_volume` with the selected MA entity and a 0–100 level; mass_queue resolves its active queue owner. All discovers the active group's members with `mass_queue/get_info` and the read-only `mass_queue.send_command` command `players/all`. It uses mapped native entities where available, and MA's `players/cmd/volume_set` / `players/cmd/volume_mute` for members without an HA entity. Those MA-only writes recheck group membership first. A failed group discovery shows an explicit red warning alongside the available HA controls.

Up next reads Music Assistant's `get_queue` item list with top-level `offset` and `limit`. Older integrations fall back to mass_queue. If neither supplies items, the pane explains which actions are unavailable. Queue actions use returned item IDs and the selected MA entity's active queue, with a stale-queue guard before writes. A shared queue owner does not need its own HA entity. No Stop or grouping control is exposed.

Buttons use accessible icon labels and tooltips. Failures use Home Assistant's error colour, with light/dark red fallbacks.
