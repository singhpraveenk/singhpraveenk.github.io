# Hindu Kush Himalaya warming map

`hkh_warming_map.py` makes the warming map on the home page and the fuller
version on the Global & Regional Climate Modelling research page.

Quarto skips folders whose names start with `_`, so nothing in this folder is
published. Only the images the script writes to `images/hkh-warming/` are.

## What it needs

- An ERA5 2 m temperature NetCDF covering the HKH (60–110°E, 15–50°N is
  enough). Monthly averaged data is ideal; hourly or daily also works, but the
  file is larger.
- The ICIMOD HKH boundary shapefile (`hkh_bnd.shp` with its `.dbf`, `.shx`,
  `.prj` files).
- Python packages: `numpy scipy xarray netCDF4 geopandas shapely cartopy matplotlib`

```
pip install numpy scipy xarray netCDF4 geopandas shapely cartopy matplotlib
```

## Run it (from the website folder)

The site shows two periods from one 80-year ERA5 file, drawn on the same
colour scale so they can be compared: the long-term map (1946–2025) and the
last 30 years (1996–2025). Regenerate both with:

```
python _analysis/hkh_warming/hkh_warming_map.py --nc path/to/era5_t2m_1946_2025.nc --shp path/to/hkh_bnd.shp --start 1946 --end 2025 --levels=-0.2,0.2,0.5,1,1.5,2,2.5,3,4 --out images/hkh-warming
python _analysis/hkh_warming/hkh_warming_map.py --nc path/to/era5_t2m_1946_2025.nc --shp path/to/hkh_bnd.shp --start 1996 --end 2025 --levels=-0.2,0.2,0.5,1,1.5,2,2.5,3,4 --out images/hkh-warming-30yr
```

Keep `--levels` identical in both commands (write it with `=` because it
starts with a minus sign). When adding a new year (e.g. 2026), move both
`--end` values and the 30-year `--start` forward by one.

Then rebuild the site (`quarto render` or `quarto publish gh-pages`). The
home-page caption reads its numbers from the two `hkh-warming-summary.json`
files, so it updates by itself.

## What it writes (to the `--out` folder: `images/hkh-warming/` or `images/hkh-warming-30yr/`)

| File | Used on |
|---|---|
| `hkh-warming-home-light.png`, `hkh-warming-home-dark.png` | Home page (the switch and dark mode pick one) |
| `hkh-warming-full-light.png`, `hkh-warming-full-dark.png` | Research page, Global & Regional Climate Modelling |
| `_hkh-warming-caption.md` | Caption under the research-page map (included automatically) |
| `hkh-warming-alt.txt` | Alt text for the home map. **Paste it into `image-alt:` in `index.qmd`** |
| `hkh-warming-summary.json` | All the numbers: period, region average, per-site values |

## After changing the period, also update

1. `image-alt:` in `index.qmd` (the text the page shows before its script runs):
   paste the new text from `images/hkh-warming/hkh-warming-alt.txt`.
2. The switch labels ("Since 1946", "Last 30 years") and the fallback numbers in
   `includes/home-map-caption.html`, if the periods change.
3. The headings and intro sentence above the maps on the Climate Modelling page
   (`research/climate_modeling/index.qmd`).

## Method

- Yearly means are taken from the monthly data, using complete years only.
- Each grid cell gets an ordinary least-squares linear trend. "Change" is the
  trend × number of years (the NASA GISS map convention).
- Significance is a two-sided t-test on the slope (p < 0.05), not adjusted for
  autocorrelation.
- The region average is cos(latitude)-weighted over grid cells whose centre
  lies inside the ICIMOD boundary.
- Site values come from the nearest 0.25° grid cell. They describe the area
  around each site, not the exact spot.

Site positions and label placement are set at the top of the script
(`SITES`, `HOME_SITES`, `LABEL_POS`, `LABEL_POS_HOME`).

Data credit (required by the Copernicus licence, and already printed on the
maps): contains modified Copernicus Climate Change Service information; ERA5,
C3S/ECMWF. HKH boundary: ICIMOD.
