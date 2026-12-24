# Fly up Cataract Gorge in 3D

A line drawn in Launceston from the Tamar basin, under Kings Bridge and up the South Esk River through Cataract Gorge to the First Basin, then flown in [Plotlay](https://www.getplotlay.com)'s 3D view with Fly along, 60 m over the water, and it ends higher, looking down on the First Basin. The place round it, a kilometre round, is built from open data with Any place in 3D and exported as GeoJSON, GLB and 3D Tiles. **Live version, with the video:** [getplotlay.com/showcase/launceston-gorge-3d](https://www.getplotlay.com/showcase/launceston-gorge-3d/)

| The route drawn on the map | The launch |
|---|---|
| ![The Line tool's red line up the South Esk with Start and End pins](visuals/route_drawn.jpg) | ![Plotlay's 3D view taking off over the Tamar basin towards Kings Bridge](visuals/route_launch.jpg) |

**1.6 km of river drawn with the Line tool, a pin at each end, then flown at 60 m.** The place: 1,564 buildings and 3,105 trees on the shape of the ground. Building it took 1.5 s on the live app (median of 7 runs, 1.4 to 1.7 s).

[![Open in Plotlay](https://img.shields.io/badge/Open_in-Plotlay-1d4f91)](https://app.plotlay.io/?example=launceston-gorge-3d&as=client)

## What's here

| File | What |
|---|---|
| [`data/Cataract-Gorge-Launceston-buildings.geojson`](data/Cataract-Gorge-Launceston-buildings.geojson) | Every building's outline with `height_m`, where the height came from and `ground_m`, and the trees as points (1.1 MB) |
| [`data/Cataract-Gorge-Launceston-city.glb`](data/Cataract-Gorge-Launceston-city.glb) | One glTF binary model: buildings with windows, trees and the ground (17.9 MB) |
| [`data/Cataract-Gorge-Launceston-3d-tiles.zip`](data/Cataract-Gorge-Launceston-3d-tiles.zip) | A 3D Tiles 1.1 tileset placed on the earth (unzip, open `tileset.json` in CesiumJS, ArcGIS or Unreal) (42.8 MB) |
| [`data/route.geojson`](data/route.geojson) | The drawn route up the South Esk and its Start and End pins |
| [`data/timings.json`](data/timings.json) | The build times measured on the live app |
| [`visuals/`](visuals) | The route drawn and the launch, the finish over the First Basin, the place in four looks, the gorge in the Realistic look, and the video: the route drawn, then flown (`gorge_1x1.mp4`) |

## Read it carefully

- Buildings show only where OpenStreetMap maps them; much of the hillside housing round the gorge is not mapped yet.
- 99% of building heights are estimates (no height in OpenStreetMap); the GeoJSON says which.
- Windows, colours, rock and most trees are drawn by rule, not surveyed. Paterson Bridge and Kings Bridge are our own models at their published spans. The ground is bare earth.
- Heights in the 3D Tiles are above the ellipsoid as the terrain gives them, without a geoid correction; see the README inside the zip.
- OpenStreetMap as served by Plotlay's tiles on 2026-11-28.

## Make your own

Open [app.plotlay.io/?start=place](https://app.plotlay.io/?start=place), pick a place and a radius, build it. To fly a route: close the 3D view, draw a line with the Line tool and drop a pin at each end, then open 3D and press Fly along; tick "End higher, looking down on the finish" for the ending in the video. Export > 3D Tiles, City GLB or GeoJSON in the 3D view.
