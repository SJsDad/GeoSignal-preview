---
layout: default
title: Release Notes
description: Geometry analysis, optical models and measurement validation across GeoSignal releases
permalink: /release-notes/
lang: en
---

# Release Notes

Three releases trace the development of the optical engine. GeoSignal implemented Abbe imaging in v0.4, verified full-rank Hopkins/SOCS against Abbe under matched illumination in v0.9, and adopted a reduced-mode SOCS engine for local research in v0.14.1 after evaluating speed and measurement error.

## Versions

| Version | Technical contribution |
| --- | --- |
| [v0.1]({{ '/release-notes/v0.1/' | relative_url }}) | Local width and spacing checks |
| [v0.2]({{ '/release-notes/v0.2/' | relative_url }}) | A Flask preview for layout review |
| [v0.3]({{ '/release-notes/v0.3/' | relative_url }}) | Edge-based rules and layout density |
| [v0.4]({{ '/release-notes/v0.4/' | relative_url }}) | Abbe imaging for local layout regions |
| [v0.5]({{ '/release-notes/v0.5/' | relative_url }}) | Layout-reader comparison and the Render demo |
| [v0.6]({{ '/release-notes/v0.6/' | relative_url }}) | Native geometry checks in KLayout |
| [v0.7]({{ '/release-notes/v0.7/' | relative_url }}) | Lower memory use in Abbe imaging |
| [v0.8]({{ '/release-notes/v0.8/' | relative_url }}) | Through-focus imaging and process windows |
| [v0.8.1]({{ '/release-notes/v0.8.1/' | relative_url }}) | A faster focus and dose comparison |
| [v0.9]({{ '/release-notes/v0.9/' | relative_url }}) | Abbe and Hopkins/SOCS cross-validation |
| [v0.10]({{ '/release-notes/v0.10/' | relative_url }}) | Design gauges and relative-dose calibration |
| [v0.11]({{ '/release-notes/v0.11/' | relative_url }}) | Sampling error in optical images and contours |
| [v0.12]({{ '/release-notes/v0.12/' | relative_url }}) | A bilingual 6f ray and wave simulator |
| [v0.12.1]({{ '/release-notes/v0.12.1/' | relative_url }}) | Fixed design gauges for dose calibration |
| [v0.12.2]({{ '/release-notes/v0.12.2/' | relative_url }}) | Exact-area rasterization for Manhattan masks |
| [v0.12.3]({{ '/release-notes/v0.12.3/' | relative_url }}) | Boundary sampling for circular illumination |
| [v0.13]({{ '/release-notes/v0.13/' | relative_url }}) | Spatial indexing and calibrated imaging on Render |
| [v0.14.0]({{ '/release-notes/v0.14.0/' | relative_url }}) | ROI-aware selection for width and spacing review |
| [v0.14.1]({{ '/release-notes/v0.14.1/' | relative_url }}) | Hopkins/SOCS for the local research engine |

Early milestones draw on preserved development records. Performance and accuracy figures apply to the examples and model conditions stated in each release.

[Layout examples]({{ '/demo/' | relative_url }}) · [Method]({{ '/method/' | relative_url }}) · [Model scope]({{ '/notes/research/geosignal-scope/' | relative_url }})
