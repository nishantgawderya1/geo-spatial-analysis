# Geospatial Analysis: Interactive Maps & Spatial Patterns 🌍

Welcome to my **Geospatial Analysis** repository! This project contains my implementations, exercises, and learnings from the Kaggle Geospatial Analysis course. Through this project, I explore how to work with spatial data, create beautiful interactive maps, and discover hidden patterns using Python's geospatial ecosystem.

---

## 📚 Course Syllabus & Modules

The repository is structured around the five core concepts of geospatial data science:

### 1. 🗺️ Your First Map
- **Topic:** Getting started with plotting in GeoPandas.
- **Key Concepts:** Reading shapefiles, plotting geospatial data, styling map layers, and understanding basic spatial data frames (`GeoDataFrame`).
- **Exercise Notebook:** [kiva-org-map-crowd-funding.ipynb](file:///c:/Users/nisha/OneDrive/Desktop/Geospatial%20Analysis/kiva-org-map-crowd-funding.ipynb) — Investigating Kiva.org crowdfunding loans in the Philippines to identify opportunities for recruiting new Field Partners.

### 2. 🌐 Coordinate Reference Systems (CRS)
- **Topic:** Representing the Earth's surface in two dimensions.
- **Key Concepts:** Projections (e.g., Mercator, Robinson, Albers Equal Area), re-projecting data (`to_crs`), and understanding the impact of map distortions.
- **Exercise Notebook:** [coordinate-reference-systems.ipynb](file:///c:/Users/nisha/OneDrive/Desktop/Geospatial%20Analysis/coordinate-reference-systems.ipynb) — Analyzing GPS tracking data of Purple Martins to understand migration patterns between North and South America.

### 3. 🖱️ Interactive Maps
- **Topic:** Dynamic and interactive data visualizations.
- **Key Concepts:** Building web-based interactive maps using `Folium`, creating heatmaps, choropleth maps, marker clusters, and tooltips.
- **Exercise Notebook:** [urban-safety-planner-in-japan.ipynb](file:///c:/Users/nisha/OneDrive/Desktop/Geospatial%20Analysis/urban-safety-planner-in-japan.ipynb) — Analyzing earthquake magnitude/depth and population density in Japan to recommend prefectures for extra earthquake reinforcement.

### 4. 🛠️ Manipulating Geospatial Data
- **Topic:** Geocoding and spatial relationships.
- **Key Concepts:** Geocoding (converting address strings into coordinates), spatial joins (`sjoin`), attributes-based merging, and handling missing geometry.
- **Exercise Notebook:** *(To be added)*

### 5. 📍 Proximity Analysis
- **Topic:** Distance, boundaries, and coverage.
- **Key Concepts:** Measuring distance between points, buffer analysis (e.g., finding areas within 10km of a hospital), and identifying nearest neighbors/closet facilities.
- **Exercise Notebook:** *(To be added)*

---

## 🛠️ Tech Stack & Libraries Used

This project utilizes the core Python libraries for spatial data science:

- **[GeoPandas](https://geopandas.org/):** Extends the datatypes used by pandas to allow spatial operations on geometric types.
- **[Folium](https://python-visualization.github.io/folium/):** For building interactive Leaflet.js maps in Python.
- **[Shapely](https://shapely.readthedocs.io/):** For manipulation and analysis of planar geometric objects.
- **[Geopy](https://geopy.readthedocs.io/):** For locating coordinates of addresses, cities, countries, and landmarks (Geocoding).
- **[Matplotlib](https://matplotlib.org/):** For static visualizations.

---

## 🚀 Getting Started

### Prerequisites
Make sure you have Python installed. You can install the required dependencies using `pip`:

```bash
pip install pandas geopandas folium shapely geopy matplotlib
```

*(Note: On Windows, installing `geopandas` might sometimes require pre-compiled binaries for dependencies like GDAL, Fiona, PyProj, and Shapely. Using `conda` is highly recommended if you face installation issues: `conda install -c conda-forge geopandas`)*

---

## 📈 Learning Progress

- [x] **Your First Map** (Completed)
- [x] **Coordinate Reference Systems** (Completed)
- [x] **Interactive Maps** (Completed)
- [ ] **Manipulating Geospatial Data** (Not Started)
- [ ] **Proximity Analysis** (Not Started)

*Current overall course completion: **60%*** 🎓

---

## 🤝 Acknowledgments
Course curriculum and exercises designed by **Jessica Li** & **Alexis Cook** on [Kaggle Learn](https://www.kaggle.com/learn/geospatial-analysis).
