# 🌊 Kerala Flood 2018 Web Map

An interactive web-based GIS application visualising the impacts of the 2018 Kerala floods, focusing on central Kerala (parts of Alappuzha, Kottayam and Ernakulam districts). The app integrates satellite-derived flood extent, exposed population, and affected cropland layers using the ArcGIS Maps SDK for JavaScript.

---

## 🔗 Live Demo

👉 https://rhm-1697.github.io/kerala_floods_webmap/

---

## 🗺️ Features

- Interactive web map with multiple thematic layers:
  - Flood extent (Sentinel-1 SAR)
  - Exposed population (GHSL)
  - Affected cropland (MODIS)
  - Study area boundary
- Layer toggle controls
- Automatic map zoom to visible layers
- Informative popups for each dataset
- Clean, modern UI with sidebar
- Fully responsive design (desktop + mobile)

---

## 🧰 Technologies Used

- **ArcGIS Maps SDK for JavaScript (4.29)**
- HTML5, CSS3, JavaScript
- GitHub Pages (for hosting)

---

## 📊 Data Sources

- **Sentinel-1 SAR** – Flood extent (change detection)
- **GHSL (Global Human Settlement Layer)** – Population exposure
- **MODIS MCD12Q1** – Land cover / cropland
- **JRC Global Surface Water**
- **HydroSHEDS DEM** – Terrain (slope) masking

---

## ⚙️ Methodology

Flood extent was derived using SAR change detection in Google Earth Engine, adapted from the UN-SPIDER Recommended Practice script:
- Pre-flood imagery: March 2018  
- Post-flood imagery: August 2018  
- Ratio of post- to pre-flood images (in dB) thresholded at 1.25  
- Permanent water bodies masked using JRC GSW  
- Slopes > 5° excluded using the HydroSHEDS DEM  

Population and cropland exposure were calculated by overlaying flood extent with respective datasets.

---

## 📱 Responsiveness

The application is fully responsive:
- Sidebar adapts to mobile screens
- Map dynamically resizes to available space
- Optimised for both desktop and smartphone viewing

---

## 🚀 Getting Started (Run Locally)

1. Clone the repository:
   ```bash
   git clone https://github.com/rhm-1697/kerala_floods_webmap.git
