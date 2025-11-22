# GeoAI
*A unified workspace for geospatial data science, climate modeling, and land-cover ML workflows.*

GeoAI is a structured, reproducible environment for building modern geospatial machine learning pipelines.
This repository brings together:

- A **learning curriculum** (hands-on notebooks and reference scripts)
- A fully versioned **applied project** (Turtle Mountains region)
- A clean, collaborative workflow using **conda environments**, **QGIS**, **pre-commit**, and robust **git hygiene**

The goal is to provide a strong foundation for geospatial analysis, scientific computing, remote sensing, and interpretable ML — all inside a single, consistent repository.

---

## 🔍 Project Philosophy

GeoAI emphasizes:

### **1. Reproducibility**
- All Python code runs inside a versioned conda environment.
- Notebooks are stripped of output before commit for clean diffs.
- Large datasets are intentionally excluded from version control.
- QGIS project files are included, but geospatial data is not.

### **2. Modularity**
Two clear divisions keep work organized and extensible:
- **`curriculum/`** — exploration, tutorials, experiments, geospatial computation fundamentals.
- **`turtle_mountains/`** — a concrete applied workflow covering data ingestion, climate modeling, NDVI/terrain indices, and ML classification.

### **3. Scientific Transparency**
- Scripts and notebooks are structured and commented.
- Intermediate outputs (maps, derived rasters, metrics) are placed in clearly marked directories.
- Interpretability methods (e.g., SHAP) are encouraged and supported.

### **4. Good Engineering Practices**
- Pre-commit ensures clean code, consistent formatting, and prevention of large binary commits.
- Git is configured to track only the meaningful artifacts of the workflow.
- QGIS is used for visualization and spatial validation, with project files stored in `qgis/`.

---

## 📁 Repository Structure

# GeoAI
*A unified workspace for geospatial data science, climate modeling, and land-cover ML workflows.*

GeoAI is a structured, reproducible environment for building modern geospatial machine learning pipelines.
This repository brings together:

- A **learning curriculum** (hands-on notebooks and reference scripts)
- A fully versioned **applied project** (Turtle Mountains region)
- A clean, collaborative workflow using **conda environments**, **QGIS**, **pre-commit**, and robust **git hygiene**

The goal is to provide a strong foundation for geospatial analysis, scientific computing, remote sensing, and interpretable ML — all inside a single, consistent repository.

---

## 🔍 Project Philosophy

GeoAI emphasizes:

### **1. Reproducibility**
- All Python code runs inside a versioned conda environment.
- Notebooks are stripped of output before commit for clean diffs.
- Large datasets are intentionally excluded from version control.
- QGIS project files are included, but geospatial data is not.

### **2. Modularity**
Two clear divisions keep work organized and extensible:
- **`curriculum/`** — exploration, tutorials, experiments, geospatial computation fundamentals.
- **`turtle_mountains/`** — a concrete applied workflow covering data ingestion, climate modeling, NDVI/terrain indices, and ML classification.

### **3. Scientific Transparency**
- Scripts and notebooks are structured and commented.
- Intermediate outputs (maps, derived rasters, metrics) are placed in clearly marked directories.
- Interpretability methods (e.g., SHAP) are encouraged and supported.

### **4. Good Engineering Practices**
- Pre-commit ensures clean code, consistent formatting, and prevention of large binary commits.
- Git is configured to track only the meaningful artifacts of the workflow.
- QGIS is used for visualization and spatial validation, with project files stored in `qgis/`.

---

## 📁 Repository Structure

GeoAI/
│
├── README.md # This file
│
├── curriculum/ # Learning notebooks & reference materials
│ ├── 01_raster_intro.ipynb
│ ├── 02_pet_cmi.ipynb
│ ├── 03_ndvi_xgb.ipynb
│ └── README.md
│
├── turtle_mountains/ # Applied GeoAI project
│ ├── data/ # Raw rasters & vectors (ignored by git)
│ ├── notebooks/ # Analysis notebooks (outputs stripped)
│ ├── scripts/ # Reusable processing + ML scripts
│ ├── outputs/ # Derived rasters, maps, metrics
│ ├── qgis/ # QGIS project + custom symbology
│ │ └── styles/
│ ├── environment.yml # Project environment definition
│ └── README.md # Project overview and workflow notes
│
└── .gitignore # Excludes data, temp files, secrets, etc.


**Key Principles:**
- `data/` and `outputs/` directories are intentionally **ignored**; users provide their own inputs.
- Notebooks belong in `notebooks/` and are kept lean for versioning.
- Standalone processing code (e.g., PET/CMI scripts) lives in `scripts/`.

---

## 🧠 Environments & Dependencies

GeoAI uses a conda-based environment to maintain control over the geospatial stack.

Typical core packages include (but are not limited to):

- **rasterio**, **rioxarray**, **xarray**, **GDAL**, **pyproj**
- **geopandas**, **shapely**, **fiona**
- **numpy**, **scipy**, **pandas**, **matplotlib**
- **scikit-learn**, **xgboost**
- **jupyterlab**, **nbstripout**
- **black**, **isort**, **pre-commit** (dev tools)

The `turtle_mountains/environment.yml` file defines the precise environment used for the applied project.

A lightweight `requirements.txt` may also accompany the curriculum for use in non-conda environments.

---

## 🧰 QGIS Integration (High-Level)

A dedicated QGIS project (`qgis/turtle_mtn.qgz`) is included to support:

- Map visualization
- Terrain validation
- Raster inspection
- Layer styling and export

The repo intentionally does **not** include raster or vector data.
Users should place their own datasets under `turtle_mountains/data/`.

---

## 🧼 Pre-Commit Workflow (High-Level)

Pre-commit hooks are active in this repository to maintain quality:

- Strips Jupyter notebook outputs
- Prevents committing large files
- Detects private keys
- Ensures Python files are formatted (black + isort)

To enable the same workflow locally, install `pre-commit` and run:

``` bash
pre-commit install
```

(See `.pre-commit-config.yaml` for full hook list.)

---

## 🚀 Getting Started

Clone the repository, create the conda environment, and load the notebooks or QGIS project.
Data should be added under `turtle_mountains/data/` following the directory structure.

---

## 📄 License

This project maintains a simple open-source structure.
If you plan to reuse large components of the applied project or workflow templates, please attribute accordingly.

---

## 🤝 Contributions

Suggestions, extensions, and improvements are welcome.
This project is structured to grow into a robust, multi-module GeoAI research and development space.
