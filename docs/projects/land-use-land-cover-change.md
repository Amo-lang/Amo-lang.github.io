
# Land Use Land Cover Change Detection — Mumbwa Game Management Area

![Project overview image](../assets/images/placeholder-project2.png)

## Overview

Mapped and quantified land use/land cover change in the Mumbwa Game Management Area across 2010, 2015, 2020, and 2022 using Landsat 7 and 8 imagery, with the goal of identifying exactly where change was occurring to inform policymakers on land management decisions.

**Study Area:** Mumbwa Game Management Area, Zambia  
**Duration:** 4 months  
**Role:** Solo project  
**Status:** Completed

---

## Methods & Tools

**Data Sources**

- Landsat 7 (ETM+) and Landsat 8 (OLI/TIRS) surface reflectance imagery — Google Earth Engine
- Classified land cover rasters for 2010, 2015, 2020, and 2022 (Mumbwa GMA)

**Processing Steps**

1. Filtered Landsat image collections by date, study area bounds, and cloud/metadata quality in Google Earth Engine
2. Classified imagery into five land cover classes: Water body, Forest, Cropland, Grassland, and Settlement
3. Computed class area (hectares) for each of the four time steps
4. Finalized cartographic outputs and change maps in ArcGIS

**Tools Used**

| Tool | Purpose |
|------|---------|
| Google Earth Engine | Image filtering, classification, and area calculation |
| ArcGIS | Map finishing and cartographic output |
| Landsat 7 & 8 | Source satellite imagery (2010–2022) |

---
## Key Findings

- Cropland expanded significantly, growing from ~32,449 ha in 2010 to ~68,425 ha in 2022 — a 110.9% increase
- Water body extent declined sharply, from ~55,935 ha in 2010 to ~26,675 ha in 2022 — a 52.3% decrease
- Settlement area shrank by about 45.5% (1,548 ha to 843 ha) between 2010 and 2022, while grassland declined more gradually by 14.2% over the same period

---

## Links

[View Code on GitHub](https://github.com/Amo-lang){ .md-button }