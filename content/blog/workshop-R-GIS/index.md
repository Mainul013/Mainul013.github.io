---
title: ⚡️ Workshop 02- Using R as GIS to Develop and Design a Bivariate Map
summary: This workshop was designed for new GIS learners to use R Studio capacity as GIS to design beautiful bivariate map.
date: 2025-07-15
authors:
  - me
tags:
  - GIS
  - Workshop
  - Bigfoot
  - Bivarite
cover:
  # image: cover1.jpg  # Auto-detected from cover image in this folder
  icon:
    name: "🗺️"
image:
  caption: "Image credit: [ESRI](https://www.esri.com/arcgis-blog/products/arcgis-living-atlas/mapping/building-a-bivariate-color-scheme)"
  focal_point: Center
  placement: 1
content_meta:
  trending: FALSE
---
This was a **workshop** that was designed for **Center for Social Science Innovation (CSSI)** at the **University of Iowa** by me. I showed how can we use R studio as an alternative for designing bivariate map in dedicated GIS software.

Bivariate maps push thematic mapping a step further by displaying two variables at once, using a blended color scheme to reveal how the two patterns overlap across space. Instead of asking "where is this high?", they let researchers and decision-makers ask "where are *both* of these high—or where do they diverge?"—exposing relationships, correlations, and trade-offs that a single-variable map would miss. In fields like remote sensing and GIS, they turn two overlapping distributions into a single, insight-rich picture.

Want to know more about bivariate maps, here is a great resource by Joshua Stevens- https://www.joshuastevens.net/cartography/make-a-bivariate-choropleth-map/

## What are we going to learn?

> [!TIP]
> **Purpose**: A little bit of R Studio coding knowledge is required. The steps are fresher friendly. Just follow the steps and you will get the map soon!!

- **R Code** – learn how to code efficiently in R.
- **R mapping** – learn to design geospatial map in R studio instead of ArcGIS.
- **Opensource** – learn how to leverage open source resources to do geospatial analysis.

## Required Data
Please email me at ahmmainulislam@gmail.com, if you need the data to run this workshop!


## Build a Bivariate Choropleth Map in R

The ArcGIS workflow above produces a single-variable choropleth. Here we go further and map **two** variables at once — Total Population and COPD Rate for Iowa counties — using R and the `biscale` package.

### 1. Install and Load Required Packages

Installs any missing packages from the required list and loads all libraries needed for spatial data handling, visualization, and mapping.

```r
# --- 1. Install / load required packages --------------------
pkgs <- c("sf", "dplyr", "ggplot2", "biscale", "cowplot",
          "ggrepel", "ggspatial")
install.packages(pkgs[!pkgs %in% installed.packages()[, "Package"]])

library(sf)
library(dplyr)
library(ggplot2)
library(biscale)
library(cowplot)
library(ggrepel)
library(ggspatial)   # north arrow + scale bar
```

### 2. Load Shapefile and Inspect Attributes

Reads the Iowa county shapefile into R and inspects its attribute table to understand column names, data types, and geometry. Then it cleans and converts the key columns to the correct data types.

```r
# ---- 2. Load shapefile -------------------------------------
iowa <- st_read("Data/Iowa_Counties_Health_2019.shp")

# See column names and data types
str(iowa)

# View full attribute table (similar to GIS software)
View(iowa)

# First few rows
head(iowa)
head(iowa, 10)

# Know the geometry
st_geometry(iowa)

# Cleaning and converting column data types
iowa <- iowa %>%                              # Overwrite iowa with the updated version
  mutate(                                     # Modify existing columns
    TotalPop   = as.numeric(TotalPop),        # Convert TotalPop to numeric (e.g., 12500)
    COPDRate   = as.numeric(COPDRate),        # Convert COPDRate to numeric (e.g., 8.34)
    COUNTYNAME = as.character(COUNTYNAME)      # Convert COUNTYNAME to text (e.g., "Johnson")
  )
```

