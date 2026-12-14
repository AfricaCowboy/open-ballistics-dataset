# BallisticCalculator.com Open Ballistics Dataset

> **Canonical home: https://ballisticcalculator.com/data**
>
> This repository is a mirror of the dataset published there. Download the latest release from the canonical page. Please link to https://ballisticcalculator.com/data when you cite or share the data.

Open data for external ballistics: bullet lengths for twist-rate and stability work, factory-load inputs and solver-computed trajectory tables for popular rifle cartridges, and the standard G1, G2, G5, G6, G7 and G8 drag tables used by the solver.

- **Canonical home:** https://ballisticcalculator.com/data
- **Calculator:** https://ballisticcalculator.com/
- **Mirror:** https://github.com/AfricaCowboy/open-ballistics-dataset
- **Licence:** Creative Commons Attribution 4.0 International (CC BY 4.0), see [LICENSE](LICENSE)
- **Version:** 0.2.0, released 14 December 2026 (see [release.json](release.json))

## Attribution

Please credit the dataset as **Data from BallisticCalculator.com**, with a link to https://ballisticcalculator.com/data.

Plain text:

```
Data from BallisticCalculator.com (https://ballisticcalculator.com/data), CC BY 4.0
```

HTML:

```html
<p>Data from <a href="https://ballisticcalculator.com/data">BallisticCalculator.com</a>, licensed under <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</p>
```

Where a row names a third-party source, keep that credit as well. Machine-readable citation metadata is in [CITATION.cff](CITATION.cff).

## Contents

Every data file is provided as CSV and JSON with the same records.

| File | Contents | Records |
| --- | --- | --- |
| `data/bullets.csv`, `data/bullets.json` | Bullet length table: maker, bullet, diameter, weight, overall length, tip length, length in calibers, source | 2,656 bullets |
| `data/cartridge-tables/loads.csv`, `.json` | Factory-load inputs behind each cartridge chart page, with the maker source and URL for every load | 43 loads across 16 cartridges |
| `data/cartridge-tables/{cartridge}.csv`, `.json` | Solver output per range step for each load: drop, wind drift, velocity, energy, time of flight | 793 rows across 16 cartridges |
| `data/cartridge-tables/all-trajectories.zip` | The 16 trajectory CSVs, `loads.csv` and `LICENSE.txt` in one archive | 18 files |
| `data/drag/g1`, `g2`, `g5`, `g6`, `g7`, `g8` (`.csv`, `.json`) | Standard drag coefficient (Cd) against Mach number | 481 points across 6 tables (G1 79, G2 85, G5 76, G6 79, G7 84, G8 78) |
| `release.json` | Release manifest: version, date, file list and record counts | |
| `schema/` | JSON Schema for each record type | |

G3 and G4 drag tables are not included, because the solver does not use them.

Cartridges covered: 6.5 Creedmoor, .308 Winchester, .223 Remington, 5.56 NATO, .30-06 Springfield, .300 Winchester Magnum, .270 Winchester, .243 Winchester, 6.5 PRC, .300 Blackout, 7mm Remington Magnum, 7mm PRC, .300 PRC, 6mm Creedmoor, .22-250 Remington, .30-30 Winchester.

## Field dictionary

### Bullet length table (`data/bullets.csv`)

| Field | Type | Unit | Description |
| --- | --- | --- | --- |
| `bullet_id` | string | | Stable ID, `bl-0001` style. Never renumbered |
| `manufacturer` | string | | Bullet maker |
| `bullet_name` | string | | Model or description as published |
| `diameter_in` | number | inches | Bullet diameter (caliber) |
| `weight_gr` | number | grains | Bullet weight |
| `length_in` | number | inches | Overall length, tip included |
| `tip_length_in` | number or blank | inches | Tip length, when recorded (91 rows) |
| `length_calibers` | number | calibers | `length_in / diameter_in`, the length input Miller's twist rule uses. Derived |
| `source` | enum | | `jbm-community-list`: from the community bullet length list formerly hosted by JBM Ballistics. `ballisticcalculator`: added by BallisticCalculator.com (none in this release) |
| `source_type` | enum | | `manufacturer`, `measured`, `compilation` or `contributor` |
| `source_name` | string | | Name of the list, publication or measurer |
| `source_url` | URL | | Link to the source |

### Factory loads (`data/cartridge-tables/loads.csv`)

