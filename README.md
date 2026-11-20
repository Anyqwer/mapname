<div align="center">

# CS2 & CS:GO Map Radar Dataset

**Calibrated Radar Overview Maps and Spatial Transformation Metadata for Counter-Strike 2 & CS:GO**

[![Maps](https://img.shields.io/badge/Maps-27_Total-0969da?style=flat-square)](maps)
[![Format](https://img.shields.io/badge/Format-Icons_%2B_Radars_%2B_JSON-2da44e?style=flat-square)](#)
[![Engine](https://img.shields.io/badge/Game-CS2_%2F_CS:GO-1f2328?style=flat-square)](#)
[![CDN](https://img.shields.io/badge/CDN-jsDelivr_Ready-ff5627?style=flat-square)](https://www.jsdelivr.com/)
[![License](https://img.shields.io/badge/License-MIT-6e40c9?style=flat-square)](LICENSE)

<br />

[Overview](#overview) &bull;
[Previews](#visual-previews) &bull;
[Catalog](#map-catalog--specifications) &bull;
[Coordinate Math](#coordinate-system--transformation-math) &bull;
[Code Samples](#integration--code-samples) &bull;
[CDN Usage](#cdn--direct-endpoints) &bull;
[Contributing](#adding-new-maps)

<br />

</div>

---

## Visual Previews

### Active Duty & Competitive Highlights

<table>
  <tr>
    <td align="center" width="25%">
      <a href="maps/de_dust2/">
        <img src="maps/de_dust2/radar.png" width="180" alt="de_dust2 radar preview" />
      </a><br />
      <b>Dust II</b><br />
      <code>de_dust2</code><br />
      <sub>1024 &times; 1024 &bull; Scale: 4.40</sub>
    </td>
    <td align="center" width="25%">
      <a href="maps/de_mirage/">
        <img src="maps/de_mirage/radar.png" width="180" alt="de_mirage radar preview" />
      </a><br />
      <b>Mirage</b><br />
      <code>de_mirage</code><br />
      <sub>1024 &times; 1024 &bull; Scale: 5.00</sub>
    </td>
    <td align="center" width="25%">
      <a href="maps/de_inferno/">
        <img src="maps/de_inferno/radar.png" width="180" alt="de_inferno radar preview" />
      </a><br />
      <b>Inferno</b><br />
      <code>de_inferno</code><br />
      <sub>1024 &times; 1024 &bull; Scale: 4.90</sub>
    </td>
    <td align="center" width="25%">
      <a href="maps/de_nuke/">
        <img src="maps/de_nuke/radar.png" width="180" alt="de_nuke radar preview" />
      </a><br />
      <b>Nuke</b><br />
      <code>de_nuke</code><br />
      <sub>1024 &times; 1024 &bull; Scale: 7.00</sub>
    </td>
  </tr>
</table>

<details>
<summary><b>Click to expand Community & High-Resolution (2048 &times; 2048) Previews</b></summary>
<br />

<table>
  <tr>
    <td align="center" width="25%">
      <a href="maps/de_boulder/">
        <img src="maps/de_boulder/radar.png" width="180" alt="de_boulder radar preview" />
      </a><br />
      <b>Boulder</b><br />
      <code>de_boulder</code><br />
      <sub>2048 &times; 2048 (HQ) &bull; Scale: 2.85</sub>
    </td>
    <td align="center" width="25%">
      <a href="maps/cs_shelter/">
        <img src="maps/cs_shelter/radar.png" width="180" alt="cs_shelter radar preview" />
      </a><br />
      <b>Shelter</b><br />
      <code>cs_shelter</code><br />
      <sub>2048 &times; 2048 (HQ) &bull; Scale: 3.31</sub>
    </td>
    <td align="center" width="25%">
      <a href="maps/cs_office/">
        <img src="maps/cs_office/radar.png" width="180" alt="cs_office radar preview" />
      </a><br />
      <b>Office</b><br />
      <code>cs_office</code><br />
      <sub>1024 &times; 1024 &bull; Scale: 4.10</sub>
    </td>
    <td align="center" width="25%">
      <a href="maps/de_ancient/">
        <img src="maps/de_ancient/radar.png" width="180" alt="de_ancient radar preview" />
      </a><br />
      <b>Ancient</b><br />
      <code>de_ancient</code><br />
      <sub>1024 &times; 1024 &bull; Scale: 5.00</sub>
    </td>
  </tr>
</table>

</details>

---

## Overview

This repository hosts map icons, normalized minimap radar textures and exact world-to-radar transformation configs for **27** Counter-Strike maps (official, Arms Race, Rush and community/operation maps).

| Asset | Count | Notes |
| :--- | :---: | :--- |
| `icon.png` | 27 | Map icon in every map folder (sourced from [cs2-map-icons](https://github.com/MurkyYT/cs2-map-icons)) |
| `radar.png` | 27 | Overview radar image |
| `data.json` | 27 | Calibration (`x`, `y`, `scale`, optional `value`) |

### Typical Use Cases
- **Real-Time Web Radars:** Client/server spectator dashboards streaming live match state.
- **2D Match Analysis:** Replay viewers, round timeline scrubbing, and grenade trajectory tracing.
- **Analytics & Heatmaps:** High-density kill, death, smoke, and position density plots.
- **Broadcast & Stream Overlays:** Custom OBS browser sources and HUD mini-maps.
- **Map Pickers & Veto UIs:** Use `icon.png` for lists, match cards and bots.

---

## Repository Structure

```text
mapname/
├── maps/
│   ├── de_dust2/
│   │   ├── data.json       # Origin offset and scaling parameters
│   │   ├── icon.png        # Map icon
│   │   └── radar.png       # Overview image (1024x1024)
│   ├── cs_shelter/
│   │   ├── data.json
│   │   ├── icon.png
│   │   └── radar.png       # High-definition overview (2048x2048)
│   └── ...                 # 27 maps total
├── .gitattributes
└── README.md
```

### Data Schema (`data.json`)

```json
{
  "x": -2476,
  "y": 3239,
  "scale": 4.4
}
```

| Field | Type | Description |
| :--- | :--- | :--- |
| `x` | `number` | In-game world X coordinate aligned with the radar image top-left boundary (`pos_x`). |
| `y` | `number` | In-game world Y coordinate aligned with the radar image top-left boundary (`pos_y`). |
| `scale` | `number` | Source engine overview scale (world units per radar pixel at 1024 px). |
| `value` | `number` | *(Optional)* Z threshold separating floors on multi-level maps. |

---

## Map Catalog & Specifications

The repository contains 27 maps. Click any map to open its assets.

| Map Identifier | Friendly Name | Game Mode | Native Resolution | Origin `(X, Y)` | Scale | Direct Assets |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| [`ar_baggage`](maps/ar_baggage/) | Baggage | Arms Race | 1024 &times; 1024 | `(-1316.00, 1288.00)` | `2.5391` | [Icon](maps/ar_baggage/icon.png) &bull; [Radar](maps/ar_baggage/radar.png) &bull; [JSON](maps/ar_baggage/data.json) |
| [`ar_shoots`](maps/ar_shoots/) | Shoots (Day) | Arms Race | 1024 &times; 1024 | `(-1368.00, 1952.00)` | `2.6875` | [Icon](maps/ar_shoots/icon.png) &bull; [Radar](maps/ar_shoots/radar.png) &bull; [JSON](maps/ar_shoots/data.json) |
| [`ar_shoots_night`](maps/ar_shoots_night/) | Shoots (Night) | Arms Race | 1024 &times; 1024 | `(-1368.00, 1952.00)` | `2.6875` | [Icon](maps/ar_shoots_night/icon.png) &bull; [Radar](maps/ar_shoots_night/radar.png) &bull; [JSON](maps/ar_shoots_night/data.json) |
| [`cs_agency`](maps/cs_agency/) | Agency | Hostage Rescue | 1024 &times; 1024 | `(-2597.74, 2079.37)` | `4.1817` | [Icon](maps/cs_agency/icon.png) &bull; [Radar](maps/cs_agency/radar.png) &bull; [JSON](maps/cs_agency/data.json) |
| [`cs_italy`](maps/cs_italy/) | Italy | Hostage Rescue | 1024 &times; 1024 | `(-2647.00, 2592.00)` | `4.6000` | [Icon](maps/cs_italy/icon.png) &bull; [Radar](maps/cs_italy/radar.png) &bull; [JSON](maps/cs_italy/data.json) |
| [`cs_office`](maps/cs_office/) | Office | Hostage Rescue | 1024 &times; 1024 | `(-1838.00, 1858.00)` | `4.1000` | [Icon](maps/cs_office/icon.png) &bull; [Radar](maps/cs_office/radar.png) &bull; [JSON](maps/cs_office/data.json) |
| [`cs_shelter`](maps/cs_shelter/) | Shelter | Hostage Rescue | 2048 &times; 2048 | `(-3448.77, 3805.32)` | `3.3119` | [Icon](maps/cs_shelter/icon.png) &bull; [Radar](maps/cs_shelter/radar.png) &bull; [JSON](maps/cs_shelter/data.json) |
| [`de_ancient`](maps/de_ancient/) | Ancient | Bomb Defusal | 1024 &times; 1024 | `(-2953.00, 2164.00)` | `5.0000` | [Icon](maps/de_ancient/icon.png) &bull; [Radar](maps/de_ancient/radar.png) &bull; [JSON](maps/de_ancient/data.json) |
| [`de_ancient_night`](maps/de_ancient_night/) | Ancient | Bomb Defusal | 1024 &times; 1024 | `(-2953.00, 2164.00)` | `5.0000` | [Icon](maps/de_ancient_night/icon.png) &bull; [Radar](maps/de_ancient_night/radar.png) &bull; [JSON](maps/de_ancient_night/data.json) |
| [`de_anubis`](maps/de_anubis/) | Anubis | Bomb Defusal | 1024 &times; 1024 | `(-2796.00, 3328.00)` | `5.2200` | [Icon](maps/de_anubis/icon.png) &bull; [Radar](maps/de_anubis/radar.png) &bull; [JSON](maps/de_anubis/data.json) |
| [`de_boulder`](maps/de_boulder/) | Boulder | Wingman / Defusal | 2048 &times; 2048 | `(-3273.49, 2930.22)` | `2.8491` | [Icon](maps/de_boulder/icon.png) &bull; [Radar](maps/de_boulder/radar.png) &bull; [JSON](maps/de_boulder/data.json) |
| [`de_cache`](maps/de_cache/) | Cache | Bomb Defusal | 1024 &times; 1024 | `(-2000.00, 3280.00)` | `5.5400` | [Icon](maps/de_cache/icon.png) &bull; [Radar](maps/de_cache/radar.png) &bull; [JSON](maps/de_cache/data.json) |
| [`de_cbble`](maps/de_cbble/) | Cobblestone | Bomb Defusal | 1024 &times; 1024 | `(-3615.00, 2712.00)` | `4.7248` | [Icon](maps/de_cbble/icon.png) &bull; [Radar](maps/de_cbble/radar.png) &bull; [JSON](maps/de_cbble/data.json) |
| [`de_debris`](maps/de_debris/) | Debris | Bomb Defusal | 2048 &times; 2048 | `(-3015.24, 2919.24)` | `1.9446` | [Icon](maps/de_debris/icon.png) &bull; [Radar](maps/de_debris/radar.png) &bull; [JSON](maps/de_debris/data.json) |
| [`de_dust`](maps/de_dust/) | Dust | Bomb Defusal | 1024 &times; 1024 | `(-2850.00, 4073.00)` | `6.0000` | [Icon](maps/de_dust/icon.png) &bull; [Radar](maps/de_dust/radar.png) &bull; [JSON](maps/de_dust/data.json) |
| [`de_dust2`](maps/de_dust2/) | Dust II | Bomb Defusal | 1024 &times; 1024 | `(-2476.00, 3239.00)` | `4.4000` | [Icon](maps/de_dust2/icon.png) &bull; [Radar](maps/de_dust2/radar.png) &bull; [JSON](maps/de_dust2/data.json) |
| [`de_eldorado`](maps/de_eldorado/) | Eldorado | Bomb Defusal | 2048 &times; 2048 | `(-3548.68, 2571.18)` | `2.0656` | [Icon](maps/de_eldorado/icon.png) &bull; [Radar](maps/de_eldorado/radar.png) &bull; [JSON](maps/de_eldorado/data.json) |
| [`de_fachwerk`](maps/de_fachwerk/) | Fachwerk | Bomb Defusal | 2048 &times; 2048 | `(-2311.08, 2874.62)` | `2.5538` | [Icon](maps/de_fachwerk/icon.png) &bull; [Radar](maps/de_fachwerk/radar.png) &bull; [JSON](maps/de_fachwerk/data.json) |
| [`de_inferno`](maps/de_inferno/) | Inferno | Bomb Defusal | 1024 &times; 1024 | `(-2087.00, 3870.00)` | `4.9000` | [Icon](maps/de_inferno/icon.png) &bull; [Radar](maps/de_inferno/radar.png) &bull; [JSON](maps/de_inferno/data.json) |
| [`de_mirage`](maps/de_mirage/) | Mirage | Bomb Defusal | 1024 &times; 1024 | `(-3230.00, 1713.00)` | `5.0000` | [Icon](maps/de_mirage/icon.png) &bull; [Radar](maps/de_mirage/radar.png) &bull; [JSON](maps/de_mirage/data.json) |
| [`de_nuke`](maps/de_nuke/) | Nuke | Bomb Defusal | 1024 &times; 1024 | `(-3453.00, 2887.00)` | `7.0000` | [Icon](maps/de_nuke/icon.png) &bull; [Radar](maps/de_nuke/radar.png) &bull; [JSON](maps/de_nuke/data.json) |
| [`de_overpass`](maps/de_overpass/) | Overpass | Bomb Defusal | 1024 &times; 1024 | `(-4831.00, 1781.00)` | `5.2000` | [Icon](maps/de_overpass/icon.png) &bull; [Radar](maps/de_overpass/radar.png) &bull; [JSON](maps/de_overpass/data.json) |
| [`de_palacio`](maps/de_palacio/) | Palacio | Bomb Defusal | 1024 &times; 1024 | `(-2443.31, 1896.15)` | `3.8676` | [Icon](maps/de_palacio/icon.png) &bull; [Radar](maps/de_palacio/radar.png) &bull; [JSON](maps/de_palacio/data.json) |
| [`de_poseidon`](maps/de_poseidon/) | Poseidon | Bomb Defusal | 1024 &times; 1024 | `(-1046.39, 1166.39)` | `3.0125` | [Icon](maps/de_poseidon/icon.png) &bull; [Radar](maps/de_poseidon/radar.png) &bull; [JSON](maps/de_poseidon/data.json) |
| [`de_train`](maps/de_train/) | Train | Bomb Defusal | 1024 &times; 1024 | `(-2308.00, 2078.00)` | `4.0821` | [Icon](maps/de_train/icon.png) &bull; [Radar](maps/de_train/radar.png) &bull; [JSON](maps/de_train/data.json) |
| [`de_vertigo`](maps/de_vertigo/) | Vertigo | Bomb Defusal | 1024 &times; 1024 | `(-3168.00, 1762.00)` | `4.0000` | [Icon](maps/de_vertigo/icon.png) &bull; [Radar](maps/de_vertigo/radar.png) &bull; [JSON](maps/de_vertigo/data.json) |
| [`rush_001`](maps/rush_001/) | Complex | Rush | 1024 &times; 1024 | `(1744.00, 7836.00)` | `2.4844` | [Icon](maps/rush_001/icon.png) &bull; [Radar](maps/rush_001/radar.png) &bull; [JSON](maps/rush_001/data.json) |

---
## Coordinate System & Transformation Math

### Spatial Projection Model

```text
               Source 2 World Coordinates (Hammer Units)
                           +Y (North)
                                ▲
                                │       • Entity (world_x, world_y)
                                │
                 ───────────────┼───────────────► +X (East)
                                │
                                │
                                
                                │  Transformation Matrix
                                ▼
               Radar Viewport Coordinates (Canvas / Screen)
        (0, 0) ────────────────────────────────► +U / +PixelX
           │   ┌───────────────────────────────┐
           │   │                               │
           │   │            • (px, py)         │
           │   │                               │
           ▼   └───────────────────────────────┘
       +V / +PixelY
```

### 1. Normalized Space ($u, v \in [0.0, 1.0]$)

To map any in-game position $(x_{\text{world}}, y_{\text{world}})$ onto a normalized $0.0 \dots 1.0$ coordinate plane:

$$u = \frac{x_{\text{world}} - x_{\text{origin}}}{\text{scale} \times 1024}$$

$$v = \frac{y_{\text{origin}} - y_{\text{world}}}{\text{scale} \times 1024}$$

> **Vertical Axis Inversion:**
> The Source engine uses an upward-positive $Y$-axis (North is $+Y$), whereas 2D graphics systems position the origin at the top-left with a downward-positive $Y$-axis (South is $+Y$). As a result, the vertical delta is computed as $(y_{\text{origin}} - y_{\text{world}})$.

### 2. Viewport Pixel Mapping

Given a radar container, image element, or HTML5 canvas with dimensions $W \times H$:

$$\text{pixel}_x = u \times W$$

$$\text{pixel}_y = v \times H$$

<details>
<summary><b>Multi-Floor Maps Note (e.g., Vertigo)</b></summary>
<br />

Certain maps contain vertical overlapping floors. For `de_vertigo`, `data.json` includes:

```json
{
  "x": -3168,
  "y": 1762,
  "scale": 4.0,
  "value": 11701
}
```

The `value` field specifies the $Z$ threshold (elevation cutoff). When an entity's $Z$ coordinate is above this threshold, it belongs to the upper floor; when below, it resides on the lower level. This can be used to switch radar layers or fade out players on alternate floors.

</details>

---

## Integration & Code Samples

<details open>
<summary><b>TypeScript / JavaScript (ES6 Module)</b></summary>
<br />

```typescript
export interface MapCalibration {
  x: number;
  y: number;
  scale: number;
  value?: number;
}

export interface Vector2 {
  x: number;
  y: number;
}

export interface RadarCoords {
  u: number; // 0.0 .. 1.0
  v: number; // 0.0 .. 1.0
}

/**
 * Converts 3D/2D world coordinates to normalized radar coordinates (0 to 1).
 */
export function worldToNormalizedRadar(
  worldPos: Vector2,
  mapData: MapCalibration
): RadarCoords {
  if (!worldPos || !mapData || mapData.scale === 0) {
    return { u: 0, v: 0 };
  }

  const u = (worldPos.x - mapData.x) / (mapData.scale * 1024);
  const v = (mapData.y - worldPos.y) / (mapData.scale * 1024);

  return { u, v };
}

/**
 * Converts world coordinates directly to canvas pixel positions.
 */
export function worldToRadarPixel(
  worldPos: Vector2,
  mapData: MapCalibration,
  canvasWidth: number,
  canvasHeight: number
): Vector2 {
  const { u, v } = worldToNormalizedRadar(worldPos, mapData);
  return {
    x: u * canvasWidth,
    y: v * canvasHeight,
  };
}
```

</details>

<details>
<summary><b>Python 3 (NumPy / Matplotlib / Pygame)</b></summary>
<br />

```python
import json
from dataclasses import dataclass
from typing import Tuple

@dataclass
class MapCalibration:
    x: float
    y: float
    scale: float
    value: float = 0.0

    @classmethod
    def from_file(cls, path: str) -> "MapCalibration":
        with open(path, "r", encoding="utf-8") as f:
            data = json.load(f)
        return cls(
            x=float(data["x"]),
            y=float(data["y"]),
            scale=float(data["scale"]),
            value=float(data.get("value", 0.0)),
        )

def world_to_radar(
    world_x: float,
    world_y: float,
    calib: MapCalibration,
    radar_width: int = 1024,
    radar_height: int = 1024,
) -> Tuple[float, float]:
    """Calculates radar pixel coordinates from world coordinates."""
    norm_u = (world_x - calib.x) / (calib.scale * 1024.0)
    norm_v = (calib.y - world_y) / (calib.scale * 1024.0)

    px = norm_u * radar_width
    py = norm_v * radar_height
    return px, py

# Example execution
if __name__ == "__main__":
    d2 = MapCalibration.from_file("maps/de_dust2/data.json")
    px, py = world_to_radar(-1400.0, 1600.0, d2)
    print(f"Radar Pixel: ({px:.2f}, {py:.2f})")
```

</details>

<details>
<summary><b>C++ / Dear ImGui</b></summary>
<br />

```cpp
#include <imgui.h>

struct MapCalibration {
    float x;
    float y;
    float scale;
    float value;
};

ImVec2 WorldToRadar(
    const MapCalibration& map,
    float worldX,
    float worldY,
    float radarWidth,
    float radarHeight
) {
    if (map.scale <= 0.0f) return ImVec2(0.0f, 0.0f);

    const float normU = (worldX - map.x) / (map.scale * 1024.0f);
    const float normV = (map.y - worldY) / (map.scale * 1024.0f);

    return ImVec2(normU * radarWidth, normV * radarHeight);
}
```

</details>

<details>
<summary><b>C# (.NET 8 / WPF / Unity)</b></summary>
<br />

```csharp
using System.Text.Json.Serialization;

public sealed record MapCalibration(
    [property: JsonPropertyName("x")] double X,
    [property: JsonPropertyName("y")] double Y,
    [property: JsonPropertyName("scale")] double Scale,
    [property: JsonPropertyName("value")] double? Value
);

public static class RadarProjection
{
    public static (double X, double Y) WorldToRadarPixel(
        MapCalibration calib,
        double worldX,
        double worldY,
        double targetWidth,
        double targetHeight)
    {
        double u = (worldX - calib.X) / (calib.Scale * 1024.0);
        double v = (calib.Y - worldY) / (calib.Scale * 1024.0);

        return (u * targetWidth, v * targetHeight);
    }
}
```

</details>

---


---

## CDN & Direct Endpoints

Assets can be fetched on demand without cloning the repository.

### jsDelivr CDN (Production Recommended)

```text
# Icon
https://cdn.jsdelivr.net/gh/Anyqwer/mapname@main/maps/{map_name}/icon.png

# Radar image
https://cdn.jsdelivr.net/gh/Anyqwer/mapname@main/maps/{map_name}/radar.png

# Metadata file
https://cdn.jsdelivr.net/gh/Anyqwer/mapname@main/maps/{map_name}/data.json
```

**Direct links (de_dust2):**
- Icon: `https://cdn.jsdelivr.net/gh/Anyqwer/mapname@main/maps/de_dust2/icon.png`
- Image: `https://cdn.jsdelivr.net/gh/Anyqwer/mapname@main/maps/de_dust2/radar.png`
- Metadata: `https://cdn.jsdelivr.net/gh/Anyqwer/mapname@main/maps/de_dust2/data.json`

### GitHub Raw Endpoint

```text
https://raw.githubusercontent.com/Anyqwer/mapname/main/maps/{map_name}/icon.png
https://raw.githubusercontent.com/Anyqwer/mapname/main/maps/{map_name}/radar.png
https://raw.githubusercontent.com/Anyqwer/mapname/main/maps/{map_name}/data.json
```

---

## Adding New Maps

1. **Get the assets** from [cs2-map-icons](https://github.com/MurkyYT/cs2-map-icons) (auto-updated from the CS2 depot) or extract them from `pak01_dir.vpk`:
   - icon: `images/<map>.png` &rarr; `icon.png`
   - radar: `images/radars/<map>_radar_*.png` &rarr; `radar.png`
   - calibration: `data/radar_info/<map>.txt` (read `pos_x`, `pos_y`, `scale`)
2. **Create the folder:**
   ```text
   maps/<map_name>/
   ├── data.json
   ├── icon.png
   └── radar.png
   ```
3. **Fill `data.json`:**
   ```json
   { "x": <pos_x>, "y": <pos_y>, "scale": <scale> }
   ```
   For multi-level maps add `"value"` = `AltitudeMax` of the `lower` vertical section.
4. **Verify precision** by checking that in-game landmarks match the projected coordinates.
5. **Update the catalog** table in this README.

---

## Legal Notice

This project is an open data and reference repository. Counter-Strike, CS:GO, Counter-Strike 2, and all related logos and assets are registered trademarks of **Valve Corporation**. All game assets and brand marks remain the property of Valve Corporation and their respective authors.
