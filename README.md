# pm-pv-pathway

Data and code for "Particulate Matter Pollution and Utility-Scale Photovoltaic Output: Evidence for the Pollution–Irradiance–Output Pathway from Solar Plants in China"

## Repository contents

| Path | Description |
|---|---|
| `PV_Yulin/` | PV operating records for the five utility-scale plants in Yulin, China (2021), 15-minute resolution |
| `PV_Hebei/` | PV operating records for the ten utility-scale plants in Hebei, China (2018–2019), 15-minute resolution; includes station coordinates and metadata |
| `Installed Capacity.txt` | Installed capacity of the Hebei (10 plants) and Yulin (5 plants) plants |

## Data sources

| Dataset | Source | Available here |
|---|---|---|
| Yulin PV operating data (5 plants, 2021) | Plant operating records used in this study | Yes — `PV_Yulin/` |
| Hebei PV operating data (10 plants, 2018–2019) | PVOD, Yao et al. (2021), *Solar Energy* — https://github.com/yaotc/PVODataset (MIT License) | Yes — `PV_Hebei/` |
| Hourly PM2.5 and PM10 | http://eia-data.com/pm25_hour/ | No — too large to host |
| Historical weather variables | https://open-meteo.com/ | No — too large to host |

The Hebei records are redistributed under the MIT License of the original PVOD dataset; the license notice is included in `PV_Hebei/LICENSE_PVOD.txt`. The air-quality and weather datasets are publicly downloadable from the sources listed above but are too large to include here. The analysis matches them to each plant by location and timestamp; see the manuscript for the matching procedure.

## File format — `PV_Yulin/`

One `.xlsx` file per plant, 15-minute resolution, covering 2021-01-01 to 2021-12-31.

| Column | Meaning | Unit |
|---|---|---|
| `time` | Timestamp, local time (Beijing) | — |
| `ghi` | Global horizontal irradiance | W m⁻² |
| `direct` | Direct horizontal component | W m⁻² |
| `diffuse` | Diffuse irradiance | W m⁻² |
| `temperature` | Air temperature | °C |
| `pressure` | Surface pressure | hPa |
| `humidity` | Relative humidity | % |
| `power_mw` | Actual power output | MW |
| `capacity_mw` | Installed capacity | MW |

Notes for reuse:

- Each file contains 35,025–35,026 data rows against 35,040 expected 15-minute intervals in 2021 (≈99.96% complete).
- `direct` is a horizontal-plane direct component. It is close to, but not exactly, `ghi − diffuse` (1–5% higher). The analyses in the paper define the direct component as `ghi − diffuse` truncated at zero, so that the definition is identical in both regions — the Hebei source does not report a direct column.
- The raw 15-minute records are aggregated to hourly resolution before matching with the air-quality and weather data.

## File format — `PV_Hebei/`

One `.csv` file per plant (`station00`–`station09`), 15-minute resolution. The observation period differs by plant; see the dates in each file name.

| Column | Meaning | Unit |
|---|---|---|
| `date_time` | Timestamp, local time (Beijing) | — |
| `lmd_totalirrad` | Global horizontal irradiance | W m⁻² |
| `lmd_diffuseirrad` | Diffuse horizontal irradiance | W m⁻² |
| `lmd_temperature` | Air temperature | °C |
| `lmd_pressure` | Surface pressure | hPa |
| `lmd_winddirection` | Wind direction | degrees |
| `lmd_windspeed` | Wind speed | m s⁻¹ |
| `power` | Actual power output | MW |

`coordinate.xlsx` lists `Station_ID`, `Longitude`, `Latitude`, and `Capacity` (kW). `metadata.csv` provides plant-level technical metadata; its `Capacity` column is in kW.

## Installed capacity

`Installed Capacity.txt` lists the capacity of each plant in order:

- Hebei: 6.6, 20, 17, 20, 20, 35, 15, 20, 20, 20 MW — corresponding to `station00`–`station09`
- Yulin: 30, 50, 20, 20, 200 MW — corresponding to `Site1`–`Site5`

The `Capacity` fields in `PV_Hebei/coordinate.xlsx` and `PV_Hebei/metadata.csv` are in kW; `Installed Capacity.txt` reports MW.

## Code

Analysis code will be made available upon acceptance of the manuscript.
