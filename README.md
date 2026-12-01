# Cupertino Flat

A Home Assistant theme in Apple's flat, grouped style, like iOS Settings and Apple Home: solid cards on a grey page, Apple's system colours and the device's system font. Home Assistant's own controls keep their shapes and sizes and take Apple's colours, so nothing looks patched on and nothing jumps while a page loads.

![Tiles in light and dark mode](screenshots/tiles.png)

![Thermostat card in light and dark mode](screenshots/thermostat.png)

## What it changes

- **Surfaces:** a `#F2F2F7` page with white cards in light mode, and a black page with `#1C1C1E` cards in dark mode (iOS's grouped backgrounds). Cards, tiles and badges have no blur, border or shadow. Only the top bar is frosted glass.
- **Colours:** Apple's system colours, with their light and dark variants, for HA's primary colour, its named colours (`red`, `amber`, `teal` and the rest) and its newer colour ramps (buttons, links, banners). Neutral icons are systemGray.
- **Type:** the device's system font (SF Pro on Apple devices), with Apple Home's sizes for tiles (15px), room titles (20px semibold) and badges (13px).
- **Shapes and spacing:** 22px card and tile corners, 62px tile rows, 10px between tiles and 16px page gutters on phones.
- **Switches:** HA's own switches in iOS colours (green when on, grey when off, a white thumb).
- **Fields:** HA's filled fields with a lighter underline.

## Install

**HACS:** in HACS, add `https://github.com/diniscorreia/cupertino-flat` as a custom repository with the type **Theme**, then download Cupertino Flat.

**Manually:** copy `themes/cupertino_flat.yaml` to `/config/themes/`.

Your `configuration.yaml` needs the themes folder included:

```yaml
frontend:
  themes: !include_dir_merge_named themes
```

Then run **Reload themes** (`frontend.reload_themes`) and pick **Cupertino Flat** in your profile. It has light and dark modes and follows your device's setting.

## Optional: UIX

The theme works on its own. If [UIX](https://github.com/Lint-Free-Technology/uix) (UI eXtension, card-mod's successor) is installed, it also applies a few colour-only rules that no theme variable can reach:

- the grey track on tile sliders, the thermostat dial, HVAC mode buttons and dropdowns, on cards and in popups
- the badge label and value colours
- the room title chevron in light grey, 11px after the title as in Apple Home

These rules never change a size or shape, because UIX applies them a moment after Home Assistant draws the page. A size change would show as a jump.

## Tips

- **Sensor tiles are grey when active.** Home Assistant colours active tiles in domains without a state colour (sensors, selects, numbers) with `state-icon-color`, which this theme sets to systemGray. Where on and off need to look different, such as a running appliance, set the tile's own colour, e.g. `color: blue`.
- **Theme variables.** The theme defines a few variables of its own, which you can override per mode in a copy of the file:
  - `cupertino-switch-on-color`, `cupertino-switch-off-color`: switch tracks
  - `cupertino-toggle-track-color`: the grey track behind sliders, dials and dropdowns (UIX)
  - `cupertino-toggle-thumb-off-color`: the fill of a selected Off button (UIX)

## Limitations

Home Assistant hard-codes some sizes, so without UIX they stay as they are: tile icon size, badge padding, entity row padding, field corners and the space above header badges.

## Credits

Not affiliated with or endorsed by Apple. Colours and sizes are measured from iOS 26 and Apple Home.

## Licence

[MIT](LICENSE)
