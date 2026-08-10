---
title: ⚡️ Workshop 01- Turn Census Tabular Data into GIS Choropleth Map
summary: This workshop was designed for new GIS learners to convert tabular data from US Census to beautiful choropleth/thematic map.
date: 2024-07-15
authors:
  - me
tags:
  - GIS
  - Workshop
  - Census Data
  - Choropleth

cover:
  # image: cover.jpg  # Auto-detected from cover image in this folder
  icon:
    name: "🗺️"
image:
  caption: "Image credit: [Wikimedia](https://commons.wikimedia.org/wiki/File:County_population_map.webp)"
  focal_point: Center
  placement: 1
content_meta:
  trending: FALSE
---
This was a **workshop** that was designed for **Center for Social Science Innovation (CSSI)** at the **University of Iowa** by me. I showed how can we use publicly avalaible census data and join the data in ArcGIS pro to design meaningful choropleth/thematic maps.

Thematic maps distill complex spatial data into a single, digestible visual, revealing patterns, relationships, and trends that raw numbers alone can't easily convey. By focusing on a specific theme—such as vegetation health, population density, or disease severity—they help researchers and decision-makers identify hotspots, communicate findings clearly, and support informed planning. In fields like remote sensing and GIS, they turn abstract measurements into actionable insight.

## What are we going to learn?

> [!TIP]
> **Purpose**: You don't need to know ArcGIS to do this lesson. Just follow the steps!

- **Explore Data** – learn how to find and download data from publicly available datasets.
- **Data Preprocessing** – learn basic data pre-processing and cleaning skills.
- **ArcGIS JOIN** – learn how to join non-spatial data (in a text/CSV file) with spatial data.

## Required Data
Please email me at ahmmainulislam@gmail.com, if you need the data to run this workshop!


## Step 1: Download Data From IPUMS NHGIS

