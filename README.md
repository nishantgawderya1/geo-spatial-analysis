# Geospatial Analysis Playground 🌍

Hey there! If you've ever looked at a database full of raw latitude and longitude coordinates and wondered, *"How do I turn these rows of numbers into interactive, visual stories?"*, you're in the right place. 

This repository is my personal sandbox for learning and experimenting with spatial data science, following the Kaggle Geospatial Analysis curriculum. I'm building maps, running spatial queries, and uncovering geographic patterns.

---

## 🎯 The Goal: Why Spatial Data Matters
Standard data analysis tools (like vanilla `pandas`) treat coordinate pairs as simple numbers. But geography has relationships—points exist inside shapes, boundaries overlap, and distances have curvature. 

Here is what we are solving in this playground:
- **Visualizing Coverage:** Mapping where services (like micro-loans) exist versus where they are needed.
- **Handling the "Round Earth" Problem:** Managing map projections so our area and distance measurements aren't distorted.
- **Dynamic Exploration:** Building maps that users can zoom, hover over, and interact with in real time.
- **Spatial Joins & Proximity:** Answering questions like *"What is the nearest hospital to this household?"* or *"Is this animal tracking point inside a national park boundary?"*

---

## 🛠️ Getting Your Local Environment Ready

Getting geospatial libraries running can sometimes be a bit tricky, especially on Windows due to underlying C-based dependencies (like GDAL and Fiona). Here's a clean way to get up and running:

### The Quick Pip Way (For macOS / Linux / WSL)
If you're on a UNIX-based system, you can usually just run:
```bash
pip install pandas geopandas folium shapely geopy matplotlib
```

### The Safest Way (For Windows Developers)
If you run into issues installing `geopandas` via pip, it's highly recommended to use **Conda** or **Mamba**, which handle the binary dependencies smoothly:
```bash
conda create -n geo-env -c conda-forge python=3.10 geopandas folium shapely geopy matplotlib
conda activate geo-env
```

---

## 🚶‍♂️ Guided Tour of the Notebooks

Here is a breakdown of what I've built so far, mapping out each step of the journey:

### 1. 🗺️ Your First Map
* **The Problem:** We want to load spatial data and understand the anatomy of a `GeoDataFrame`.
* **Our Project:** [kiva-org-map-crowd-funding.ipynb](file:///c:/Users/nisha/OneDrive/Desktop/Geospatial%20Analysis/kiva-org-map-crowd-funding.ipynb)
* **What we did:** We loaded shapefiles of Kiva.org microloans in the Philippines and overlaid them onto country boundaries. By mapping where loans are currently concentrated, we pinpointed underserved regions where Kiva should look to recruit new Field Partners.

### 2. 🌐 Projections & Coordinate Reference Systems (CRS)
* **The Problem:** The Earth is a 3D ellipsoid, but our screens are 2D flats. If we use the wrong coordinate system, our map shapes distort and distance calculations break.
* **Our Project:** [coordinate-reference-systems.ipynb](file:///c:/Users/nisha/OneDrive/Desktop/Geospatial%20Analysis/coordinate-reference-systems.ipynb)
* **What we did:** We tracked the migration paths of the endangered Purple Martin bird from the US to South America. We aligned different data sources to a shared coordinate reference system (`EPSG:4326`), plotted their paths using `LineString` geometries, and calculated whether the birds tend to visit protected conservation areas.

### 3. 🖱️ Building Interactive Maps
* **The Problem:** Static plots are great, but sometimes we need to zoom in, click on details, and see density dynamically.
* **Our Project:** [urban-safety-planner-in-japan.ipynb](file:///c:/Users/nisha/OneDrive/Desktop/Geospatial%20Analysis/urban-safety-planner-in-japan.ipynb)
* **What we did:** We acted as urban safety planners in Japan. Using `folium`, we built interactive maps combining two main layers: a **Choropleth map** showing the population density of various prefectures, and a **Heatmap** showing historical earthquake magnitudes. This combined visualization helped us recommend where extra earthquake reinforcement efforts should be prioritized (like Tokyo and Kanagawa).

### 4. 🛠️ Manipulating Geospatial Data *(Coming Soon)*
* **The Goal:** Converting text addresses to GPS coordinates (Geocoding) and joining dataframes based on spatial overlap rather than shared columns (Spatial Joins).
* **Notebook:** *(Pending upload)*

### 5. 📍 Proximity Analysis *(Coming Soon)*
* **The Goal:** Creating buffer zones around points of interest and calculating straight-line and network distances between locations.
* **Notebook:** *(Pending upload)*

---

## 📈 Learning Progress

Here's my current progress through the modules:
- [x] **Module 1: Your First Map** (Philippines Crowdfunding)
- [x] **Module 2: CRS & Projections** (Purple Martin Migration)
- [x] **Module 3: Interactive Maps** (Japan Earthquake Safety)
- [ ] **Module 4: Geocoding & Spatial Joins** (Next Up)
- [ ] **Module 5: Proximity Analysis**

*Currently **60%** of the way to the finish line!* 🎓

---

## 💬 Let's Connect!
If you have any feedback on my map styling, suggestions for optimization, or just want to chat about geospatial data, feel free to open an issue or check out the [Kaggle Geospatial Analysis course](https://www.kaggle.com/learn/geospatial-analysis) that inspired this repository.
