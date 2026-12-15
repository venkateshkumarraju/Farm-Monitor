# Farm Monitor

**Version 2.2** — drone-first field setup, automatic imagery boundaries, GPS-JPEG→GeoTIFF conversion, RGB-only drone indices, automatic Sentinel-2 retrieval after polygon drawing, an animated field-weather mascot, and Sentinel-2 / Sentinel-1D monitoring. The mint-to-sky theme uses `#87F4B5 → #93CBF1`.

Farm Monitor is a browser-based GIS workspace that helps farmers inspect fields, compare satellite imagery, and turn vegetation and moisture indices into practical field-visit and irrigation decisions.

## Features

- Upload a zipped shapefile (`.shp`, `.shx`, `.dbf`, and `.prj`) or GeoJSON boundary.
- Draw a field polygon directly on the map and zoom to its boundary.
- Use WGS 84 (`EPSG:4326`) field coordinates and satellite, topographic, or street base maps.
- Search open Sentinel-2 L2A imagery through the Element84 Earth Search STAC API (the default source).
- Select Sentinel-1D calibrated, terrain-corrected SAR imagery through Microsoft Planetary Computer.
- Visualize radar VV/VH backscatter, RVI, NDPI, and VH/VV ratio layers without requiring clear skies.
- Automatically fetch the latest Sentinel-2 imagery as soon as you draw, upload, or load a field — no manual click needed — then build an NDVI/NDMI season trend from the 10 newest available acquisitions.
- Check for new imagery every 10 days while the app is open.
- Visualize true-color imagery, NDVI, NDMI, NDWI, SAVI, BSI, NDRE, EVI, and try the 7 RGB visible indices (**VARI**, **GLI**, **NGRDI**, **ExG**, **ExGR**, **MGRVI**, **RGBVI**) directly on Sentinel-2 satellite scenes.
- Load field-centred live temperature, wind, humidity, rainfall, soil-moisture estimates, ET₀, and air quality.
- Inspect a 7-day rainfall forecast and weather advisories for spraying, irrigation, heat, heavy rain, and low temperature.
- Upload a drone GeoTIFF or GPS-tagged JPEG directly in **Your field** — no polygon or prior AOI is required. The app derives a WGS 84 field boundary from the GeoTIFF extent, adds the upload as the selected scene, and renders its true-color preview automatically.
- Convert JPEG/JPG drone photos to compact 3-band WGS 84 GeoTIFF in the browser using EXIF GPS latitude/longitude. Conversion is validated before use and bounded to 2048 px on the longest side for mobile responsiveness.
- Inspect band count/metadata (including 4-band RGBA alpha detection) and adjust band mappings in an optional collapsed panel. Drone files and metadata stay in **Your field**; **Satellite updates** lists only Sentinel scenes. After comparing satellite imagery, use **Return to drone imagery & indices** to restore the drone layers.
- Compute 7 visible-band vegetation indices (**VARI**, **GLI**, **NGRDI**, **ExG**, **ExGR**, **MGRVI**, and **RGBVI**) directly from **RGB-only** drone orthomosaics when NIR/SWIR bands are unavailable.
- Save the field, monitoring date, and season history in browser `localStorage`.
- Read plain-language recommendations, the research/implementation roadmap, and categorized peer-reviewed **References** in the side panel.

> **Important:** Satellite and drone indices support field decisions; they do not replace soil laboratory tests, agronomic advice, or ground verification. NDRE and bare-soil indicators are proxies, not direct soil-fertility measurements. Cartosat-2 imagery is processed only when the user supplies a lawfully obtained GeoTIFF; the app does not download Cartosat-2 products automatically.
>
> **JPEG georeferencing limitation:** EXIF GPS records a camera centre, not an orthomosaic's four corners. When relative altitude and 35 mm-equivalent focal length are available, Farm Monitor estimates a nadir footprint; otherwise it uses a labelled 100 m-wide preview extent. Every JPEG-derived boundary and area is **approximate**. Use a properly georeferenced GeoTIFF for accurate field area, mapping, and agronomic measurements. JPEGs without GPS coordinates are rejected with an actionable message.

## Requirements

- Node.js **20.19.0 or newer** (Node.js 22 LTS recommended)
- npm **10.0.0 or newer**
- A modern browser with internet access for map tiles, STAC searches, Sentinel-2 and Sentinel-1D Cloud Optimized GeoTIFF reads, and weather/air-quality APIs

