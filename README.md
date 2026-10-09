<div align="center">

# 🎯 CS2 & CS:GO Map Radar Dataset

**High-resolution radar overview maps and precise spatial calibration metadata for Counter-Strike 2 & Counter-Strike: Global Offensive.**

[![GitHub repo size](https://img.shields.io/github/repo-size/Anyqwer/mapname?style=for-the-badge&logo=github&color=blue)](https://github.com/Anyqwer/mapname)
[![Maps Count](https://img.shields.io/badge/Maps-20%20Available-orange?style=for-the-badge&logo=counter-strike)](https://github.com/Anyqwer/mapname/tree/main/maps)
[![Format](https://img.shields.io/badge/Format-PNG%20%2B%20JSON-success?style=for-the-badge)](https://github.com/Anyqwer/mapname)
[![CDN Ready](https://img.shields.io/badge/CDN-jsDelivr%20Ready-ff5627?style=for-the-badge&logo=jsdelivr)](https://www.jsdelivr.com/)
[![License](https://img.shields.io/badge/License-MIT-purple?style=for-the-badge)](LICENSE)

[**Explore Maps**](#-supported-maps-catalog) • [**Coordinate System**](#-coordinate-transformation-math) • [**Code Examples**](#-integration--code-examples) • [**CDN Usage**](#-cdn--direct-url-access) • [**Adding Maps**](#-how-to-add-new-maps)

---

</div>

## 📖 Overview

This repository provides clean, production-ready **radar overview textures** (`radar.png`) alongside exact **coordinate calibration data** (`data.json`) for Counter-Strike 2 and CS:GO maps.

Whether you are building:
- 🌐 **Web Radars** & Live spectator mini-maps
- 📊 **Match Analytics & Heatmap Visualizers**
- 🎥 **Stream HUD Overlays** (OBS / Browser Source)
- 🎮 **2D Replay Viewers & Demo Parsers**
- 🤖 **Discord Bots & Community Tools**

This repository serves as a lightweight, drop-in asset hub and static CDN.

---

## 📁 Repository Structure

Each map resides inside its own folder in `maps/`, identified by the official in-game map name:

```text
mapname/
├── maps/
│   ├── cs_agency/
│   │   ├── data.json     # World origin offset and scale factor
│   │   └── radar.png     # Overhead radar image (1024x1024)
│   ├── cs_office/
│   │   ├── data.json
│   │   └── radar.png
│   ├── de_dust2/
│   │   ├── data.json
│   │   └── radar.png
│   ├── de_mirage/
│   │   ├── data.json
│   │   └── radar.png
│   └── ... (20 maps total)
├── .gitattributes
└── README.md
```

### Schema of `data.json`

```json
{
  "x": -2476,
  "y": 3239,
  "scale": 4.4
}
```

| Property | Type | Description |
| :--- | :--- | :--- |
| `x` | `number` | In-game world X coordinate corresponding to the top-left corner (`pos_x`). |
| `y` | `number` | In-game world Y coordinate corresponding to the top-left corner (`pos_y`). |
| `scale` | `number` | Source engine overview zoom/scale factor. |
| `value` | `number` | *(Optional)* Vertical threshold / level height cutoff for multi-floor layouts (e.g. Vertigo). |

---

## 🗺️ Supported Maps Catalog

| Map ID | Display Name | Game Mode | Resolution | Origin (`x`, `y`) | Scale | Assets |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| `cs_agency` | Agency | Hostage Rescue | `1024 × 1024` | `(-2597.74, 2079.37)` | `4.1817` | [data](maps/cs_agency/data.json) • [radar](maps/cs_agency/radar.png) |
| `cs_italy` | Italy | Hostage Rescue | `1024 × 1024` | `(-2647.00, 2592.00)` | `4.6000` | [data](maps/cs_italy/data.json) • [radar](maps/cs_italy/radar.png) |
| `cs_office` | Office | Hostage Rescue | `1024 × 1024` | `(-1838.00, 1858.00)` | `4.1000` | [data](maps/cs_office/data.json) • [radar](maps/cs_office/radar.png) |
| `cs_shelter` | Shelter | Hostage Rescue | `2048 × 2048` *(HQ)* | `(-3448.77, 3805.32)` | `3.3119` | [data](maps/cs_shelter/data.json) • [radar](maps/cs_shelter/radar.png) |
| `de_ancient` | Ancient | Bomb Defusal *(Active Duty)* | `1024 × 1024` | `(-2953.00, 2164.00)` | `5.0000` | [data](maps/de_ancient/data.json) • [radar](maps/de_ancient/radar.png) |
| `de_anubis` | Anubis | Bomb Defusal *(Active Duty)* | `1024 × 1024` | `(-2796.00, 3328.00)` | `5.2200` | [data](maps/de_anubis/data.json) • [radar](maps/de_anubis/radar.png) |
| `de_boulder` | Boulder | Wingman / Defusal | `2048 × 2048` *(HQ)* | `(-3273.49, 2930.22)` | `2.8491` | [data](maps/de_boulder/data.json) • [radar](maps/de_boulder/radar.png) |
| `de_cache` | Cache | Bomb Defusal | `1024 × 1024` | `(-2000.00, 3280.00)` | `5.5400` | [data](maps/de_cache/data.json) • [radar](maps/de_cache/radar.png) |
| `de_debris` | Debris | Bomb Defusal *(Community)* | `2048 × 2048` *(HQ)* | `(-3015.24, 2919.24)` | `1.9446` | [data](maps/de_debris/data.json) • [radar](maps/de_debris/radar.png) |
| `de_dust2` | Dust II | Bomb Defusal *(Active Duty)* | `1024 × 1024` | `(-2476.00, 3239.00)` | `4.4000` | [data](maps/de_dust2/data.json) • [radar](maps/de_dust2/radar.png) |
| `de_eldorado` | Eldorado | Bomb Defusal *(Community)* | `2048 × 2048` *(HQ)* | `(-3548.68, 2571.18)` | `2.0656` | [data](maps/de_eldorado/data.json) • [radar](maps/de_eldorado/radar.png) |
| `de_fachwerk` | Fachwerk | Bomb Defusal *(Community)* | `2048 × 2048` *(HQ)* | `(-2311.08, 2874.62)` | `2.5538` | [data](maps/de_fachwerk/data.json) • [radar](maps/de_fachwerk/radar.png) |
| `de_inferno` | Inferno | Bomb Defusal *(Active Duty)* | `1024 × 1024` | `(-2087.00, 3870.00)` | `4.9000` | [data](maps/de_inferno/data.json) • [radar](maps/de_inferno/radar.png) |
| `de_mirage` | Mirage | Bomb Defusal *(Active Duty)* | `1024 × 1024` | `(-3230.00, 1713.00)` | `5.0000` | [data](maps/de_mirage/data.json) • [radar](maps/de_mirage/radar.png) |
| `de_nuke` | Nuke | Bomb Defusal *(Active Duty)* | `1024 × 1024` | `(-3453.00, 2887.00)` | `7.0000` | [data](maps/de_nuke/data.json) • [radar](maps/de_nuke/radar.png) |
| `de_overpass` | Overpass | Bomb Defusal | `1024 × 1024` | `(-4831.00, 1781.00)` | `5.2000` | [data](maps/de_overpass/data.json) • [radar](maps/de_overpass/radar.png) |
| `de_palacio` | Palacio | Bomb Defusal *(Community)* | `1024 × 1024` | `(-2443.31, 1896.15)` | `3.8676` | [data](maps/de_palacio/data.json) • [radar](maps/de_palacio/radar.png) |
| `de_poseidon` | Poseidon | Bomb Defusal *(Community)* | `1024 × 1024` | `(-1046.39, 1166.39)` | `3.0125` | [data](maps/de_poseidon/data.json) • [radar](maps/de_poseidon/radar.png) |
| `de_train` | Train | Bomb Defusal | `1024 × 1024` | `(-2308.00, 2078.00)` | `4.0821` | [data](maps/de_train/data.json) • [radar](maps/de_train/radar.png) |
| `de_vertigo` | Vertigo | Bomb Defusal *(Active Duty)* | `1024 × 1024` | `(-3168.00, 1762.00)` | `4.0000` | [data](maps/de_vertigo/data.json) • [radar](maps/de_vertigo/radar.png) |

---

## 📐 Coordinate Transformation Math

In the Source Engine:
- **World Space Coordinates:** $(X, Y, Z)$ measured in hammer units. $Y$ increases as you move North.
- **Radar Screen Space:** $(0, 0)$ is top-left, and $Y$ increases going downwards (South).
- **Scale Factor:** Represents how many in-game units correspond to a single pixel on a standard $1024 \times 1024$ radar overview.

### 1. Normalized Coordinates $[0.0, 1.0]$

To obtain normalized radar coordinates (ranging from $0.0$ to $1.0$, independent of container size):

$$\text{radar}_u = \frac{\text{entity}_x - \text{map}_x}{\text{map}_{\text{scale}} \times 1024}$$

$$\text{radar}_v = \frac{\text{map}_y - \text{entity}_y}{\text{map}_{\text{scale}} \times 1024}$$

> [!NOTE]
> The vertical axis is inverted (`map.y - entity.y`) because computer graphics coordinates have $(0, 0)$ at the top-left, while the Source engine world $Y$-axis points upwards.

### 2. Screen / Canvas Pixel Coordinates

If your radar is rendered inside a container or canvas of size $W \times H$:

$$\text{pixel}_x = \text{radar}_u \times W$$

$$\text{pixel}_y = \text{radar}_v \times H$$

---

## 💻 Integration & Code Examples

### JavaScript / TypeScript

```typescript
interface MapData {
  x: number;
  y: number;
  scale: number;
  value?: number;
}

interface WorldPoint {
  x: number;
  y: number;
}

interface RadarPoint {
  u: number; // 0.0 .. 1.0
  v: number; // 0.0 .. 1.0
}

/**
 * Calculates normalized radar coordinates (0.0 to 1.0)
 */
export function getRadarPosition(mapData: MapData, entity: WorldPoint): RadarPoint {
  if (!mapData || !entity) return { u: 0, v: 0 };

  const u = (entity.x - mapData.x) / mapData.scale / 1024;
  const v = (mapData.y - entity.y) / mapData.scale / 1024;

  return { u, v };
}

/**
 * Converts normalized radar coordinates to absolute pixel positions
 */
export function getRadarPixelPosition(
  mapData: MapData,
  entity: WorldPoint,
  radarWidth: number,
  radarHeight: number
) {
  const { u, v } = getRadarPosition(mapData, entity);
  return {
    x: u * radarWidth,
    y: v * radarHeight,
  };
}
```

### Python

```python
import json
from dataclasses import dataclass
from typing import Tuple

@dataclass
class MapCalibration:
    x: float
    y: float
    scale: float

def load_map_data(filepath: str) -> MapCalibration:
    with open(filepath, 'r', encoding='utf-8') as f:
        data = json.load(f)
    return MapCalibration(x=data['x'], y=data['y'], scale=data['scale'])

def world_to_radar(
    world_x: float, 
    world_y: float, 
    map_calib: MapCalibration, 
    radar_size: int = 1024
) -> Tuple[float, float]:
    """Converts CS2 world coordinates (X, Y) to radar pixel coordinates."""
    norm_x = (world_x - map_calib.x) / (map_calib.scale * 1024.0)
    norm_y = (map_calib.y - world_y) / (map_calib.scale * 1024.0)
    
    pixel_x = norm_x * radar_size
    pixel_y = norm_y * radar_size
    return pixel_x, pixel_y

# Example usage for Dust II
dust2 = load_map_data("maps/de_dust2/data.json")
# Mid doors / suicide position example
px, py = world_to_radar(-1400.0, 1600.0, dust2, radar_size=1024)
print(f"Radar Pixel Coordinates: X={px:.1f}, Y={py:.1f}")
```

### C++ / ImGui

```cpp
struct MapData {
    float x;
    float y;
    float scale;
};

struct ImVec2 { float x, y; };

ImVec2 WorldToRadar(const MapData& map, float entityX, float entityY, float radarWidth, float radarHeight) {
    float normX = (entityX - map.x) / (map.scale * 1024.0f);
    float normY = (map.y - entityY) / (map.scale * 1024.0f);

    return ImVec2{ normX * radarWidth, normY * radarHeight };
}
```

### C# (.NET)

```csharp
public record MapData(double X, double Y, double Scale);

public static class RadarHelper
{
    public static (double PixelX, double PixelY) WorldToRadar(
        MapData map, 
        double worldX, 
        double worldY, 
        double radarWidth, 
        double radarHeight)
    {
        double normX = (worldX - map.X) / (map.Scale * 1024.0);
        double normY = (map.Y - worldY) / (map.Scale * 1024.0);

        return (normX * radarWidth, normY * radarHeight);
    }
}
```

---

## ⚡ CDN & Direct URL Access

You can load these assets directly in your web applications using GitHub Raw or fast global CDNs:

### Via jsDelivr (Recommended)
```text
# Radar image
https://cdn.jsdelivr.net/gh/Anyqwer/mapname@main/maps/{map_name}/radar.png

# Map calibration data
https://cdn.jsdelivr.net/gh/Anyqwer/mapname@main/maps/{map_name}/data.json
```

**Example:**
- `https://cdn.jsdelivr.net/gh/Anyqwer/mapname@main/maps/de_dust2/radar.png`
- `https://cdn.jsdelivr.net/gh/Anyqwer/mapname@main/maps/de_dust2/data.json`

### Via GitHub Raw
```text
https://raw.githubusercontent.com/Anyqwer/mapname/main/maps/{map_name}/radar.png
https://raw.githubusercontent.com/Anyqwer/mapname/main/maps/{map_name}/data.json
```

---

## 🛠️ How to Add New Maps

To add a new map to this repository:

1. **Extract the radar image:**
   - Locate the map overview inside the CS2 VPK or Workshop archive.
   - Convert the texture to a high quality `radar.png` (preferably 1024x1024 or 2048x2048).
2. **Find the overview calibration values:**
   - In CS2, overview metadata is defined in the map overview keyvalues file (usually `maps/<map_name>.txt`).
   - Extract `pos_x`, `pos_y`, and `scale`.
3. **Create the map directory:**
   ```text
   maps/<map_name>/
   ├── radar.png
   └── data.json
   ```
4. **Populate `data.json`:**
   ```json
   {
     "x": <pos_x>,
     "y": <pos_y>,
     "scale": <scale>
   }
   ```
5. **Test in-game alignment:**
   - Spawn a bot or check a known landmark coordinate to confirm crosshair/player alignment.

---

## 📜 Disclaimer & Legal

This repository is an open-source data and asset project. Counter-Strike, CS:GO, Counter-Strike 2, and their respective logos and map assets are trademarks or registered trademarks of **Valve Corporation**. All game content and materials belong to their respective owners.

---

<div align="center">

Made with ❤️ for the Counter-Strike development community.

</div>
