# Scene Presets More-Info

A custom Lovelace card for scene presets from [Hypfer/hass-scene_presets](https://github.com/Hypfer/hass-scene_presets), styled to match the
built-in light more-info dialog and applied only to the chosen light / light group / area.

Requires the Scene Presets integration to be installed.

## Install (HACS)

[![Open your Home Assistant instance and open this repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=fwump38&repository=scene-presets-more-info&category=plugin)

1. HACS → ⋮ → **Custom repositories** → add this repository, category **Dashboard**.
2. Install **Scene Presets More-Info**, then reload the browser (HACS adds the resource automatically).

## As a card
Configurable from the visual editor, or in YAML:

```yaml
type: custom:scene-presets-more-info-card
entity: light.living_room   # a light or light group; or use `area` instead
# area: living_room         # all lights in the area
categories: [Relax, Energize]  # optional; omit to show all
tabs: true                     # optional; one tab per category
```

## Modes
- **Static** – `apply_preset`
- **Shuffle / Smart** – `apply_preset` with `shuffle` / `smart_shuffle`
- **Dynamic** – `start_dynamic_scene` (loops at the chosen interval); active scenes are highlighted and can be stopped.

Light groups are expanded client-side to their member lights.