There are no Python dependencies. `requirements.txt` records the runtime requirements, while exact JavaScript dependency versions are locked in `package-lock.json`.

## Automatic setup

### Windows PowerShell

```powershell
.\setup.ps1
```

### macOS / Linux / Git Bash

```sh
chmod +x ./setup.sh
./setup.sh
```

### Cross-platform alternative

```sh
node scripts/setup.mjs
```

The setup script verifies the Node.js version, runs `npm ci`, executes lint and unit tests, builds the production app, and audits production dependencies.

## Manual installation

```sh
npm ci
npm run dev
```

Open the local URL printed by Vite. To create and preview a production build:

```sh
npm run build
npm run preview
```

The deployable static site is generated in `dist/`.

## Verification commands

```sh
npm run lint          # ESLint
npm test              # Geometry, updates, bands, SAR, and weather tests
npm run build         # TypeScript and Vite production build
npm run check         # All three checks above
npm audit --omit=dev  # Production dependency security audit
```

## GitHub setup

The repository should include source files, `package.json`, `package-lock.json`, setup scripts, tests, and documentation. Do not commit `node_modules/`, `dist/`, local environment files, or recordings.

```sh
git init
git add .
git commit -m "Initial Farm Monitor release"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
git push -u origin main
```

A GitHub Actions workflow in `.github/workflows/ci.yml` runs the same lint, tests, and build on every push and pull request.

## Project structure

```text
src/
  components/       Leaflet map, weather, and reusable UI controls
  hooks/            Monitoring-state persistence
  lib/              Optical/SAR STAC, indices, weather, decisions, and drones
  types/            Shared TypeScript models
  App.tsx           Main GIS workspace
scripts/setup.mjs   Clean-install and verification automation
tests/              Node unit tests (run through tsx)
.github/workflows/  Continuous integration
```

## Data and service notes

- **Sentinel-2:** Element84 Earth Search v1, `sentinel-2-l2a` collection, public AWS COGs.
- **Sentinel-1D:** Microsoft Planetary Computer `sentinel-1-rtc` collection, filtered to the `sentinel-1d` platform. VV/VH COGs are calibrated, radiometrically terrain-corrected gamma-naught data. Short-lived anonymous SAS tokens authorize range reads. RVI is `4 × VH / (VV + VH)` on linear backscatter; VV/VH map layers use decibels.
- **Weather:** Open-Meteo forecast API for current conditions, 7-day forecasts, modelled 0–1 cm soil moisture, and FAO evapotranspiration. Air quality uses CAMS through the Open-Meteo air-quality API. No API key is required; availability and non-commercial usage are subject to the providers' terms.
- **Base maps:** Esri World Imagery, OpenStreetMap, and OpenTopoMap; their respective attribution is shown on the map.
- **Fonts:** Manrope and Space Grotesk through Google Fonts.
- **Storage:** Field state is local to the current browser. Clearing browser data removes it; there is no account sync or server database.
- **Scheduling:** The 10-day refresh runs when the application is open and an update is due. It is not a server-side background scheduler.
- **Availability:** External imagery services can be unavailable or rate-limited. Use the manual imagery check to retry after a failure.

## Optimization and safety behavior

- Heavy GIS libraries are split into separate production chunks; EXIF parsing and GeoTIFF writing load only when a drone file is selected.
- Only required UI components and dependencies are included.
- Satellite and uploaded-image bands for one index are read concurrently; NDVI and NDMI share their NIR raster within each satellite scene. Single-band uploaded rasters are decoded once for grayscale display rather than three times.
- Superseded STAC searches are aborted, and failed automatic searches do not retry continuously.
- Field changes cancel trend-state updates and clear incompatible cached layers.
- Production rasters are windowed and resampled to bounded grids before analysis. JPEG conversion rejects files over 80 MB, downsamples large images, strips alpha to RGB, and reopens the generated GeoTIFF for validation.
- Invalid drone uploads leave the existing field untouched. Drone uploads do not trigger an unnecessary satellite search; their true-color layer starts automatically.

## RGB drone & Sentinel-2 visible indices

When an uploaded drone image only contains **Red, Green, and Blue (RGB)** bands (or 4-band **RGBA**), including a GPS JPEG converted in the browser, or when viewing **Sentinel-2** optical scenes, Farm Monitor unlocks seven scale-invariant visible-band vegetation indices without requiring NIR, Red-Edge, or SWIR sensors:

