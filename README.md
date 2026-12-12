# RGB Land-Cover Classification

RGB land-cover classification plugin (Module 8) for the Aerial Analytics Platform. It classifies visible land-cover types from standard RGB aerial imagery with a DeepLabV3+ semantic-segmentation model, using a `resnet101` or `xception` encoder. No multispectral sensor is needed.

- **Plugin ID:** `rgb-landcover-classification`
- **Category:** `land_cover`
- **Runtime:** Rust binary (`bin/rgb-landcover-classification`); the Python sources are the earlier implementation and the model tooling
- **Platform module:** Module 8

[![Rust](https://img.shields.io/badge/Rust-2021-8B0000?style=for-the-badge&logo=rust&logoColor=white)](https://rust-lang.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-model%20tooling-D2691E?style=for-the-badge&logo=pytorch&logoColor=white)](https://pytorch.org/)
[![ONNX](https://img.shields.io/badge/ONNX-optional%20feature-8B0000?style=for-the-badge&logo=onnx&logoColor=white)](https://onnx.ai/)
[![DeepLabV3+](https://img.shields.io/badge/DeepLabV3%2B-segmentation-D2691E?style=for-the-badge&logo=tensorflow&logoColor=white)](https://arxiv.org/abs/1802.02611)
[![Module 8](https://img.shields.io/badge/Module-8-8B0000?style=for-the-badge&logo=leaflet&logoColor=white)](https://github.com/Lambdasz/Aerial-Analytics-Platform)
[![Release](https://img.shields.io/github/v/release/Lambdasz/Aerial-Plugin-RGB-Landcover-Classification?style=for-the-badge&color=D2691E&label=release)](https://github.com/Lambdasz/Aerial-Plugin-RGB-Landcover-Classification/releases)
[![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-8B0000?style=for-the-badge&logo=opensourceinitiative&logoColor=white)](LICENSE.md)

## Table of Contents

<!-- prettier-ignore-start -->
<!-- TOC -->
* [RGB Land-Cover Classification](#rgb-land-cover-classification)
  * [Table of Contents](#table-of-contents)
  * [Model Requirement](#model-requirement)
  * [Classes](#classes)
  * [Contract](#contract)
  * [Features](#features)
  * [Backbones](#backbones)
  * [Build](#build)
  * [Model Tooling](#model-tooling)
  * [Sibling Plugins](#sibling-plugins)
  * [Copyright & License](#copyright--license)
  * [Contributors](#contributors)
<!-- TOC -->
<!-- prettier-ignore-end -->

## Model Requirement

This repository does not contain the model weights. The trained model (`deeplabv3plus_resnet101.onnx`, about 237 MB) is listed under `assets:` in `plugin.yaml`, hosted on [HuggingFace](https://huggingface.co/lambdaz2404/aerial-landcover-deeplabv3plus) with a copy on this repository's v1.1.0 release, and pinned by SHA-256. The Aerial Analytics Platform downloads it when you confirm in the Plugin Manager and passes its folder to the plugin as `AAP_PLUGIN_ASSETS_DIR`; the plugin looks there first, then at `weights_path` (default: `models/deeplabv3plus_resnet101.onnx`) in its own folder. The plugin never pretends that an untrained model is ready: inference exits with a structured failure when the weights are missing, and `--healthcheck` reports `unhealthy`.

The ONNX inference code sits behind the optional `onnx` cargo feature. Build with `--features onnx` to enable it.

## Classes

The model predicts five output classes. The class metrics stay fixed so the `plugin.yaml` `outputs` contract stays stable; any custom class is returned in `class_statistics.json`.

## Contract

```bash
# Rust binary (Module 2 entrypoint)
./bin/rgb-landcover-classification --healthcheck
./bin/rgb-landcover-classification --input payload.yaml --output result.yaml

# Python implementation (earlier version, same contract)
python main.py --healthcheck
python main.py --input payload.yaml --output result.yaml
python main.py --validate-parameters '{"backbone":"resnet101"}'
```

Outputs are `result.yaml`, `mask.png`, `boundary.geojson`, `class_statistics.json`, and (when `plots_json` is given) `plot_analysis.json` in `output_dir`. Payload and result follow the platform Module 2 execution contract. The plugin emits `PROGRESS:{json}` lines for the supervisor.

## Features

- **Auto-GSD resolution.** Uses explicit `gsd_m_per_px` when given; otherwise estimates the GSD from WGS84 `target.metadata.georeference.bounds` and the image size, or from camera optics metadata (`altitude`, `sensor_width_mm`, `focal_length_mm`).
- **AOI masking.** Supports GeoJSON `Polygon`, `MultiPolygon` (holes included) and `geojson_bbox`, in pixel coordinates or WGS84 `[longitude, latitude]` when `target.metadata.georeference` is present.
- **Contour boundary vectorisation.** Traces exact class contour polygons (holes included) into `boundary.geojson`, in pixel coordinates by default, or in WGS84/EPSG:4326 when georeferenced.
- **Plot-based land-cover analysis.** Pass a GeoJSON `FeatureCollection` or a list of named plot polygons through `plots_json` to get per-plot class composition, the dominant class, and a cross-plot comparison (`min_pct`, `max_pct`, `mean_pct`, `range_pct`, and rankings) in `plot_analysis.json`.

## Backbones

- `resnet101`: torchvision ResNet-101 encoder.
- `xception`: timm Xception encoder (`timm:xception41` by default).

Both need trained DeepLabV3+ weights that match the selected backbone and the five output classes.

## Install in the app

Download `rgb-landcover-classification-<version>-linux-x86_64.zip` from this repository's [releases](https://github.com/Lambdasz/Aerial-Plugin-RGB-Landcover-Classification/releases) and choose **Install plugin** in the Plugin Manager of the Aerial Analytics Platform. Then download the model from the plugin's details when the app asks.

## Build

```bash
# Rust plugin binary
cargo build --release --features onnx
mkdir -p bin
cp target/release/rgb-landcover-classification bin/
```

Without `--features onnx` the binary builds, and the health check reports the missing feature.

## Model Tooling

The Python sources are the model tooling and the earlier implementation of this plugin:

```bash
pip install -r requirements.txt
python export_onnx.py   # export a trained checkpoint to ONNX
python train.py         # train DeepLabV3+
```

`models/*.onnx` is gitignored because a weight file is larger than the GitHub file limit. Outside the app, put the weights at the path in `weights_path` or point `AAP_PLUGIN_ASSETS_DIR` at a folder holding `models/deeplabv3plus_resnet101.onnx`.

## Sibling Plugins

- [RGB Vegetation Detection](https://github.com/Lambdasz/Aerial-Plugin-RGB-Vegetation-Detection)
- [Vegetation Coverage Analytics](https://github.com/Lambdasz/Aerial-Plugin-Vegetation-Coverage-Analytics)
- [Vegetation Condition Analysis](https://github.com/Lambdasz/Aerial-Plugin-Vegetation-Condition-Analysis)
- [Tree Detection](https://github.com/Lambdasz/Aerial-Plugin-Tree-Detection)
- [Plugin Template](https://github.com/Lambdasz/Aerial-Plugin-Template)

## Copyright & License

Copyright © 2026 Lambdaz.

This plugin is licensed under the GNU General Public License v3.0 or later. See [LICENSE.md](LICENSE.md).

## Contributors

<p>
  <a href="https://github.com/muhammadzaini213" title="muhammadzaini213"><img src="https://avatars.githubusercontent.com/u/163093916?s=64&v=4" width="48" height="48" alt="muhammadzaini213"></a>
</p>

Everyone who contributed to this plugin is listed in its [contributors graph](https://github.com/Lambdasz/Aerial-Plugin-RGB-Landcover-Classification/graphs/contributors). Platform-wide credits are in the [organization profile](https://github.com/Lambdasz) and the [platform repository](https://github.com/Lambdasz/Aerial-Analytics-Platform/graphs/contributors).
