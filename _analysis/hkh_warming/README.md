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

30 years, as currently on the site:

```
python _analysis/hkh_warming/hkh_warming_map.py --nc path/to/era5_t2m_1996_2025.nc --shp path/to/hkh_bnd.shp
```

80 years, once downloaded (ERA5 starts in 1940):

```
python _analysis/hkh_warming/hkh_warming_map.py --nc path/to/era5_t2m_1946_2025.nc --shp path/to/hkh_bnd.shp --start 1946 --end 2025
```

Without `--start` and `--end`, it uses every complete year in the file.

If most of the map falls into one or two colour bands (likely over 80 years,
when the changes are larger), set the bands yourself:

```
... --levels 0,0.5,1,1.5,2,2.5,3,3.5,4
```

Then rebuild the site (`quarto render` or `quarto publish gh-pages`).

## What it writes (to `images/hkh-warming/`)

| File | Used on |
|---|---|
| `hkh-warming-home-light.png`, `hkh-warming-home-dark.png` | Home page (the page shows the dark one in dark mode) |
| `hkh-warming-full-light.png`, `hkh-warming-full-dark.png` | Research page, Global & Regional Climate Modelling |
| `_hkh-warming-caption.md` | Caption under the research-page map (included automatically) |
| `hkh-warming-alt.txt` | Alt text for the home map. **Paste it into `image-alt:` in `index.qmd`** |
| `hkh-warming-summary.json` | All the numbers: period, region average, per-site values |

## After switching to 80 years, also update

1. `image-alt:` in `index.qmd`: paste the new text from `hkh-warming-alt.txt`.
2. The sentence on the home page that says "over the past three decades"
   (in `index.qmd`).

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