### 3. Compute Centroids for Labels

Extracts the longitude and latitude of each county's centroid and stores them as plain numeric columns in a regular data frame — these become the anchor points for county name labels.

```r
# ---- 3. Compute centroids for labels -----------------------
# Step 1: Compute the centroid (center point) of each county polygon
# Step 2: Extract longitude and latitude from the centroid geometry
# Step 3: Drop geometry to convert to a plain data frame
iowa_centroids <- iowa %>%
  st_centroid() %>%                           # Get center point of each county
  mutate(
    lon = st_coordinates(.)[, 1],             # Extract longitude (X coordinate)
    lat = st_coordinates(.)[, 2]              # Extract latitude (Y coordinate)
  ) %>%
  st_drop_geometry()                          # Remove geometry, keep as data frame
```

### 4. Create Bivariate Classes

Classifies each county into one of 9 categories (a 3×3 grid) based on its Total Population and COPD Rate, preparing the data for a bivariate choropleth.

```r
# ---- 4. Create bivariate classes for mapping ---------------
# Combines TWO variables into a single classification scheme (3x3 = 9 classes)
iowa_bi <- bi_class(
  iowa,                # Input: iowa sf object
  x     = TotalPop,    # First variable  (X axis)
  y     = COPDRate,    # Second variable (Y axis)
  style = "quantile",  # Classification: equal number of counties per class
  dim   = 3            # 3 classes per variable -> 9 total classes
)
```

### 5. Compute Bounding Box

Extracts the spatial extent of Iowa to use as map limits, so the final map is tightly cropped with no extra whitespace.

```r
# ---- 5. Bounding box for neatline --------------------------
bbox <- st_bbox(iowa)
```

### 6. Build the Bivariate Choropleth Map

Combines filled polygons, county labels, a north arrow, a scale bar, and styling into a single `ggplot` object called `map`.

```r
# ---- 6. Build the Bivariate Choropleth Map -----------------
map <- ggplot() +

  # 6a: Filled county polygons — each colored by its bivariate class
  geom_sf(
    data      = iowa_bi,        # Input: bivariate-classified sf object
    aes(fill  = bi_class),      # Fill color mapped to bivariate class
    color     = "white",        # County border color
    linewidth = 0.3,            # County border thickness
    show.legend = FALSE         # Legend handled separately by bi_legend()
  ) +
  bi_scale_fill(pal = "DkBlue", # Bivariate color palette (dark blue scheme)
                dim = 3) +      # Must match dim = 3 used in bi_class()

  # 6b: County name labels with a white halo, auto-repelled to avoid overlap
  geom_text_repel(
    data = iowa_centroids,
    aes(x = lon, y = lat, label = COUNTYNAME),
    size              = 2.8,
    color             = "black",
    fontface          = "bold",
    bg.color          = "white",   # White halo behind text for readability
    bg.r              = 0.15,       # Halo radius
    box.padding       = 0.05,
    point.padding     = 0,
    segment.color     = "grey60",  # Leader line color
    segment.size      = 0.3,
    max.overlaps      = Inf,        # Allow all labels (none dropped)
    min.segment.length = 0.2
  ) +

  # 6c: North arrow (top-right corner)
  annotation_north_arrow(
    location    = "tr",
    which_north = "true",
    pad_x = unit(0.3, "in"),
    pad_y = unit(0.3, "in"),
    style = north_arrow_minimal(
      line_width = 1,
      line_col   = "black",
      fill       = "black",
      text_col   = "black",
      text_size  = 10
    )
  ) +

  # 6d: Scale bar (bottom-right corner)
  annotation_scale(
    location    = "br",
    width_hint  = 0.25,
    text_cex    = 0.8,
    bar_cols    = c("black", "white"),
    line_col    = "black",
    text_col    = "black",
    pad_x = unit(4.5, "in"),   # Horizontal position (increase = move left)
    pad_y = unit(0.1, "in")    # Vertical distance from bottom edge
  ) +

  # 6e: Clip map tightly to Iowa's extent
  coord_sf(
    xlim   = c(bbox["xmin"], bbox["xmax"]),
    ylim   = c(bbox["ymin"], bbox["ymax"]),
    expand = FALSE             # No padding — map fills frame exactly
  ) +

  # 6f: Title and caption
  labs(
    title   = "Iowa Counties: Total Population vs COPD Rate (2019)",
    caption = "Source: Iowa Counties Health 2019"
  ) +

  # 6g: Theme and styling — theme_void() removes axes and gridlines
  theme_void(base_size = 15) +
  theme(
    plot.background  = element_rect(fill = "white", color = NA),
    panel.background = element_rect(fill = "white", color = NA),
    plot.title       = element_text(face = "bold", hjust = 0.5, size = 18),
    plot.subtitle    = element_text(hjust = 0.5, color = "grey40"),
    plot.caption     = element_text(hjust = 1, color = "grey50", size = 10),
    plot.margin      = margin(20, 20, 20, 20)   # Outer margin (T, R, B, L)
  )
```