| Index | Formula | Primary use |
| --- | --- | --- |
| **VARI** | `(G - R) / (G + R - B)` | Canopy greenness & vegetation fraction with reduced atmospheric/lighting sensitivity |
| **GLI** | `(2G - R - B) / (2G + R + B)` | Green leaf & stem cover against soil and dry residue |
| **NGRDI** | `(G - R) / (G + R)` | RGB vigor & chlorophyll proxy (visible-band analog to NDVI) |
| **ExG** | `2g - r - b` *(normalized chromatic)* | Early crop emergence & green plant segmentation |
| **ExGR** | `ExG - (1.4r - g)` | Zero-threshold separation of green canopy (`> 0`) from bare soil/straw (`<= 0`) |
| **MGRVI** | `(G² - R²) / (G² + R²)` | Amplified green-red contrast for UAV crop biomass tracking |
| **RGBVI** | `(G² - R×B) / (G² + R×B)` | UAV biomass & canopy cover while suppressing dark soil and shadow |

> **Note on RGB indices:** Visible-band indices measure surface greenness and canopy cover. Unlike multispectral NIR/SWIR indices (`NDVI`, `NDMI`), they cannot directly measure internal leaf water content or subsurface soil moisture.

## References

### RGB Drone & Visible-Band Vegetation Indices

1. **Gitelson, A. A., Kaufman, Y. J., Stark, R., & Rundquist, D. (2002).** Novel algorithms for remote estimation of vegetation fraction. *Remote Sensing of Environment*, 80(1), 76–87. https://doi.org/10.1016/S0034-4257(01)00289-9
2. **Louhaichi, M., Borman, M. M., & Johnson, D. E. (2001).** Spatially located platform and aerial photography for documentation of grazing impacts on wheat. *Geocarto International*, 16(1), 65–70. https://doi.org/10.1080/10106040108542184
3. **Tucker, C. J. (1979).** Red and photographic infrared linear combinations for monitoring vegetation. *Remote Sensing of Environment*, 8(2), 127–150. https://doi.org/10.1016/0034-4257(79)90013-0
4. **Hunt, E. R., Cavigelli, M., Daughtry, C. S. T., McMurtrey, J. E., & Walthall, C. L. (2005).** Evaluation of digital photography from model aircraft for remote sensing of crop biomass and nitrogen status. *Precision Agriculture*, 6, 359–378. https://doi.org/10.1007/s11119-005-2324-5
5. **Woebbecke, D. M., Meyer, G. E., Von Bargen, K., & Mortensen, D. A. (1995).** Color indices for weed identification under various soil, residue, and lighting conditions. *Transactions of the ASAE*, 38(1), 259–269. https://doi.org/10.13031/2013.27838
6. **Meyer, G. E., & Camargo Neto, J. (2008).** Verification of color vegetation indices for automated crop imaging applications. *Computers and Electronics in Agriculture*, 63(2), 282–293. https://doi.org/10.1016/j.compag.2008.03.009
7. **Bendig, J., Yu, K., Aasen, H., Bolten, A., Bennertz, S., Broscheit, J., Gnyp, M. L., & Bareth, G. (2015).** Combining UAV-based plant height from crop surface models, visible, and near infrared vegetation indices for biomass monitoring in barley. *International Journal of Applied Earth Observation and Geoinformation*, 39, 79–87. https://doi.org/10.1016/j.jag.2015.02.012
8. **Gerardo, R., & de Lima, I. P. (2023).** Applying RGB-Based Vegetation Indices Obtained from UAS Imagery for Monitoring the Rice Crop at the Field Scale. *Agriculture*, 13(10), 1916. https://doi.org/10.3390/agriculture13101916
9. **Ciobanu, R., & Prisăcariu, E.-G. (2026).** RGB UAV Imagery for Crop Monitoring and Decision Support in Precision Agriculture. *AgriEngineering*, 8(10), 448. https://doi.org/10.3390/agriengineering8100448

### Optical Satellite, Moisture & Time-Series Monitoring

