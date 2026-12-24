# Field analysis

[Español](README.es.md)

Web platform to understand a rural property from open data and satellite
analysis. The user looks up a field by its cadastral number, or draws it on the
map, and gets its soils, the risks of the terrain and a reading of its historical
productivity. Everything ends in a PDF report with its sources.

> This repository is a public description of a project of my own, with
> screenshots of the user flow. The source code is not published.

## The problem

Farmers, agronomists and consultants need answers about a field: *What are the
soils? Where does it yield best? How did it do in dry years? Does it rain less
than before?* The answers are spread across public agencies, satellite services
and digital models. Putting them together means going through map viewers, tables
and PDFs, and in the countryside, with a poor signal, it never quite gets done.

The platform brings it all together in one screen and one report, so the question
no longer takes an afternoon.

## The user flow

1. **Open the map.** A topographic map of Uruguay with the reference layers
   (cadastral parcels, watercourses, roads).
2. **Mark the field.** Look up a cadastral parcel, or draw the perimeter with a
   polygon tool. Either way, the area, centroid and bounding box are computed
   instantly.
3. **See the data.** A side panel shows the CONEAT soils (Uruguay's soil
   productivity classification) with their groups and suitability, the risks
   (erosion, waterlogging) by zone, and a productivity estimate based on fifteen
   years of satellite indices compared with the neighboring fields.
4. **Export.** A PDF report with the user's branding, the map of the field, the
   soil tables, the productivity charts and the source of each figure.

## Screenshots

### Analysis of a parcel

![Analysis of parcel 1234, Durazno](docs/screenshots/01-analisis.jpg)

