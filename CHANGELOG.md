# Changelog

## 1.1.5 - 2026-12-21

- Rebuilt all three `.fbmod` files for the December 10, 2026 title update. Same edits as 1.1.4;
  no functional changes; EA did not change those render settings.

## 1.1.4 - 2026-11-20

- Rebuilt all three `.fbmod` files for the November 17, 2026 title update. The update did not
  change any of the four render-settings assets (`ebx_export\tu1117` byte-identical to tu1029),
  so the edits are identical to 1.1.3; no functional changes.

## 1.1.3 - 2026-10-29

- Rebuilt all three `.fbmod` files for the October 29, 2026 title update. The update did not
  change any of the four render-settings assets (`ebx_export\tu1029` byte-identical to tu1013),
  so the edits are identical to 1.1.2; no functional changes.

## 1.1.2 - 2026-10-13

- **Fix (60 FPS version):** Create-a-Player was still capped at 30 FPS on the Low graphics preset
  (`CreatePlayerRenderSettings` Low tier had been left at 30; only VeryLow was raised). All six
  presets are now 60.
- Rebuilt all three `.fbmod` files for the October 13, 2026 title update. The update did not
  change any of the four render-settings assets (same vanilla RenderFPS values and ignore flags).
  120 and 999 versions: same edits as 1.1.1.

## 1.1.1 - 2026-10-02

- Rebuilt all three `.fbmod` files from fresh game data for the October 1, 2026 title update.
  The RenderFPS values of the four render-settings assets are unchanged in the update (same
  vanilla values), so the edits are identical to 1.1.0; no functional changes.

## 1.1.0 - 2026-09-30

- Dynasty hub and Create-a-Player menus are now raised in every version
  (`CFMHubRenderSettings`, `CreatePlayerRenderSettings` RenderFPS). They load their own
  render settings (30 on Low/VeryLow, 60 above, ignoring the user frame-rate setting),
  so they stayed choppy with earlier versions.
- 120 and 999 versions also raise `FrontEndRenderSettings` (the second settings asset
  the main menu loads; 60 on every tier in vanilla).
- New `999FPSMenus.fbmod` — menus effectively uncapped.
- Gameplay, in-game cutscene and story-scene render settings are still untouched.

## 1.0.3 - 2026-09-26

- Rebuilt both `.fbmod` files against the September 26, 2026 title update from
  fresh game data. Same single edit (`FrontEnd3DRenderSettings` RenderFPS); no
  functional changes.

## 1.0.2 - 2026-09-10

- Rebuilt both `.fbmod` files against the September 10, 2026 title update from
  fresh game data, so the mod carries no stale asset data from the previous update.
  Same single edit (`FrontEnd3DRenderSettings` RenderFPS); no functional changes.

## 1.0.1 - 2026-09-03

- Rebuilt both `.fbmod` files against the September 3, 2026 title update. The
  front-end cap is unchanged in this update (`FrontEnd3DRenderSettings` RenderFPS is
  still 30 on VeryLow..Ultra, 60 on SuperUltra, and the front end still ignores the
  user frame-rate setting), so the fix is the same single edit — re-exported from
  fresh game data so the mod carries no stale asset data from Title Update 3.5.
- Added a 120 FPS icon (`icon_120.png`) for the 120 FPS version.
- No functional changes.

## 1.0 - 2026-08-28

- Initial release. Restores 60 FPS front-end/menus (Title Update 3.5 locked them
  to 30 FPS on all quality levels except SuperUltra). Single EBX value edit:
  `global/RenderSettings/FrontEnd3DRenderSettings` RenderFPS 30 → 60 on
  VeryLow/Low/Medium/High/Ultra. No gameplay or online changes.
- Also ships a 120 FPS version (`120FPSMenus.fbmod`) for high-refresh monitors —
  same edit with all tiers set to 120. Install one or the other, not both.
