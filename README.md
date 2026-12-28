# Three.js & WebGL 2 Browser Driving Telemetry Dataset (Meridian Drive, Shuto Edenfall & Blind Crest)

An open, MIT-licensed JSON dataset documenting physics parameters, fast-travel coordinates, weather wetness multipliers, circuit tiers, and braking telemetry across three zero-install **Three.js / WebGL 2 / WebGPU** 3D browser driving and motorcycle racing builds:

1. **Meridian — Kitano Drive** (BMW M8 open-valley sandbox across 7 depots) — playable portal at [Meridian Drive](https://meridiandrive.org/) (`https://meridiandrive.org/`)
2. **SHUTO / EDENFALL** (~10 MB 120 Hz cyber-Tokyo expressway street racer) — cars, Pit Lane routes & photo studio reference at [Shuto Edenfall 3D Tokyo Street Racing](https://meridiandrive.org/shuto-edenfall) (`https://meridiandrive.org/shuto-edenfall`)
3. **Blind Crest** (1.87 km Isle of Man TT-style first-person superbike sprint) — braking zones & fine-steer guide at [Blind Crest 3D Motorcycle Racing](https://meridiandrive.org/blind-crest) (`https://meridiandrive.org/blind-crest`)

---

## Repository Structure

| File | Scope | Key Engineering & Gameplay Fields |
| --- | --- | --- |
| `data/kitano-kasumi-depots.json` | [Meridian Drive Game](https://meridiandrive.org/) | BMW M8 keymap (`F` on-foot toggle), all 7 Kitano & Kasumi Valley depots, and 6 Russian-to-English weather wetness (`0.09`–`1.00`) & GPU reflection profiles |
| `data/shuto-edenfall-routes.json` | [Shuto Edenfall](https://meridiandrive.org/shuto-edenfall) | **Akari R** & **Kai GT**, 6 paint finishes, 4 cyber-Tokyo districts (Aoba, Minato, Bayside, Sakuragi), 4 Pit Lane AI events, and 13-key **SHUTO Studio** photo mode |
| `data/blind-crest-course-telemetry.json` | [Blind Crest Game](https://meridiandrive.org/blind-crest) | 1.87 km rolling-start P4 telemetry (217 km/h launch vs riders `#27`, `#8`, `#64`), dual-tier `A/D` + `Q/E` fine steering, and 150 m / 100 m coastal bend braking targets |

---

## 1. Physics-Linked Weather & Wetness Curve (`kitano-kasumi-depots.json`)

Unlike static skybox swaps, *Meridian — Kitano Drive* couples each weather preset directly to asphalt wetness (`wet`), planar reflection cost, and automatic headlight activation:

| Russian UI (`Погода`) | English Preset | Road Wetness (`wet`) | Auto Headlights | GPU Reflection Load |
| --- | --- | ---: | :---: | --- |
| `Ясно` | Clear | `0.09` | No | Low |
| `Закат` | Sunset | `0.12` | No | Medium |
| `Туман` | Fog | `0.25` | Yes | Medium |
| `Синий час` | Blue Hour | `0.30` | Yes | Medium |
| `После дождя` | After Rain | `0.68` | No | High |
| `Ливень` | Downpour | `1.00` | Yes | Very High |

---

## 2. Cyber-Tokyo Circuits & 120 Hz WebGPU Studio (`shuto-edenfall-routes.json`)

Token Gremlin's *SHUTO / EDENFALL* packs procedural engine synthesis, PBR wet-asphalt reflections, 6 live cameras, and 4 Pit Lane races into a single ~10 MB browser bundle:

- **01 · Neon Sprint (Rookie):** Fast central neon intersection sprint for dialing in `Space` handbrake drifts.
- **02 · Tower Run (Club):** Elevated highway corridors and 90-degree turns toward the skyline tower district.
- **03 · Outer Loop (Pro):** High-speed perimeter expressway linking sweeping Bayside waterfront ramps.
- **04 · Shio Circuit (Endurance):** Full-length midnight highway endurance circuit spanning Aoba, Minato, Bayside, and Sakuragi.

---

## 3. 1.87 km First-Person Superbike Braking Telemetry (`blind-crest-course-telemetry.json`)

Created by `@zavrenn`, *Blind Crest* starts in a 217 km/h helmet-cam rolling start from P4 behind AI riders `#27` (Red), `#8` (Orange), and `#64` (Teal). Breaking the 30-second barrier requires separating high-speed micro-corrections (`Q` / `E`) from full corner lean (`A` / `D`):

- **0.0 km Stone Village:** Stay tucked in the slipstream with `W` and feather `Q` / `E` between narrow stone walls.
- **100 m Braking Board:** Brake upright in a straight line (`S` or `LT`) to shed speed down to **150–160 km/h** before the blind crest.
- **Yellow Chevron Coastal Bend:** Commit to a smooth right-hand apex (`D`), or drill the corner directly using **Practice Bend (`B`)** (~10 s benchmark).

---

## Quick CLI Queries (`jq`)

```bash
# List Kitano & Kasumi Valley weather presets sorted by asphalt wetness
jq -r '.weatherPresets | sort_by(.roadWetness)[] | "\(.roadWetness)\t\(.enName) (\(.ruLabel))\tgpu=\(.gpuReflectionLoad)"' data/kitano-kasumi-depots.json

# Print all 4 Shuto Edenfall Pit Lane race events and difficulty tiers
jq -r '.pitLaneEvents[] | "[0\(.slot)] \(.name) (\(.tier)) — \(.profile)"' data/shuto-edenfall-routes.json

# Inspect Blind Crest sector-by-sector braking targets
jq -r '.brakingTelemetry[] | "Sector \(.sector) | \(.marker) | \(.targetSpeedKmh) km/h | \(.input)"' data/blind-crest-course-telemetry.json
```

## License

Released under the MIT License. Playable WebGL 2 / WebGPU builds and English reference documentation are hosted at https://meridiandrive.org/, https://meridiandrive.org/shuto-edenfall, and https://meridiandrive.org/blind-crest.