A 28.4 ha rural parcel in Durazno. On the left, the cadastral summary and the
**CONEAT soils**: a productivity index of 82 (18% below the country's average),
made up of 71% group 8.02a (index 57) and 29% group D10.1 (index 144). In the
bottom panel, the field's **satellite productivity** against the fields in the
area: an index of 103, so it yields 3% more than the area; fifteen years of
greenness with their dispersion bands; the map of zones inside the field (even
across the high ground; the lowlands, 52%, get waterlogged and are left out of
the average); and its seasonality compared with the area.

### Country coverage

![Map of Uruguay with CONEAT soils](docs/screenshots/02-pais.jpg)

The layer panel, with the CONEAT soils turned on over the whole of Uruguay. There
are seven layers: rural parcels, roads, streams, points of interest, land cover
of the field, productivity zones and CONEAT soils, each with its own opacity
control.

### Field detail

![Detail of what is in the field](docs/screenshots/03-detalle.jpg)

Further down on the same parcel, the **"What is in the field"** section: the
polygon colored by land use, from Dynamic World and ESA WorldCover. This parcel
is 100% open field (pasture, natural grassland or cropland). Relevant
surroundings are marked too, in this case an unnamed body of water 50 m away,
which helps with management and risk decisions.

> The product's branding was replaced with a neutral one in the screenshots.
> Parcel 1234 and the CONEAT data are in the public domain.

## Architecture

```
┌──────────────────────┐         ┌──────────────────────┐
│   Web (React + TS)   │         │                      │
│   MapLibre GL        │ ──REST──▶   API (.NET)         │
│   Terra Draw         │         │   Authentication     │
│   Turf.js            │         │   Parcels / CONEAT   │
│   jsPDF (report)     │         │                      │
└──────────────────────┘         └────────┬─────────────┘
                                          │
                                          │ POST /productivity
                                          │ (field as GeoJSON)
                                          ▼
                                 ┌──────────────────────┐
                                 │   GEE service (Py)   │
                                 │   Earth Engine       │
                                 │   MODIS · Sentinel-2 │
                                 │   CHIRPS · WorldCover│
                                 └──────────────────────┘
```

Three pieces, each with its own responsibility:

**The web client** handles all the interaction with the map, the polygon drawing,
the geometry (area, centroid, bounding box) and the PDF, in the browser. It does
not ask the backend for anything it can solve with the libraries it has already
loaded.

**The .NET API** guards the access and is the gateway to the public data. It
handles authentication, parcel search and the CONEAT layers, and orchestrates the
request to the satellite service. It caches what is worth caching: what rarely
changes (parcels, catalogs) lives longer in the cache than the satellite results.

**The Earth Engine service in Python** is the most expensive piece. It is isolated
in its own service, never exposed to the browser, because it runs under a service
account with limited permissions. It takes the field as GeoJSON, does the
computation in Earth Engine and returns only numbers and a compact grid. No
satellite image is stored.

## The productivity estimate

The satellite service combines several sources to give an honest reading:

- **Historical greenness (MODIS, 15 years).** NDVI from the MOD13Q1 product at
  250 m, filtering out low-quality pixels. Fifteen years are enough to see good
  and bad cycles, droughts included, at a reasonable cost.
- **Comparison with the area.** A 5 km ring around the field, but only its open
  field cells (grassland or cropland, according to ESA WorldCover). Otherwise
  woodland, plantations, water or towns would distort the comparison.
- **Rainfall.** CHIRPS pentads (5 km) by crop year, against the 1991–2020 normal.
  It separates dry years from years that were bad for another reason.
- **Zones inside the field.** Yearly peak greenness (90th percentile of
  Sentinel-2 NDVI, with *Cloud Score+*) over the last five years. Each year is
  compared with the rest of the same field, so a crop rotation does not skew the
  result.
- **Zones that do not produce or get waterlogged.** Woodland, water, buildings,
  roads and lowlands (detected with the Copernicus elevation model and Dynamic
  World) are marked separately, so they do not distort the average.

The result is a smoothed map with a continuous gradient of relative yield, plus
yearly tables of rainfall and greenness.

## Technical decisions worth making

- **All the geometry on the client.** Area, centroid and bounding box are computed
  with Turf in the browser. There is no round trip for every vertex the user moves.
- **The client makes the PDF report.** jsPDF with a custom brand band. A PDF server
  was too much for the usage pattern: a user makes one report and comes back hours
  later.
- **Earth Engine behind its own service.** The browser never gets Earth Engine
  tokens. The Python service is the only one that sees them and the only one that
  calls Earth Engine. The service account has the minimum permissions.
- **No satellite images at rest.** No raster is stored. The service returns numbers
  and a small grid, and the browser draws it. This lowers storage costs and avoids
  image licensing problems.
- **PWA.** Installable as an app, with its own theme and splash screen. In rural
  areas with a poor connection, not having to download the app again every time is
  the difference between using it and not.

## Stack

| Layer | Tools |
|---|---|
| Web | React 19, TypeScript, Vite, MapLibre GL, Terra Draw, Turf.js, jsPDF, Radix UI, Tailwind, Sonner, React Router, PWA |
| API | .NET, REST, HTTP-only cookie authentication |
| Satellite service | Python, Google Earth Engine, internal HTTP server, service account |
| Public data | Cadastre (parcels), CONEAT (soils), IDE Uruguay (base cartography) |
| Satellites | MODIS (MOD13Q1), Sentinel-2 (Cloud Score+), CHIRPS (rainfall), ESA WorldCover, Dynamic World, Copernicus DEM |
| Deployment | Docker Compose, Caddy (automatic HTTPS), bash publishing script |

## The process

This was a long project, built in stages:

1. **Understand the domain.** Talk to agronomists and farmers to learn what
   information they look for and how hard it is to get. The result was a short list
   of questions the platform has to answer well.
2. **First prototype.** A viewer with the parcel and CONEAT, nothing else. Enough
   to check that people use it. No backend at first: open data loaded by hand.
3. **Drawing and measuring.** The "draw my field" mode, with Terra Draw and Turf.
   This was the first time the app did something the public viewers cannot do.
4. **Satellite analysis.** The most ambitious piece. First a proof of concept in an
   Earth Engine notebook, then the move to an HTTP service and its integration with
   the API.
5. **PDF report and branding.** A printable document, with the user's branding, that
   sums up what they saw on the screen.
6. **PWA and continuous deployment.** Make the app installable, and make sure a
   reload in the field does not lose the work in progress.

## What is not in this repository

The source code, client data, the credentials of the satellite services and the
product's identifiers. If you need to evaluate the work in more depth (code,
specific decisions, tests, technical debt), contact me and we can arrange it.

## Contact

nachofagian@gmail.com
