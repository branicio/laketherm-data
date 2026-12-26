# LakeTherm forecast data

Static forecast files read by the LakeTherm iPhone app: daily surface water temperature estimates and 7-day forecasts for lakes and reservoirs in the United States. The files follow version 1 of the LakeTherm data contract and are served with GitHub Pages at `https://branicio.github.io/laketherm-data/v1/`.

- `v1/manifest.json`: issue time and versions.
- `v1/catalog/`, `v1/now/<STATE>.json`, `v1/lake/<bucket>/<id>.json`, `v1/accuracy/summary.json`, `v1/config/`.

The values are model estimates, corrected with sensor readings where a sensor reports. They are not measurements, and nothing here says anything about ice safety. Weather inputs come from NOAA and sensor data from the U.S. Geological Survey; these agencies do not endorse LakeTherm.

How the estimates are made: https://branicio.github.io/laketherm-support/science/
