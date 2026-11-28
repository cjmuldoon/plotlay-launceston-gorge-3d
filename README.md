# Cataract Gorge in 3D

Cataract Gorge and the Launceston streets beside it, a kilometre round, built in 3D from open data in [Plotlay](https://www.getplotlay.com)'s Any place in 3D, and exported as GeoJSON, GLB and 3D Tiles. **Live version, with the flight up the gorge:** [getplotlay.com/showcase/launceston-gorge-3d](https://www.getplotlay.com/showcase/launceston-gorge-3d/)

![Looking up Cataract Gorge in Plotlay's 3D view](visuals/hero_16x9.jpg)

**1,564 buildings and 3,105 trees on the shape of the ground, built in 1.5 s** (median of 7 runs on the live app, 1.4 to 1.7 s).

[![Open in Plotlay](https://img.shields.io/badge/Open_in-Plotlay-1d4f91)](https://app.plotlay.io/?example=launceston-gorge-3d&as=client)

## What's here

| File | What |
|---|---|
| [`data/Cataract-Gorge-Launceston-buildings.geojson`](data/Cataract-Gorge-Launceston-buildings.geojson) | Every building's outline with `height_m`, where the height came from and `ground_m`, and the trees as points (1.1 MB) |
| [`data/Cataract-Gorge-Launceston-city.glb`](data/Cataract-Gorge-Launceston-city.glb) | One glTF binary model: buildings with windows, trees and the ground (17.9 MB) |
| [`data/Cataract-Gorge-Launceston-3d-tiles.zip`](data/Cataract-Gorge-Launceston-3d-tiles.zip) | A 3D Tiles 1.1 tileset placed on the earth (unzip, open `tileset.json` in CesiumJS, ArcGIS or Unreal) (42.8 MB) |
| [`data/timings.json`](data/timings.json) | The build times measured on the live app |
| [`visuals/`](visuals) | The picture above, the place in four looks, and Fly along up the South Esk into the gorge (`flight_16x9.mp4`) |

## Read it carefully

- Buildings show only where OpenStreetMap maps them; much of the hillside housing round the gorge is not mapped yet.
- 99% of building heights are estimates (no height in OpenStreetMap); the GeoJSON says which.
- Windows and colours are drawn by rule, not surveyed. The ground is bare earth.
- Heights in the 3D Tiles are above the ellipsoid as the terrain gives them, without a geoid correction; see the README inside the zip.
- OpenStreetMap as served by Plotlay's tiles on 2026-11-28.

## Make your own

Open [app.plotlay.io/?start=place](https://app.plotlay.io/?start=place), pick a place and a radius, build it, then Export > 3D Tiles, City GLB or GeoJSON in the 3D view.
