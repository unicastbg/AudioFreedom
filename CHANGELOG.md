# Changelog

## 1.2.1

- Keep paused media sessions attached for the configured reverb decay in
  compatibility mode, instead of releasing the effect on the next playback check.
- Reuse the effect on quick resume. Calls and processing shutdown still release it immediately.
- The bundled driver remains 1.1.0.

## 1.2.0

- Added quick profile switching and last-used profile recall for each output.
- Reworked saving and the profile picker, with EQ previews and rename, move,
  duplicate, and delete actions in each profile's menu.
- Added custom names for output groups without changing device assignments.
- Migrated existing profiles without deleting them. The bundled driver remains 1.1.0.

## 1.1.0

- Preserved current DSP edits when the main activity is recreated on rotation;
  restoring an already-enabled service no longer forces its linked profile.
- Added visible stereo-routing bypass status for mono and multichannel streams.
- Added explicit consent for temporary system spatial-audio control, with restoration
  when routing/processing stops or the output changes, plus crash-recovery ownership.
- Added installed release notes from the app name in Settings > Updates, using the
  same dialog and highlights as the first-open popup.
- Added a dedicated profile manager with multi-select group moves, rename, duplicate
  and delete actions, plus group rename and removal without deleting profiles.
- Separated quick profile selection from management, with collapsible groups and
  existing-group selection when saving.
- Added per-band EQ bandwidth (Q 0.30-5.00), numeric entry and bandwidth reset.
- Updated EQ response graphs to include bandwidth and overlapping filters.
- Added Stereo routing: Normal, Swap L/R, Mono and Single output, plus balance.
- Preserved routing and bandwidth in profiles, A/B comparisons and undo snapshots.
- Includes a matching 1.1.0 driver; updating the module and rebooting is required.

## 1.0.0

- Fixed the Xperia LOS 24 processing suspension with an automatic media-session fallback
  and explicit disable-before-release cleanup. No matching driver reinstall is required.
- Added a short first-open update notice and release highlights in future update checks.
- Added network-access guidance when the updater cannot reach GitHub.

- Replaced long profile-button rows with a searchable, device-grouped profile browser in all themes.
- Added optional device groups when saving, per-output default selection, unsaved-edit
  confirmation, and complete assignment cleanup when deleting profiles.
- Added actual DSP stream rate, channel count, and internal float-format reporting with
  stale/idle handling. This is not a source bit-depth or Bluetooth codec claim.
- Added stable driver payload identities, same-version native update detection, and
  staged-module reboot status. The driver is versioned separately from the app.
- Validated positional front-left/right layouts before stereo spatial DSP, retained mono
  reverb, and made Detail Recovery transient detection consistent at quiet playback levels.

## 0.9.6 Beta

- Added optional Volume Leveler with Gentle, Balanced, and Night presets and explanatory descriptions.
- Added on-demand playback analysis: input/output RMS, crest factor, stereo correlation,
  near-full-scale samples, and a ten-band output spectrum. No audio is recorded or uploaded.
- Added route-specific A/B snapshots with explicit Store A/Store B controls and persistent comparisons.
- Fixed Store B layout and selecting identical snapshots.
- Added Settings > Appearance > Main page functions. All sections are shown by default;
  hiding an effect disables it while preserving its slider values. Profiles and assistant
  changes cannot re-enable hidden effects.
- Fixed the voice widget microphone so another command can be issued without closing the panel.
- Added Volume Leveler assistant commands and included leveling settings in profiles and undo.

Update both the companion app and universal driver module. Reboot after updating the driver.

## 0.9.3 Beta

- Added an Updates section to Settings with an explicit GitHub release check.
- Show the installed version and clear checking, up-to-date, available, and retry states.
- Open an available update on its verified GitHub release page; the app does not silently
  download or install packages.
- Compare semantic versions correctly across beta and stable release tags.

The universal audio-stack module is unchanged from version 0.9.0.

## 0.9.2 Beta

- Show the active speaker, wired, Bluetooth, USB, or HDMI route in the processing
  notification using a dedicated icon and route-specific accent color.
- Keep Android's required status-bar notification glyph monochrome while allowing the
  expanded notification to use its route accent where the system UI supports it.
- Avoid reposting the foreground notification when profiles or DSP settings change.
- Update the notification only for visible route, call-state, or display-preference changes.

The universal audio-stack module is unchanged from version 0.9.0.
