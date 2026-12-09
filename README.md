# sar-mosaic

## ▶ Watch the videos: https://alphabluesun-creator.github.io/sar-mosaic/

The videos play directly on that page (nothing to install, no account). Or open one on its own:

- [One radar pass, north of the Saguenay to the St. Lawrence](https://alphabluesun-creator.github.io/sar-mosaic/videos/single-pass-saguenay-2026-11.mp4) (21 s)
- [Lac Saint-Jean to Montréal](https://alphabluesun-creator.github.io/sar-mosaic/videos/lac-saint-jean-to-montreal-2026-11.mp4) (30 s)
- [How each one sees: sunlight against the radar's own signal](https://alphabluesun-creator.github.io/sar-mosaic/videos/optical-vs-radar-cartoon-2026-11.mp4) (30 s, a cartoon; [without text](https://alphabluesun-creator.github.io/sar-mosaic/videos/optical-vs-radar-cartoon-2026-11-notext.mp4))
- [Trois-Rivières](https://alphabluesun-creator.github.io/sar-mosaic/videos/trois-rivieres-2026-11.mp4) (30 s)

Radar and optical, side by side: RADARSAT Constellation Mission (RCM) radar beside Sentinel-2 optical over
Québec, November 2026. The page is published with GitHub Pages from this repository's `main` branch
(`index.html`, `videos/`, `posters/`).

Code from the SAR mosaic work may be added here later.

## 🔍 Image search: https://alphabluesun-creator.github.io/sar-mosaic/search/

Tap a place on the map: the newest images over it from Sentinel-1, Sentinel-2, NISAR, BIOMASS,
Landsat 8/9, MODIS/VIIRS and SWOT, each with its quick look, footprint and download links. `…/search/#45.5,-73.6` opens it on a place.

Or draw a box (two taps) and keep only the images that lie at least X % inside it, or the passes that
cover at least Y % of it (a pass's frames, tiles or bursts over the box joined); every result shows
both shares. `…/search/#box=-74.2,45.3,-73.4,45.8&covers=90` opens a box search.

"quick look as KMZ" saves a quick look placed on the map, with its footprint, for Google Earth. It is
offered only where the quick look's place is known: Sentinel-2, Landsat and MODIS/VIIRS exactly (the
image is inside the file), Sentinel-1 from ASF's quick look (linked, as ASF does not let a web page copy
it; most are drawn north-up on a UTM grid and placed exactly, a few are in the radar's own geometry and
placed approximately, and the file says which), and BIOMASS from ESA's public quick look (inside the
file; L2A north-up on its latitude/longitude box, L1 in the radar's own geometry pinned on the
footprint's corners, about 0.4 km against L2A).

It is one HTML file (`search/index.html`) and runs entirely in the browser: each archive is asked
directly, nothing runs on a server, and nothing is installed. Some downloads ask for the archive's
own login: NASA Earthdata (Sentinel-1, NISAR, SWOT, MODIS/VIIRS) opens its sign-in page; BIOMASS
files are a manual download on ESA's MAAP Explorer (the page links it and names the product).
Nothing is typed into the page itself.

- **RCM** is not available on the page for now: search and order RCM on the
  [EODMS website](https://www.eodms-sgdot.nrcan-rncan.gc.ca/index-en.html).
- **BIOMASS does not image North America or Europe** (its radar is switched off there); the page
  says so rather than "nothing found".

## 📡 A radar pass over Drayton Valley: https://alphabluesun-creator.github.io/sar-mosaic/drayton-valley/

A RADARSAT Constellation Mission satellite on its own orbit around a 3D Earth: the radar switches on
before sunrise and images Drayton Valley, Alberta, then the view zooms onto the picture
(RCM-1, 11 November 2026; [the video on its own](https://alphabluesun-creator.github.io/sar-mosaic/videos/radar-orbit-drayton-valley-2026-11.mp4), 46 s).

## 🛰 Orbit Rescue: https://alphabluesun-creator.github.io/sar-mosaic/orbit-rescue/

A small orbital mechanics game. A rocket launches a satellite, but its upper stage shuts down early and
leaves it in the wrong orbit: turn the satellite, fire its engine and use time warp to park it on the
dotted target orbit, 2,000 km up. Three missions (too slow, wrong angle, too fast), real Newtonian
gravity, and a flight director that gives hints. Keyboard or on-screen buttons; works on a phone.

It is one HTML file (`orbit-rescue/index.html`) and runs entirely in the browser.

## Credits

- RADARSAT Constellation Mission Imagery © Government of Canada (2026). RADARSAT is an official mark of the
  Canadian Space Agency. Used under the
  [RCM Public User License Agreement](https://www.asc-csa.gc.ca/eng/satellites/radarsat/access-to-data/public-user-license-agreement.asp).
- Contains modified Copernicus Sentinel data (2026).
- The image search draws each provider's own quick looks and links its files: Copernicus Sentinel data
  (ESA), BIOMASS (ESA), NISAR (NASA/ISRO, ASF DAAC), SWOT (NASA/CNES, PO.DAAC), MODIS/VIIRS (NASA GIBS),
  Landsat (USGS, via Microsoft Planetary Computer), RCM (credit above). Base maps © OpenStreetMap contributors and Esri. Not endorsed by any of these providers.
- The Drayton Valley video's Earth: NASA Earth Observatory, Blue Marble Next Generation.
- Orbit Rescue's Earth by day and by night: NASA Blue Marble and Black Marble imagery.
