# 🗺️ 30 Day Map Challenge 2026

## One Map That Grows

**One application. 30 days. 30 mapping experiments.**

![ArcGIS Maps SDK for JavaScript 5.x](https://img.shields.io/badge/ArcGIS_Maps_SDK_for_JavaScript-5.x-0079c1)
![November 2026](https://img.shields.io/badge/November-2026-555555)
![30 experiments](https://img.shields.io/badge/Experiments-30%2F30-238636)

For the 2026 [#30DayMapChallenge](https://30daymapchallenge.com/), I explored a different mapping theme each day using the ArcGIS Maps SDK for JavaScript. Instead of starting from scratch every morning, I began with an interactive map of technology landmarks and expanded it throughout November, adding new visualizations, interactions, stories and eventually standalone mapping games.

The project started with SDK 5.1 and incorporated 5.2 during the challenge, with an emphasis on map components, recent SDK capabilities and creative, reusable web mapping examples.

## 🎮 Play the maps

Want to try an experiment without setting up a developer account or editing code? Start with these hosted games:

| Experiment | What to do | Play |
| --- | --- | --- |
| Day 25: Draw It From Memory | Draw a geographic shape from memory and see how closely it matches the original. | [Play the game](https://map-from-memory.netlify.app/) |
| Day 27: The Billion People Challenge | Select geographic features to take on a population-based mapping challenge. | [Play the game](https://billion-people-challenge.netlify.app/) |

## 📅 All 30 experiments

Days 1–22 were originally shared on CodePen. Beginning on Day 23, I moved the growing project to GitHub. Some later experiments are standalone experiences rather than cumulative versions of the application.

The SDK column identifies the API, component or development technique explored; not every technique listed was newly introduced in 5.1 or 5.2. Beta features are marked where identified.

| Day | Theme | Experiment | SDK feature / technique | Code | Live demo |
| :--: | --- | --- | --- | --- | --- |
| 01 | Points | The Web Has an Address | `fetchPopupFeatures()`, `FeatureLayer`, Newspaper basemap | [CodePen](https://codepen.io/editor/cyatteau/pen/01a19d23-37b4-77a1-901a-db18172816db) |   |
| 02 | Lines | The First Message | `CIMSymbolAnimationMoveAlongLine` (5.1, beta) | [CodePen](https://codepen.io/editor/cyatteau/pen/01a19dd0-0d0b-7f43-bbdd-c27d0779d9ec) |   |
| 03 | Polygons | The Radius of Innovation | Rectangular `hitTest()` (5.1, beta) | [CodePen](https://codepen.io/editor/cyatteau/pen/01a1a337-2ea9-76d4-9da7-ec12a75fa8c1) |   |
| 04 | Clusters | Where Ideas Cluster | `featureReduction` clustering | [CodePen](https://codepen.io/editor/cyatteau/pen/01a1a7bb-a5dc-72d8-a22d-611668a14317) |   |
| 05 | Senses: Sight | Seeing the Light | `visualizeSunlight` (5.1) | [CodePen](https://codepen.io/editor/cyatteau/pen/01a1ae38-9586-7d1a-a4f1-a8983c6ff0f7) |   |
| 06 | Vintage | The Web, Postmarked | `alternateSymbols` (5.1) | [CodePen](https://codepen.io/editor/cyatteau/pen/01a1b21b-85cc-74e7-a627-69958af91b2a) |   |
| 07 | 10 minute map | Small Map, Big Idea | Client-side `FeatureLayer` | [CodePen](https://codepen.io/editor/cyatteau/pen/01a1c121-122c-75f0-b2d6-a1a6774ebe75) |   |
| 08 | Utopia | The Valley We Could Build | Swipe comparison | [CodePen](https://codepen.io/editor/cyatteau/pen/01a1c148-cc12-77f3-93df-c18c81d4f7ee) |   |
| 09 | Urban-rural | Where the Grid Gives Way | Elevation Profile component | [CodePen](https://codepen.io/editor/cyatteau/pen/01a1c175-1cb7-763e-a907-a9b2dd07b929) |   |
| 10 | Prompting only | Four Words. One Map. | AI-assisted development and animated feature reveal | [CodePen](https://codepen.io/editor/cyatteau/pen/01a1c67d-ba0b-7bbc-8de7-69293bc823e4) |   |
| 11 | Senses: Sound | Can You Hear the Web? | 2D label callouts (5.2) | [CodePen](https://codepen.io/editor/cyatteau/pen/01a1d090-2bad-771d-b9cb-1bd1ef64bdbc) |   |
| 12 | Power | Power to the People | `SketchLayer` (5.2, beta) | [CodePen](https://codepen.io/editor/cyatteau/pen/01a1d0a1-47cb-7c6c-b048-83b6974e3541) |   |
| 13 | Interactions | Draw Your Connections | `ScreenPolygon` support in `hitTest()` (5.2) | [CodePen](https://codepen.io/editor/cyatteau/pen/01a1d54f-a88f-704f-bf6e-39b4d3ec93fb) |   |
| 14 | Borgesian map | The Map That Ate the World | Rich text formatting for 2D labels (5.2) | [CodePen](https://codepen.io/editor/cyatteau/pen/01a1e496-2912-7d5c-8103-d5b5616bd94a) |   |
| 15 | Inside out | The Wrong Side of the Map | Spatial filtering with `FeatureLayerView.highlight()` (5.2) | [CodePen](https://codepen.io/editor/cyatteau/pen/01a1e496-47cd-7d21-9907-77da838f9948) |   |
| 16 | Collaborative map | Two People. One NYC. | Feature symbology and interactive reveal | [CodePen](https://codepen.io/editor/cyatteau/pen/01a1e496-4ed8-7d69-8ecf-ee7da8fdabe5) |   |
| 17 | Light & dark | After Dark, the Web Glows | Global illumination (beta), emissive materials and glow (5.2) | [CodePen](https://codepen.io/editor/cyatteau/pen/01a1ef80-7dca-7a47-9ca8-53cd334cac56) |   |
| 18 | NULL | The Missing Years | SQL `IS NULL`, `CIMPointSymbol` halos | [CodePen](https://codepen.io/editor/cyatteau/pen/01a1efa1-bafd-7c22-bd90-15cf0c95e5fc) |   |
| 19 | Senses: Smell | Follow Your Nose | `CIMGeometricEffectCircularSector` | [CodePen](https://codepen.io/editor/cyatteau/pen/01a1f986-13cf-72e9-8999-a5c1c9606bfc) |   |
| 20 | Hexagons | Hex Appeal | Time Bar component (5.2), temporal hexbin aggregation | [CodePen](https://codepen.io/editor/cyatteau/pen/01a1f989-9751-738c-8099-c1a3cda2ab55) |   |
| 21 | OpenStreetMap | Built by Everyone | GeoJSON sources in `VectorTileLayer` (5.2) | [CodePen](https://codepen.io/editor/cyatteau/pen/01a209ca-cdea-71e7-b44a-f579eec9e30d) |   |
| 22 | Projections | Same Planet, Different Shapes | Self-describing geometry operator exports: `projectExecute()`, `areaExecute()` (5.2) | [CodePen](https://codepen.io/editor/cyatteau/pen/01a20e69-3ed6-7c34-8a4e-198f694e6846) |   |
| 23 | Senses: Taste | The City You Can Taste | `CIMPointSymbol` halo support | [HTML](day23.html) |   |
| 24 | Network | The Network Effect | `FeatureFilter` (5.2 spotlight) | [HTML](day24.html) |   |
| 25 | Is this a map? | Draw It From Memory | Geometry intersection and area; `projectExecute()`, `areaExecute()` (5.2) | [HTML](day25.html) | [Play](https://map-from-memory.netlify.app/) |
| 26 | Water | The Disappearing Sea | Standalone `arcgis-time-bar` component (5.2), satellite image switching | [HTML](day26.html) | [Try the app](https://app.netlify.com/projects/the-disappearing-sea/)  |
| 27 | New tool | The Billion People Challenge | Selection Toolbar and Selection List components (5.2) | [HTML](day27.html) | [Play](https://billion-people-challenge.netlify.app/) |
| 28 | Senses: Feeling | Postmarked | `FeatureFilter` support in `FeatureLayerView.highlight()` (5.2) | [HTML](day28.html) |   |
| 29 | Raster | Soundings | Raster cell exploration and elevation profiles with a 5.2 map explorer | [HTML](day29.html) | [Try the app](https://app.netlify.com/projects/raster-quest/)  |
| 30 | Pen & paper | The Last Line Is Yours | `SketchLayer` (beta), Sketch component and printable map output (5.2) | [HTML](day30.html) | [Try the app](https://app.netlify.com/projects/map-to-paper/)  |

## 📸 Map gallery

<!-- Add original screenshots or GIFs to screenshots/ using filenames day01.png through day30.png. Uncomment these gallery rows only after the corresponding assets are committed. Add more rows for the remaining days. The commented markup intentionally avoids broken images. -->

<!--
| Day 05: Seeing the Light | Day 13: Draw Your Connections | Day 17: After Dark, the Web Glows |
| :---: | :---: | :---: |
| ![Sunlight and shadow duration](screenshots/day05.png) | ![Interactive connection drawing](screenshots/day13.png) | ![Illuminated 3D scene](screenshots/day17.png) |
| Day 20: Hex Appeal | Day 25: Draw It From Memory | Day 29: Soundings |
| ![Noise reports aggregated into hexagons](screenshots/day20.png) | ![Geographic drawing game](screenshots/day25.png) | ![Raster elevation game](screenshots/day29.png) |
-->

## 🧰 Explore by developer topic

| Interested in... | Start with |
| --- | --- |
| Feature layers, popups and clustering | Days 1, 4, 7 |
| Symbol animation and cartographic styling | Days 2, 6, 18, 19, 23 |
| 3D scenes, sunlight and illumination | Days 5, 17 |
| Map components | Days 8, 9, 20, 26, 27, 30 |
| Spatial interaction, filtering and selection | Days 3, 13, 15, 24, 27, 28 |
| Geometry operators and projections | Days 22, 25 |
| Labeling and visual storytelling | Days 11, 14, 16 |
| Time-based visualization | Days 20, 26 |
| Open data and vector tiles | Day 21 |
| Raster exploration | Day 29 |
| Sketching and printable maps | Days 12, 30 |
| Gamification | Days 25, 27, 29 |

## 🛠️ Built with

- [ArcGIS Maps SDK for JavaScript](https://developers.arcgis.com/javascript/) (5.1 and 5.2)
- [ArcGIS Map Components](https://developers.arcgis.com/javascript/latest/components/)
- [Calcite Design System](https://developers.arcgis.com/calcite-design-system/)
- HTML, CSS and vanilla JavaScript
- CodePen, GitHub and Netlify

## 💻 Run locally

The GitHub examples are single HTML files containing the markup, styles and application logic. No npm installation or build step is required.

1. Clone the repository:

   ```bash
   git clone https://github.com/cyatteau/30-day-map-challenge-2026.git
   cd 30-day-map-challenge-2026
   ```

2. If the example uses secured ArcGIS services, create an API key through [ArcGIS Location Platform](https://location.arcgis.com/) and replace the API key placeholder in the example. Restrict credentials to the required services and allowed referrers; never commit a private credential.
3. Start a local development server. For example, with Python 3 installed:

   ```bash
   python -m http.server 8000
   ```

4. Open `http://localhost:8000/day23.html` or the HTML file you want to explore. Alternatively, open the folder with your preferred local development server.

An internet connection is needed for examples that load the SDK, online layers or basemaps. Some standalone games can run without an API key. For CodePen examples, open the editor and follow the authentication instructions in the code where applicable.

## 📚 Developer resources

- [ArcGIS Maps SDK for JavaScript documentation](https://developers.arcgis.com/javascript/)
- [SDK release notes](https://developers.arcgis.com/javascript/latest/release-notes/)
- [SDK samples](https://developers.arcgis.com/javascript/latest/sample-code/)
- [Calcite Design System](https://developers.arcgis.com/calcite-design-system/)
- [ArcGIS Location Platform](https://location.arcgis.com/)
- [Official 30 Day Map Challenge](https://30daymapchallenge.com/)

## 🙌 About this project

Created by **Courtney Yatteau**, Developer Advocate at Esri, as part of the November 2026 #30DayMapChallenge.

The goal was to make web mapping approachable, explore new SDK functionality through practical experiments, and share ideas that other developers can build on. Thanks to the mapping community for the inspiration throughout the month!

[GitHub](https://github.com/cyatteau) · [CodePen](https://codepen.io/cyatteau) · [LinkedIn](https://www.linkedin.com/in/courtneyyatteau/)

Happy coding!