In this step, we will download **2020 census data** from the National Historical Geographic Information System (NHGIS), which is managed by [IPUMS](https://www.ipums.org/).

1. Navigate to [https://www.nhgis.org/](https://www.nhgis.org/) and click the **START HERE: Get Data** button.

    {{< figure src="step01-get-data-button.png" width="80%" >}}

2. Click the **Geographic Levels** button located under the **Apply Filters** column. Select the plus (**+**) symbol next to **COUNTY**, which should turn it into a checkmark. Then hit the **submit** button at the bottom right corner.

3. Click the **Years** button located under the **Apply Filters** column. Select **2020** under the Decennial Census Years column, because we are currently only interested in the decadal census data. Then hit the **submit** button.

4. Click the **Datasets** button located under the **Apply Filters** column. Under the Series Type filter (on the left-hand side), select **Decennial Census**. In this list, select **2020_DHCa**, which has the descriptor *"DHC – P & H Tables [Blocks & Larger Areas]"*. Then hit the **submit** button.

    {{< figure src="step04-datasets-filter.png" width="80%" >}}

5. Your filters should look like the figure below when complete.

    {{< figure src="step05-filters-complete.png" width="80%" >}}

6. Click on the **Popularity** header to sort the data based on the popularity of downloads. Select the following tables by clicking the plus (**+**) symbol:
   - P1. Total Population
   - P3. Race
   - P2. Urban and Rural

    {{< figure src="step06-select-tables.png" width="80%" >}}

7. After those three tables are added, click on the **GIS Files** tab. Add the **County** file that has a basis of **2020 TIGER/Line+**.

    {{< figure src="step07-gis-files-county.png" width="80%" >}}

8. Once all that data has been added, click the **Continue** button on the **Data Cart** in the upper right corner. Review the data selected. If no changes need to be made, click the **Continue** button again on the **Data Cart**.

    {{< figure src="step08-data-cart-continue.png" width="80%" >}}

9. On the **Review and Submit** page, select **Comma delimited (best for GIS)** and hit submit. You will be prompted to create an account, which is necessary for downloading the data.

10. The data extract takes a few minutes, and an email will be sent to you when it is ready for download. When it is ready on the **Extract History** page (you will be provided a link in the email), click **Download Table Data** and **Download GIS Data**.

    > [!NOTE]
    > A codebook preview will be available first, but this is just a preview of the data. You will need to wait until the tables are ready for download.

    {{< figure src="step10-extract-history.png" width="80%" >}}

11. The CSV and GIS data will download as `.zip` files. Copy the files to your project folder and extract them. You may have nested compressed files and have to extract them **twice**:
    - In the CSV folder, there will be two files: a CSV and a TXT file.
    - In the GIS folder, there will be another compressed file, so you will need to do another extraction to get the five shapefile files associated with this dataset.

## Step 2: Set Up ArcGIS Pro and Add the Data

Now we will bring the downloaded census table and shapefiles into ArcGIS Pro.

1. Open **ArcGIS Pro** from Windows. Search for *ArcGIS Pro* in the Start menu — it will appear if installed.

    {{< figure src="setup-01-search-arcgis-pro.png" width="80%" >}}

2. Once ArcGIS Pro opens, under **New Project**, click on **Map**.

    {{< figure src="setup-02-open-map.png" width="70%" >}}

3. In the **New Project** dialog, give your project a name (e.g., `CSSI_Workshop`), choose a location, keep **Create a folder for this local project** checked, and click **OK**.

    {{< figure src="setup-03-new-project-dialog.png" width="70%" >}}

4. A folder will be created in your selected location. We will store all data in that folder and maintain it throughout the workshop.

5. Copy all the data from the **DATA** folder into your **CSSI_Workshop** project folder.

    {{< figure src="setup-05-project-folder.png" width="80%" >}}

6. Now we will add our data to the ArcGIS Pro interface.

7. With the **Map** view active, click **Add Data** from the top ribbon. It will redirect you to the project folder where the data is stored.

    {{< figure src="setup-07-add-data-ribbon.png" width="80%" >}}

8. Double-click **CSSI_Workshop**. You will see your **DATA** folder inside it — double-click the **DATA** folder.

    {{< figure src="setup-08-open-data-folder.png" width="80%" >}}

9. You will now see `Bigfoot_Locations_Projected.shp`, `US_County_2020.shp`, and `IPUMS_NHGIS.csv`. Add all of them (**Tip:** press `Ctrl + A` to select all, then click **OK**).

    {{< figure src="setup-09-select-all-files.png" width="80%" >}}

10. The ArcGIS Pro interface will update with all the data listed in the **Contents** pane (the left pane in ArcGIS Pro).

    {{< figure src="setup-10-data-loaded.png" width="90%" >}}

## Step 3: Join the Census Table to the County Shapefile

The census attributes live in the CSV, and the county boundaries live in the shapefile. A **JOIN** links them together using a shared key field (`GISJOIN`).

1. Click on **US_County_2020** in the **Contents** pane. Right-click it, go to **Joins and Relates**, and click **Add Join**.

    {{< figure src="join-01-add-join-menu.png" width="80%" >}}

2. A new window will pop up. Fill the boxes as shown below, then click **OK**:
    - **Input Table:** `US_county_2020`
    - **Input Field:** `GISJOIN`
    - **Join Table:** `IPUMS_NHGIS.csv`
    - **Join Field:** `GISJOIN`
    - Keep **Keep all input records** checked.

    {{< figure src="join-02-add-join-dialog.png" width="60%" >}}

3. Check the result: right-click **US_County_2020**, open the **Attribute Table**, and scroll to the right. You will see all the new columns from the `IPUMS_NHGIS.csv` file now joined to each county.

    {{< figure src="join-03-attribute-table-menu.png" width="70%" >}}

## Step 4: Create a Choropleth Map with Symbology

Now we will visually explore the relationship between a census variable and the Bigfoot point locations.

1. Right-click **US_County_2020** in the Contents pane and click **Symbology**. The Symbology pane opens on the right side of the interface.

    {{< figure src="symbology-01-open-symbology.png" width="90%" >}}

2. Change the **Primary symbology** to **Graduated Colors**. Set the **Field** to the variable you want to map, choose **Natural Breaks (Jenks)** as the **Method**, set **Classes** to **5**, and pick any **Color scheme**.

    {{< figure src="symbology-02-graduated-colors.png" width="90%" >}}

3. To make the Bigfoot points less cluttered, click the point symbol under **Bigfoot_Locations_Projected** in the Contents pane. In **Format Point Symbol**, reduce the **Size**. Removing the outline is also recommended.

    {{< figure src="symbology-03-point-size.png" width="90%" >}}

## Step 5: Design and Export the Final Map

The map above is only a data visualization — now we will build a proper layout with a title, north arrow, scale bar, and legend so it can be shared.

1. Go to **Insert** on the top ribbon and open **New Layout**.

    {{< figure src="layout-01-new-layout.png" width="60%" >}}

2. Choose the **ANSI – Landscape, Letter** format.

    {{< figure src="layout-02-ansi-landscape.png" width="80%" >}}

3. From the **Insert** tab, open **Map Frame** and click on your designed map.

    {{< figure src="layout-03-map-frame.png" width="90%" >}}

4. Draw a box on the layout and adjust it to fit the page.

    {{< figure src="layout-04-draw-map-frame.png" width="80%" >}}

5. We will now add a north arrow, scale bar, legend, and title using the **Map Surrounds** options.

    {{< figure src="layout-05-map-surrounds.png" width="80%" >}}

6. Click an option on the ribbon, then click on the layout map to place it. Adding a **North Arrow** is shown below as an example.

    {{< figure src="layout-06-north-arrow.png" width="60%" >}}

7. To add a title, click **Rectangle Text** from the **Graphics and Text** options.

    {{< figure src="layout-07-rectangle-text.png" width="60%" >}}

8. Draw a rectangle on the map where the title should go, then edit your text.

    {{< figure src="layout-08-draw-text-box.png" width="80%" >}}

9. Open the **Text** tab on the top ribbon to edit the title. Use **Text Symbol** to adjust the size and **Size & Position** to move it around.

    {{< figure src="layout-09-edit-text.png" width="90%" >}}

10. An example is shown below.

    {{< figure src="layout-10-title-example.png" width="80%" >}}

11. You now have your final map. Using the same **Rectangle Text** tool, you can also add the data source.

    {{< figure src="layout-11-final-map.png" width="80%" >}}

12. To export the map, go to the **Share** tab and click the **Export Layout** icon (not the dropdown). In the Export Layout window, select **PNG** as the File Type, choose your folder, set the resolution to **300 DPI**, and click **Export**. Check your folder for the final image.

    {{< figure src="layout-12-export-png.png" width="90%" >}}