### 7. Build the Bivariate Legend

Creates a standalone 3×3 color grid showing how the two variables combine into the 9 bivariate classes.

```r
# ---- 7. Build the Bivariate Legend -------------------------
legend_raw <- bi_legend(
  pal  = "DkBlue",              # Must match the palette used in bi_scale_fill()
  dim  = 3,                     # Must match dim = 3 used earlier
  xlab = "Higher Population",   # X axis label (right = higher population)
  ylab = "Higher COPD Rate",    # Y axis label (up = higher COPD rate)
  size = 9                      # Font size of axis labels on the legend
)
```

### 8. Rotate the Legend 45 Degrees

Bivariate legends are traditionally shown as a diamond. This converts the legend into a low-level grid object and rotates it 45°.

```r
# ---- 8. Rotate the Bivariate Legend 45 Degrees -------------
library(grid)   # Low-level graphics tools: grobs, viewports, gTrees

# 8a: Convert the ggplot legend to a grob (graphical object)
legend_grob <- ggplotGrob(legend_raw)   # legend_raw created in Step 7

# 8b: Wrap the grob in a rotated viewport (angle = 45 -> diamond)
legend_rotated <- grid::gTree(
  children = grid::gList(legend_grob),
  vp       = grid::viewport(angle = 45)
)
```

### 9. Combine Map and Legend into the Final Output

Places the main map and the rotated diamond legend onto a shared canvas using normalized (0–1) coordinates.

```r
# ---- 9. Combine Map and Legend into the Final Output -------
final_map <- ggdraw(xlim = c(0, 1), ylim = c(0, 1)) +

  # 9a: Place the main map (fills the whole canvas)
  draw_plot(map, x = 0, y = 0, width = 1, height = 1) +

  # 9b: Overlay the rotated diamond legend
  #     Adjust x, y, width, height to reposition or resize it
  draw_grob(
    legend_rotated,
    x = 0.06, y = 0.03,        # 6% from left, 3% from bottom
    width = 0.22, height = 0.22
  ) +

  # 9c: Set the canvas background
  theme(
    plot.background = element_rect(fill = "white", color = NA)
  )

print(final_map)
```

### 10. Save the Final Map

Saves the completed bivariate choropleth to disk as a high-resolution PNG suitable for print or presentation.

```r
# ---- 10. Save ----------------------------------------------
ggsave(
  filename = "Output/Iowa_Bivariate_Map_Final.png",  # Save path and file name
  plot     = final_map,                              # The map object from Step 9
  width    = 13,                                     # Canvas width (inches)
  height   = 7,                                      # Canvas height (inches)
  dpi      = 300,                                    # 300 dpi = print quality
  bg       = "white"                                 # Force white background
)
```