| Field | Unit | Description |
| --- | --- | --- |
| `cartridge_slug`, `cartridge_name` | | Cartridge identifier and display name |
| `load_slug`, `load_name` | | Load identifier and display name |
| `maker`, `product` | | Ammunition or bullet maker and product |
| `bullet_weight_gr` | grains | Bullet weight |
| `ballistic_coefficient`, `drag_model` | | Published BC and the drag model it is quoted against (G1 or G7) |
| `muzzle_velocity_fps` | feet per second | Published muzzle velocity |
| `zero_range_yd` | yards | Zero range used (100, except 50 for the .300 Blackout subsonic load) |
| `sight_height_in` | inches | Sight height over bore (1.5) |
| `wind_speed_mph`, `wind_angle_deg` | mph, degrees | 10 mph full-value crosswind at 90 degrees |
| `shot_angle_deg` | degrees | Shooting angle (0, level) |
| `altitude_ft`, `temperature_f`, `pressure_inhg`, `pressure_type`, `humidity_pct` | | Atmosphere: sea level, 59 F, 29.92 inHg, sea-level pressure, 50% humidity |
| `max_range_yd`, `step_yd` | yards | Range and step of the trajectory table |
| `source_name`, `source_url` | | Manufacturer source for the BC and velocity |

### Trajectory tables (`data/cartridge-tables/{cartridge}.csv`)

| Field | Unit | Description |
| --- | --- | --- |
| `cartridge_slug`, `load_slug` | | Join keys to `loads.csv` |
| `range_yd` | yards | Distance from the muzzle |
| `drop_in`, `drop_moa`, `drop_mil` | inches, MOA, mil | Height relative to the line of sight. **Negative means below the line of sight** |
| `wind_in`, `wind_moa`, `wind_mil` | inches, MOA, mil | Drift for the 10 mph crosswind |
| `velocity_fps` | feet per second | Remaining velocity |
| `energy_ft_lb` | foot-pounds | Kinetic energy |
| `time_of_flight_s` | seconds | Time from the muzzle |

### Drag tables (`data/drag/*.csv`)

Two columns: `mach` (dimensionless) and `cd` (drag coefficient of the reference projectile).

## Units

Imperial units throughout, matching the calculator's internal units: inches, grains, yards, feet per second, miles per hour, degrees Fahrenheit, inches of mercury.

## Sources and methodology

- **Bullet lengths.** From the community bullet length list formerly maintained and hosted by JBM Ballistics (https://jbmballistics.com/downloads.html), released free for public use. Thanks to JBM Ballistics and the original contributors. The published table started from 2,666 rows; 10 exact duplicates were removed and stray backslashes in descriptions were fixed, leaving 2,656. Every row is tagged `jbm-community-list` in this release.
- **Known duplicates for review.** Three pairs of rows share maker, diameter, weight and name but differ in length or tip length, and both rows are kept: Hornady .243 80 gr GMX (1.105 and 1.100 in), Hornady .243 108 gr ELD Match (1.268 and 1.260 in), and Hornady .308 190 gr Sub-X (1.299 in with a 0.035 in tip, and 1.279 in).
- **Factory loads.** Ballistic coefficients and muzzle velocities are the manufacturers' published figures, with the source named and linked for each load.
- **Trajectory tables.** Computed by the same point-mass solver that runs the calculator at https://ballisticcalculator.com/, under the standard conditions listed above. They are model outputs, not measured results. The solver does not model spin drift, Coriolis, aerodynamic jump or shot-to-shot velocity spread.
- **Drag tables.** Standard reference-projectile drag tables, identical to those used by the solver.

## How the numbers should be used

Treat every figure as a starting point. Chronograph your own load, confirm drops at distance, and measure your own bullets with calipers before relying on a marginal stability result.

## Licence

The dataset is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may share and adapt it for any purpose, including commercially, as long as you give credit, link to the licence, and say if you changed it. `LICENSE` holds the official legal code; `LICENSE.txt` is the short notice shipped with the site's downloads. Third-party names and trademarks in bullet names belong to their owners and are used only to identify products.

## Contributing

Corrections and new bullets are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md), or use the contact page at https://ballisticcalculator.com/contact.

## Versioning

Releases follow semantic versioning and match the version in `release.json` on the canonical site.

### Changelog

- **0.2.0** (14 December 2026): first public release. Bullet length table (2,656), factory loads (43), trajectory tables (793 rows, 16 cartridges), drag tables (481 points).
