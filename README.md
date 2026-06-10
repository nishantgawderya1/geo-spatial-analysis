# Geospatial Analysis Playground 🌍

This is my developer playground for learning spatial data science with Python (inspired by the Kaggle Geospatial Analysis course). Here, I turn raw coordinates, boundaries, and spatial queries into visual, interactive maps.

---

## 🛠️ Quick Setup

Install dependencies via `pip`:
```bash
pip install pandas geopandas folium shapely geopy matplotlib
```
*Note: On Windows, use `conda install -c conda-forge geopandas` if you face C-library binary issues.*

---

## 🚶‍♂️ Project Tour

Here are the real-world problems solved in this playground:

### 1. [kiva-org-map-crowd-funding.ipynb](file:///c:/Users/nisha/OneDrive/Desktop/Geospatial%20Analysis/kiva-org-map-crowd-funding.ipynb) (Your First Map)
* **Goal:** Load geographic shapes and visualize service coverage.
* **Exercise:** Mapped Kiva micro-loans in the Philippines to identify underserved regions needing new Field Partners.

### 2. [coordinate-reference-systems.ipynb](file:///c:/Users/nisha/OneDrive/Desktop/Geospatial%20Analysis/coordinate-reference-systems.ipynb) (CRS & Projections)
* **Goal:** Align coordinates from different projection systems to measure shapes and distances accurately.
* **Exercise:** Tracked endangered Purple Martin migration paths to analyze if they visit protected South American conservation zones.

### 3. [urban-safety-planner-in-japan.ipynb](file:///c:/Users/nisha/OneDrive/Desktop/Geospatial%20Analysis/urban-safety-planner-in-japan.ipynb) (Interactive Maps)
* **Goal:** Build zoomable maps with interactive data layers using `folium`.
* **Exercise:** Overlaid historical earthquake magnitudes with prefecture population densities to recommend locations in Japan needing structural reinforcement (e.g., Tokyo, Osaka, Kanagawa).

### 4. [manipulating-geospatial-data.ipynb](file:///c:/Users/nisha/OneDrive/Desktop/Geospatial%20Analysis/manipulating-geospatial-data.ipynb) (Geocoding & Spatial Joins)
* **Goal:** Convert address strings into GPS coordinates and merge datasets based on geographic overlap.
* **Exercise:** Acted as a Starbucks analyst identifying promising locations for new Reserve Roasteries in California. Geocoded missing Berkeley store coordinates and performed an inner spatial join (`sjoin`) between store coordinates and target county polygons.

### 5. [proximity-analysis.ipynb](file:///c:/Users/nisha/OneDrive/Desktop/Geospatial%20Analysis/proximity-analysis.ipynb) (Proximity Analysis)
* **Goal:** Calculate straight-line distances, map buffer zones, and find nearest neighbors.
* **Exercise:** Analyzed NYC motor vehicle collisions to identify coverage gaps (>10km from any hospital) and built a hospital recommender system for emergency response teams.

---

## 📈 Course Progress

- [x] **Module 1: Your First Map** (Philippines Loans)
- [x] **Module 2: CRS & Projections** (Purple Martin Migration)
- [x] **Module 3: Interactive Maps** (Japan Earthquakes)
- [x] **Module 4: Geocoding & Spatial Joins** (California Starbucks Roasteries)
- [x] **Module 5: Proximity Analysis** (NYC Hospital Coverage)

*Overall Completion: **100%** (All 5 modules completed!)* 🎓
