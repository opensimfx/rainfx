<h1><img src=".github/logo.png" alt="RainFX logo" width="64" height="64" align="absmiddle">&nbsp;RainFX</h1>

**Physically based weather for Blender** — part of [OpenSimFX](https://www.opensimfx.in),
alongside BlastFX, FlowFX and AtmosFX.

![Heavy rain on a city street at night](docs/img/street_night_heavy_rain.png)

| | |
|---|---|
| ![Heavy rain on an overcast day](docs/img/street_day_heavy_rain.png) | ![A puddle in heavy rain, close to the ground](docs/img/puddle_heavy_rain.png) |
| ![Light rain at night](docs/img/street_night_light_rain.png) | ![Heavy snow at night, the street snowed over](docs/img/street_night_heavy_snow.png) |

![Heavy rain down the street from above](docs/img/wide_heavy_rain.png)

_Cycles renders from the add-on's own render script. No compositing._

RainFX brings physically based weather to Blender — dew, drizzle through downpour, wind-driven rain,
thunderstorm, freezing rain, sleet, hail and snow. Drops are simulated with Geometry Nodes simulation zones and
collide with your scene geometry through raycasts; the look follows how rain is actually seen and filmed.

## Get RainFX

RainFX is a paid add-on for Blender 5.2 LTS:

- **[Gumroad](https://arshth.gumroad.com/l/rainfx)**
- Superhive (formerly Blender Market): coming soon

Every purchase is the complete add-on, including its full Python source under GPL-3.0-or-later, and its updates.
Product page: [opensimfx.in](https://www.opensimfx.in/products/rainfx/) · Documentation: [opensimfx.in/docs](https://www.opensimfx.in/docs/rainfx/)

## What this repository holds

This is the public part of RainFX: its documentation, its presets and its physics core, the pure-Python
models the add-on is built on, with their tests. The core covers drop size distributions (Marshall-Palmer), fall speeds (Gunn-Kinzer), hail and snow fall,
splashes, drips, wet surfaces, streak exposure, and the preset format.

The Blender add-on itself (operators, interface, scene, node and shader setup, simulation and bake code) is not in
this repository, so the add-on cannot be built or installed from here. Get it from a store above.

| Path | What it is |
|---|---|
| [docs/USER_GUIDE.md](docs/USER_GUIDE.md) | How to use the add-on |
| [docs/PRESETS.md](docs/PRESETS.md) | Every preset and its settings |
| [docs/PHYSICS.md](docs/PHYSICS.md) | The physics behind it, with sources |
| [docs/VALIDATION.md](docs/VALIDATION.md) | What is verified, how, and what is not |
| [docs/REFERENCES.md](docs/REFERENCES.md) | Papers and data used |
| [docs/ROADMAP.md](docs/ROADMAP.md) | What is planned |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each release |
| `rainfx/core/` | The physics core |
| `tests/` | Tests of the physics core |

## Run the tests

```bash
python -m pip install pytest
python -m pytest
```

## Bugs and questions

Open an [issue](../../issues) in this repository. Say which RainFX version and Blender build you use, and
attach a small .blend file if you can.

## License

GPL-3.0-or-later. See [LICENSE](LICENSE).
