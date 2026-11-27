<div align="center">

<img src="maps/de_dust2/icon.png" width="96" alt="CS2 Map Radar Dataset" />

# 🗺️ CS2 & CS:GO Map Radar Dataset

**Calibrated radar overviews, map icons and spatial metadata for Counter-Strike 2 & CS:GO — ready to drop into any radar, replay viewer or overlay.**

<br />

![Maps](https://img.shields.io/badge/Maps-27-0969da?style=for-the-badge)
![Multi-level](https://img.shields.io/badge/Multi--level-4-8250df?style=for-the-badge)
![Spawns & Sites](https://img.shields.io/badge/Spawns_%26_Sites-18-2da44e?style=for-the-badge)
![Game](https://img.shields.io/badge/Game-CS2_%2F_CS:GO-1f2328?style=for-the-badge)
![CDN](https://img.shields.io/badge/CDN-jsDelivr-ff5627?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-6e40c9?style=for-the-badge)

<br />

[**Features**](#-features) ·
[**Previews**](#-previews) ·
[**Quick start**](#-quick-start) ·
[**Data schema**](#-data-schema) ·
[**Catalog**](#-map-catalog) ·
[**Math**](#-coordinate-math) ·
[**Code**](#-code-samples) ·
[**CDN**](#-cdn--direct-links) ·
[**Contributing**](#-adding-a-new-map)

</div>

---

## ✨ Features

| | |
| :--- | :--- |
| 🖼️ **Icon + radar per map** | `icon.png` for pickers and cards, `radar.png` for overlays — 1024² or 2048² |
| 📐 **Exact calibration** | World origin and scale for pixel-perfect world → radar projection |
| 🏢 **Multi-level maps** | `radar_lower.png` plus `verticalsections` altitude ranges (Nuke, Vertigo, Train, Baggage) |
| 📍 **Spawns & bombsites** | CT/T spawns and A/B sites as normalized radar coordinates |
| 🔄 **View parameters** | `rotate` and `zoom` from the original overview files |
| 🌍 **CDN ready** | Every asset available through jsDelivr without cloning |

**Typical use cases:** real-time web radars · 2D replay viewers · heatmaps and analytics · OBS / stream overlays · map-veto UIs and bots.

---

## 🖼️ Previews

<table>
  <tr>
    <td align="center" width="25%">
      <a href="maps/de_dust2/"><img src="maps/de_dust2/radar.png" width="200" alt="de_dust2" /></a><br />
      <b>Dust II</b><br /><code>de_dust2</code>
    </td>
    <td align="center" width="25%">
      <a href="maps/de_mirage/"><img src="maps/de_mirage/radar.png" width="200" alt="de_mirage" /></a><br />
      <b>Mirage</b><br /><code>de_mirage</code>
    </td>
    <td align="center" width="25%">
      <a href="maps/de_inferno/"><img src="maps/de_inferno/radar.png" width="200" alt="de_inferno" /></a><br />
      <b>Inferno</b><br /><code>de_inferno</code>
    </td>
    <td align="center" width="25%">
      <a href="maps/de_nuke/"><img src="maps/de_nuke/radar.png" width="200" alt="de_nuke" /></a><br />
      <b>Nuke</b><br /><code>de_nuke</code>
    </td>
  </tr>
  <tr>
    <td align="center" width="25%">
      <a href="maps/de_ancient/"><img src="maps/de_ancient/radar.png" width="200" alt="de_ancient" /></a><br />
      <b>Ancient</b><br /><code>de_ancient</code>
    </td>
    <td align="center" width="25%">
      <a href="maps/de_anubis/"><img src="maps/de_anubis/radar.png" width="200" alt="de_anubis" /></a><br />
      <b>Anubis</b><br /><code>de_anubis</code>
    </td>
    <td align="center" width="25%">
      <a href="maps/de_overpass/"><img src="maps/de_overpass/radar.png" width="200" alt="de_overpass" /></a><br />
      <b>Overpass</b><br /><code>de_overpass</code>
    </td>
    <td align="center" width="25%">
      <a href="maps/de_vertigo/"><img src="maps/de_vertigo/radar.png" width="200" alt="de_vertigo" /></a><br />
      <b>Vertigo</b><br /><code>de_vertigo</code>
    </td>
  </tr>
</table>

> Every map has a folder with `icon.png`, `radar.png`, `data.json` and, for multi-level maps, `radar_lower.png`. See the [full catalog](#-map-catalog).

---

## 🚀 Quick start

```bash
git clone https://github.com/Anyqwer/mapname.git
```

Or fetch a single map directly:

```text
https://cdn.jsdelivr.net/gh/Anyqwer/mapname@main/maps/de_dust2/radar.png
https://cdn.jsdelivr.net/gh/Anyqwer/mapname@main/maps/de_dust2/data.json
```

Project a world position onto the radar:

```js
const { x, y, scale } = await (await fetch(".../maps/de_dust2/data.json")).json();

const u = (worldX - x) / (scale * 1024);   // 0..1 from the left
const v = (y - worldY) / (scale * 1024);   // 0..1 from the top
```

---

## 📦 Repository structure

```text
mapname/
├── maps/
│   ├── de_dust2/
│   │   ├── data.json          # calibration + metadata
│   │   ├── icon.png           # map icon
│   │   └── radar.png          # radar overview
│   ├── de_nuke/
│   │   ├── data.json
│   │   ├── icon.png
│   │   ├── radar.png          # upper level
│   │   └── radar_lower.png    # lower level (multi-level maps only)
│   └── ...                    # 27 maps in total
├── tools/
│   └── extend_data.py         # extends data.json from overview files
├── .gitattributes
└── README.md
```

---

## 🧾 Data schema

`maps/<map>/data.json` — example for `de_nuke`:

```json
{
  "display_name": "Nuke",
  "x": -3453,
  "y": 2887,
  "scale": 7,
  "spawns": {
    "ct": { "x": 0.82, "y": 0.45 },
    "t":  { "x": 0.19, "y": 0.54 }
  },
  "bombsites": {
    "a": { "x": 0.58, "y": 0.48 },
    "b": { "x": 0.58, "y": 0.58 }
  },
  "verticalsections": {
    "default": { "altitude_max": 10000, "altitude_min": -495 },
    "lower":   { "altitude_max": -495,  "altitude_min": -10000 }
  }
}
```

| Field | Type | Always present | Description |
| :--- | :--- | :---: | :--- |
| `x` | `number` | ✅ | World X of the radar's top-left corner (`pos_x`). |
| `y` | `number` | ✅ | World Y of the radar's top-left corner (`pos_y`). |
| `scale` | `number` | ✅ | World units per radar pixel on a 1024 px radar. |
| `display_name` | `string` | ✅ | Human-readable map name. |
| `value` | `number` | — | Legacy Z threshold between floors (kept for compatibility). |
| `rotate` | `number` | — | Overview rotation flag from the original file. |
| `zoom` | `number` | — | Overview zoom factor from the original file. |
| `spawns.ct` / `spawns.t` | `{x, y}` | — | Spawn positions, normalized `0..1` over the radar image. |
| `bombsites.a` / `bombsites.b` | `{x, y}` | — | Bombsite positions, normalized `0..1` over the radar image. |
| `verticalsections.<name>` | `{altitude_max, altitude_min}` | — | Z range shown by each radar level (`default`, `lower`). |

> [!NOTE]
> Spawn and bombsite coordinates are already normalized: multiply by the radar width/height to get pixels. They are **not** world coordinates.

---

## 📚 Map catalog

27 maps. Click an ID to open its folder.

| Map ID | Name | Mode | Radar | Origin `x, y` | Scale | Lower level | Spawns & sites | Assets |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| [`ar_baggage`](maps/ar_baggage/) | Baggage | Arms Race | 1024² | `-1316, 1288` | `2.5391` | ✅ | ✅ | [icon](maps/ar_baggage/icon.png) · [radar](maps/ar_baggage/radar.png) · [lower](maps/ar_baggage/radar_lower.png) · [json](maps/ar_baggage/data.json) |
| [`ar_shoots`](maps/ar_shoots/) | Shoots (Day) | Arms Race | 1024² | `-1368, 1952` | `2.6875` | — | ✅ | [icon](maps/ar_shoots/icon.png) · [radar](maps/ar_shoots/radar.png) · [json](maps/ar_shoots/data.json) |
| [`ar_shoots_night`](maps/ar_shoots_night/) | Shoots (Night) | Arms Race | 1024² | `-1368, 1952` | `2.6875` | — | ✅ | [icon](maps/ar_shoots_night/icon.png) · [radar](maps/ar_shoots_night/radar.png) · [json](maps/ar_shoots_night/data.json) |
| [`cs_agency`](maps/cs_agency/) | Agency | Hostage | 1024² | `-2597.74, 2079.37` | `4.1817` | — | — | [icon](maps/cs_agency/icon.png) · [radar](maps/cs_agency/radar.png) · [json](maps/cs_agency/data.json) |
| [`cs_italy`](maps/cs_italy/) | Italy | Hostage | 1024² | `-2647, 2592` | `4.6000` | — | ✅ | [icon](maps/cs_italy/icon.png) · [radar](maps/cs_italy/radar.png) · [json](maps/cs_italy/data.json) |
| [`cs_office`](maps/cs_office/) | Office | Hostage | 1024² | `-1838, 1858` | `4.1000` | — | ✅ | [icon](maps/cs_office/icon.png) · [radar](maps/cs_office/radar.png) · [json](maps/cs_office/data.json) |
| [`cs_shelter`](maps/cs_shelter/) | Shelter | Hostage | 2048² | `-3448.77, 3805.32` | `3.3119` | — | — | [icon](maps/cs_shelter/icon.png) · [radar](maps/cs_shelter/radar.png) · [json](maps/cs_shelter/data.json) |
| [`de_ancient`](maps/de_ancient/) | Ancient | Defusal | 1024² | `-2953, 2164` | `5.0000` | — | ✅ | [icon](maps/de_ancient/icon.png) · [radar](maps/de_ancient/radar.png) · [json](maps/de_ancient/data.json) |
| [`de_ancient_night`](maps/de_ancient_night/) | Ancient (Night) | Defusal | 1024² | `-2953, 2164` | `5.0000` | — | ✅ | [icon](maps/de_ancient_night/icon.png) · [radar](maps/de_ancient_night/radar.png) · [json](maps/de_ancient_night/data.json) |
| [`de_anubis`](maps/de_anubis/) | Anubis | Defusal | 1024² | `-2796, 3328` | `5.2200` | — | ✅ | [icon](maps/de_anubis/icon.png) · [radar](maps/de_anubis/radar.png) · [json](maps/de_anubis/data.json) |
| [`de_boulder`](maps/de_boulder/) | Boulder | Wingman / Defusal | 2048² | `-3273.49, 2930.22` | `2.8491` | — | — | [icon](maps/de_boulder/icon.png) · [radar](maps/de_boulder/radar.png) · [json](maps/de_boulder/data.json) |
| [`de_cache`](maps/de_cache/) | Cache | Defusal | 1024² | `-2000, 3280` | `5.5400` | — | ✅ | [icon](maps/de_cache/icon.png) · [radar](maps/de_cache/radar.png) · [json](maps/de_cache/data.json) |
| [`de_cbble`](maps/de_cbble/) | Cobblestone | Defusal | 1024² | `-3615, 2712` | `4.7248` | — | ✅ | [icon](maps/de_cbble/icon.png) · [radar](maps/de_cbble/radar.png) · [json](maps/de_cbble/data.json) |
| [`de_debris`](maps/de_debris/) | Debris | Defusal | 2048² | `-3015.24, 2919.24` | `1.9446` | — | — | [icon](maps/de_debris/icon.png) · [radar](maps/de_debris/radar.png) · [json](maps/de_debris/data.json) |
| [`de_dust`](maps/de_dust/) | Dust | Defusal | 1024² | `-2850, 4073` | `6.0000` | — | ✅ | [icon](maps/de_dust/icon.png) · [radar](maps/de_dust/radar.png) · [json](maps/de_dust/data.json) |
| [`de_dust2`](maps/de_dust2/) | Dust II | Defusal | 1024² | `-2476, 3239` | `4.4000` | — | ✅ | [icon](maps/de_dust2/icon.png) · [radar](maps/de_dust2/radar.png) · [json](maps/de_dust2/data.json) |
| [`de_eldorado`](maps/de_eldorado/) | El Dorado | Defusal | 2048² | `-3548.68, 2571.18` | `2.0656` | — | — | [icon](maps/de_eldorado/icon.png) · [radar](maps/de_eldorado/radar.png) · [json](maps/de_eldorado/data.json) |
| [`de_fachwerk`](maps/de_fachwerk/) | Fachwerk | Defusal | 2048² | `-2311.08, 2874.62` | `2.5538` | — | — | [icon](maps/de_fachwerk/icon.png) · [radar](maps/de_fachwerk/radar.png) · [json](maps/de_fachwerk/data.json) |
| [`de_inferno`](maps/de_inferno/) | Inferno | Defusal | 1024² | `-2087, 3870` | `4.9000` | — | ✅ | [icon](maps/de_inferno/icon.png) · [radar](maps/de_inferno/radar.png) · [json](maps/de_inferno/data.json) |
| [`de_mirage`](maps/de_mirage/) | Mirage | Defusal | 1024² | `-3230, 1713` | `5.0000` | — | ✅ | [icon](maps/de_mirage/icon.png) · [radar](maps/de_mirage/radar.png) · [json](maps/de_mirage/data.json) |
| [`de_nuke`](maps/de_nuke/) | Nuke | Defusal | 1024² | `-3453, 2887` | `7.0000` | ✅ | ✅ | [icon](maps/de_nuke/icon.png) · [radar](maps/de_nuke/radar.png) · [lower](maps/de_nuke/radar_lower.png) · [json](maps/de_nuke/data.json) |
| [`de_overpass`](maps/de_overpass/) | Overpass | Defusal | 1024² | `-4831, 1781` | `5.2000` | — | ✅ | [icon](maps/de_overpass/icon.png) · [radar](maps/de_overpass/radar.png) · [json](maps/de_overpass/data.json) |
| [`de_palacio`](maps/de_palacio/) | Palacio | Defusal | 1024² | `-2443.31, 1896.15` | `3.8676` | — | — | [icon](maps/de_palacio/icon.png) · [radar](maps/de_palacio/radar.png) · [json](maps/de_palacio/data.json) |
| [`de_poseidon`](maps/de_poseidon/) | Poseidon | Defusal | 1024² | `-1046.39, 1166.39` | `3.0125` | — | — | [icon](maps/de_poseidon/icon.png) · [radar](maps/de_poseidon/radar.png) · [json](maps/de_poseidon/data.json) |
| [`de_train`](maps/de_train/) | Train | Defusal | 1024² | `-2308, 2078` | `4.0821` | ✅ | ✅ | [icon](maps/de_train/icon.png) · [radar](maps/de_train/radar.png) · [lower](maps/de_train/radar_lower.png) · [json](maps/de_train/data.json) |
| [`de_vertigo`](maps/de_vertigo/) | Vertigo | Defusal | 1024² | `-3168, 1762` | `4.0000` | ✅ | ✅ | [icon](maps/de_vertigo/icon.png) · [radar](maps/de_vertigo/radar.png) · [lower](maps/de_vertigo/radar_lower.png) · [json](maps/de_vertigo/data.json) |
| [`rush_001`](maps/rush_001/) | Complex | Rush | 1024² | `1744, 7836` | `2.4844` | — | — | [icon](maps/rush_001/icon.png) · [radar](maps/rush_001/radar.png) · [json](maps/rush_001/data.json) |

---

## 📐 Coordinate math

```text
        World (Hammer units)                     Radar image (pixels)

               +Y ▲                          (0,0) ───────────────► +px
                  │    • entity                 │  ┌─────────────┐
      ────────────┼────────────► +X             │  │      •      │
                  │                             ▼  └─────────────┘
                                               +py
```

**Normalized space** — $u, v \in [0, 1]$:

$$u = \frac{x_{\text{world}} - x_{\text{origin}}}{\text{scale} \times 1024}$$

$$v = \frac{y_{\text{origin}} - y_{\text{world}}}{\text{scale} \times 1024}$$

**Pixels** — for a radar drawn at $W \times H$:

$$\text{pixel}_x = u \times W \qquad \text{pixel}_y = v \times H$$

> [!TIP]
> Source uses an upward-positive Y axis while images grow downward, so the vertical delta is `y_origin - y_world`.

### 🏢 Multi-level maps

`de_nuke`, `de_vertigo`, `de_train` and `ar_baggage` ship a second radar, `radar_lower.png`. Both images share the same `x`, `y` and `scale`; pick the layer from the entity's Z coordinate using `verticalsections`:

```js
function pickLayer(sections, z) {
  for (const [name, s] of Object.entries(sections ?? {})) {
    if (z >= s.altitude_min && z < s.altitude_max) return name; // "default" | "lower"
  }
  return "default";
}
```

| Map | Lower layer when Z is below |
| :--- | :---: |
| `de_nuke` | `-495` |
| `de_vertigo` | `11700` |

---

## 💻 Code samples

<details open>
<summary><b>TypeScript / JavaScript</b></summary>
<br />

```typescript
export interface Point { x: number; y: number }

export interface MapData {
  display_name: string;
  x: number;
  y: number;
  scale: number;
  rotate?: number;
  zoom?: number;
  spawns?: { ct: Point; t: Point };
  bombsites?: { a: Point; b: Point };
  verticalsections?: Record<string, { altitude_max: number; altitude_min: number }>;
}

/** World position -> normalized radar coordinates (0..1). */
export function worldToRadar(p: Point, m: MapData): Point {
  const size = m.scale * 1024;
  return { x: (p.x - m.x) / size, y: (m.y - p.y) / size };
}

/** World position -> pixel position on a W x H radar. */
export function worldToPixel(p: Point, m: MapData, w: number, h: number): Point {
  const n = worldToRadar(p, m);
  return { x: n.x * w, y: n.y * h };
}
```

</details>

<details>
<summary><b>Python 3</b></summary>
<br />

```python
import json

def load(map_name: str) -> dict:
    with open(f"maps/{map_name}/data.json", encoding="utf-8") as f:
        return json.load(f)

def world_to_radar(wx: float, wy: float, m: dict, w: int = 1024, h: int = 1024):
    size = m["scale"] * 1024.0
    return (wx - m["x"]) / size * w, (m["y"] - wy) / size * h

if __name__ == "__main__":
    d2 = load("de_dust2")
    print(world_to_radar(-1400.0, 1600.0, d2))
    print("CT spawn (normalized):", d2["spawns"]["ct"])
```

</details>

<details>
<summary><b>C++ / Dear ImGui</b></summary>
<br />

```cpp
#include <imgui.h>

struct MapData { float x, y, scale; };

ImVec2 WorldToRadar(const MapData& m, float wx, float wy, float w, float h) {
    if (m.scale <= 0.0f) return ImVec2(0.0f, 0.0f);
    const float size = m.scale * 1024.0f;
    return ImVec2((wx - m.x) / size * w, (m.y - wy) / size * h);
}
```

</details>

<details>
<summary><b>C# (.NET / Unity)</b></summary>
<br />

```csharp
using System.Text.Json.Serialization;

public sealed record MapData(
    [property: JsonPropertyName("x")] double X,
    [property: JsonPropertyName("y")] double Y,
    [property: JsonPropertyName("scale")] double Scale);

public static class Radar
{
    public static (double X, double Y) WorldToPixel(MapData m, double wx, double wy, double w, double h)
    {
        double size = m.Scale * 1024.0;
        return ((wx - m.X) / size * w, (m.Y - wy) / size * h);
    }
}
```

</details>

---

## 🌍 CDN & direct links

### jsDelivr (recommended)

```text
https://cdn.jsdelivr.net/gh/Anyqwer/mapname@main/maps/{map}/icon.png
https://cdn.jsdelivr.net/gh/Anyqwer/mapname@main/maps/{map}/radar.png
https://cdn.jsdelivr.net/gh/Anyqwer/mapname@main/maps/{map}/radar_lower.png   # multi-level maps only
https://cdn.jsdelivr.net/gh/Anyqwer/mapname@main/maps/{map}/data.json
```

### GitHub Raw

```text
https://raw.githubusercontent.com/Anyqwer/mapname/main/maps/{map}/data.json
```

---

## ➕ Adding a new map

1. **Extract assets** from the game files (`pak01_dir.vpk`): the map icon, the radar overview and the `overview` description file.
2. **Create the folder:**
   ```text
   maps/<map_name>/
   ├── data.json
   ├── icon.png
   ├── radar.png
   └── radar_lower.png   # optional, multi-level maps
   ```
3. **Fill `data.json`** with `x` = `pos_x`, `y` = `pos_y`, `scale`, plus optional fields:
   ```json
   { "display_name": "Map", "x": -2476, "y": 3239, "scale": 4.4 }
   ```
   Spawns and bombsites come from `CTSpawn_*`, `TSpawn_*` and `bombA_*`/`bombB_*`; levels come from the `verticalsections` block.
4. **Verify** that in-game landmarks line up with the projected coordinates.
5. **Update the catalog** table above.

---

## ⚖️ Legal notice

This is an open data and reference repository. Counter-Strike, CS:GO, Counter-Strike 2 and all related logos and assets are trademarks of **Valve Corporation**. All game assets and brand marks remain the property of Valve Corporation and their respective authors.