10. **Vidican, R., Mălinaș, A., Ranta, O., et al. (2023).** Using remote sensing vegetation indices for the discrimination and monitoring of agricultural crops: a critical review. *Agronomy*, 13(12), 3040. https://www.mdpi.com/2073-4395/13/12/3040
11. **Farbo, A., Sarvia, F., De Petris, S., et al. (2024).** Forecasting corn NDVI through AI-based approaches using Sentinel-2 image time series. *ISPRS Journal of Photogrammetry and Remote Sensing*. https://www.sciencedirect.com/science/article/pii/S0924271624001722
12. **Shokati, H., Mashal, A., Noroozi, A., et al. (2024).** Random forest-based soil moisture estimation using Sentinel-2, Landsat-8/9, and UAV-based hyperspectral data. *Remote Sensing*, 16(11), 1962. https://www.mdpi.com/2072-4292/16/11/1962
13. **Koohikeradeh, E., Gumiere, S. J., & Bonakdari, H. (2025).** NDMI-derived field-scale soil moisture prediction using ERA5 and LSTM for precision agriculture. *Sustainability*, 17(6), 2399. https://www.mdpi.com/2071-1050/17/6/2399

### SAR Radar & Multi-Sensor Fusion

14. **Mandal, D., Kumar, V., Ratha, D., Dey, S., Bhattacharya, A., Lopez-Sanchez, J. M., McNairn, H., & Rao, Y. S. (2020).** Dual polarimetric radar vegetation index for crop growth monitoring using sentinel-1 SAR data. *Remote Sensing of Environment*. https://doi.org/10.1016/j.rse.2020.111954
15. **Bhogapurapu, N., Dey, S., Bhattacharya, A., Mandal, D., Lopez-Sanchez, J. M., McNairn, H., Lopez-Martinez, C., & Rao, Y. S. (2021).** Dual-polarimetric descriptors from Sentinel-1 GRD SAR data for crop growth assessment. *ISPRS Journal of Photogrammetry and Remote Sensing*, 178, 20–35. https://doi.org/10.1016/j.isprsjprs.2021.05.013
16. **Lee, S. J., Choi, C., Kim, J., et al. (2023).** Estimation of high-resolution soil moisture in Canadian croplands using deep neural network with Sentinel-1 and Sentinel-2 images. *Remote Sensing*, 15(16), 4063. https://www.mdpi.com/2072-4292/15/16/4063
17. **Ibrahim, G. R. F., Rasul, A., & Abdullah, H. (2023).** Assessing how irrigation practices and soil moisture affect crop growth through monitoring Sentinel-1 and Sentinel-2 data. *Environmental Monitoring and Assessment*. https://link.springer.com/article/10.1007/s10661-023-11871-w

### Soil Fertility & Machine Learning Roadmap

18. **Zhang, W., Zhu, L., Zhuang, Q., et al. (2023).** Mapping cropland soil nutrients contents based on multi-spectral remote sensing and machine learning. *Agriculture*, 13(8), 1592. https://www.mdpi.com/2077-0472/13/8/1592
19. **Zayani, H., Fouad, Y., Michot, D., et al. (2023).** Using machine-learning algorithms to predict soil organic carbon content from combined remote sensing imagery and laboratory vis-NIR spectral datasets. *Remote Sensing*, 15(17), 4264. https://www.mdpi.com/2072-4292/15/17/4264
20. **Winzeler, H. E., Mancini, M., Blackstock, J. M., et al. (2024).** Vegetation masking of remote sensing data aids machine learning for soil fertility prediction. *Remote Sensing*, 16(17), 3297. https://www.mdpi.com/2072-4292/16/17/3297
21. **Geng, J., Tan, Q., Zhang, Y., et al. (2024).** Leveraging remote sensing-derived dynamic crop growth information for improved soil property prediction in farmlands. *Remote Sensing*, 16(15), 2731. https://www.mdpi.com/2072-4292/16/15/2731
22. **Atnurkar, A., Ramadas, M., & Parwin, R. (2026).** High-resolution surface soil moisture estimation over tropical agricultural land leveraging Sentinel-2 products and neural networks. *Journal of Earth System Science*. https://link.springer.com/article/10.1007/s12040-026-02972-4
23. **Nazari, S., Ayoubi, S., Rostaminia, M., et al. (2026).** Soil Fertility Assessment by Integrating Optimized Vis–NIR Spectroscopy, Sentinel-2 Imagery, DEM-Derived Variables, and Machine Learning. *Communications in Soil Science and Plant Analysis*. https://www.tandfonline.com/doi/abs/10.1080/00103624.2026.2765528
