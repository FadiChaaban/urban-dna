# 🧬 Urban DNA

**A morphological fingerprint of any neighbourhood, built from OpenStreetMap building footprints.**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/FadiChaaban/urban-dna/blob/main/urban_dna_colab.ipynb)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![Data: OSM](https://img.shields.io/badge/data-OpenStreetMap-7ebc6f)

Most building-footprint tutorials stop at *download → map → export*.
**Urban DNA** goes further: it turns raw footprints into a small set of **comparable indices** (the "DNA") so you can put any two neighbourhoods in the world on the same radar chart.

<p align="center">
  <img src="assets/poster_lille.png" width="85%" alt="Urban DNA poster - central Lille">
</p>

## ✨ Features

- **Any place, one parameter** - type an address or landmark, set a radius, run.
- **Per-building morphometrics** - compactness, elongation, orientation, **party-wall ratio**, gap to nearest neighbour.
- **Morphotypes** - unsupervised K-Means (k chosen by silhouette) with automatically generated names.
- **Spatial statistics** - Global **Moran's I** and **LISA** clusters of building size.
- **Orientation analysis** - area-weighted rose diagram and an orientation-order index.
- **Urban DNA fingerprint** - 10 indices + radar chart with fixed scales (comparable across cities).
- **Multi-format export** - Shapefile, GeoPackage, GeoJSON, JSON, CSV, PNG poster, interactive HTML map.
- **City comparison** - optional cell to overlay several places on one radar.

## 🚀 Quick start

**Google Colab (recommended):** click the badge above and run all cells. Dependencies install automatically.

**Local:**

```bash
git clone https://github.com/FadiChaaban/urban-dna.git
cd urban-dna
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt jupyter
jupyter notebook urban_dna_colab.ipynb
```

> If `pip install geopandas` fails on your system, use conda: `conda install -c conda-forge geopandas osmnx`.

## 🧮 The indices

| Index | Range | Reading |
|---|---|---|
| `coverage_GSI` | 0-1 | Built-up share of the study disc |
| `median_area_m2` | m² | Typical footprint |
| `compactness` | 0-1 | Median Polsby-Popper (`4πA/P²`) |
| `attached_ratio` | 0-1 | Perimeter-weighted share of party walls (continuous street fronts) |
| `orientation_order` | 0-1 | `1 - H/ln(n)` of the area-weighted orientation histogram (0 chaotic, 1 aligned grid) |
| `dominant_azimuth_deg` | 0-180° | Main axis of the urban fabric |
| `morph_diversity` | 0-1 | Normalised Shannon entropy of morphotype area shares |
| `size_inequality_gini` | 0-1 | Gini coefficient of footprints |
| `spatial_clustering_I` | -1…1 | Global Moran's I of log building area |

## 📦 Outputs

```
urban_dna_output/
├── shapefile/                     # .shp .shx .dbf .prj .cpg
├── buildings_<place>.gpkg         # buildings + coverage grid layers
├── buildings_<place>.geojson
├── urban_dna_<place>.json         # the fingerprint
├── morphotype_profile_<place>.csv
├── urban_dna_poster_<place>.png
├── analysis_<place>.png
└── map_<place>.html               # interactive dark map
```

Shapefile constraints are handled automatically (field names ≤ 10 characters, polygon-only geometry, UTF-8).

## ⚠️ Limitations

- OSM footprints are crowd-sourced: compare places with similar mapping completeness.
- `attached_ratio` relies on shared geometry in OSM (0.5 m tolerance); overlaps are capped at 100 %.
- Morphotypes are fitted **per study area**; compare cities using the fingerprint, not cluster IDs.
- Orientation order is area-weighted and can be dominated by a few very large buildings in small samples.

## 🗺️ Roadmap

- [ ] Optional authoritative sources (e.g. national building databases) next to OSM
- [ ] Height / floor-area indices where attributes exist
- [ ] Packaging as a `pip` library and CLI

Contributions and ideas are welcome - open an issue or a pull request.

## 📚 Citation

If you use this work, please cite it (see [`CITATION.cff`](CITATION.cff)).

## 📄 License & data

Code: [MIT](LICENSE). Data: **© OpenStreetMap contributors**, available under the [ODbL](https://www.openstreetmap.org/copyright).

## Acknowledgements
Developed with assistance from Claude (Anthropic). Data © OpenStreetMap contributors.
