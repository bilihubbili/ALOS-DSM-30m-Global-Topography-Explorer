# ALOS-DSM-30m-Global-Topography-ExplorerALOS
An interactive Google Earth Engine (GEE) web application for global topography analysis, leveraging the ALOS World 3D - 30m (AW3D30) v4.1 dataset (JAXA/ALOS/AW3D30/V4_1). The tool supports custom Area of Interest (AOI) drawing, elevation/slope visualization, statistical analysis, and GeoTIFF export—no regional restrictions, fully compatible with global use cases.
🌟 Core Features
Global Accessibility: Draw custom AOIs (rectangle/polygon) anywhere in the world—no pre-bound regional limits.
High-Resolution Data: Built on ALOS DSM v4.1 (30m spatial resolution), ensuring accurate terrain representation.
Dual Visualization: Toggle between elevation (0-5000m) and slope (0-45°) views with intuitive color gradients.
Statistical Insights: Automatically calculate mean, minimum, and maximum elevation for the selected AOI.
Data Export: Export clipped elevation data as GeoTIFF for further GIS analysis (saved to Google Drive).
User-Friendly UI: Simple workflow with clear prompts, ideal for both beginners and GIS professionals.
📋 Usage Guide
1. Access the Tool
GEE Script Link: ALOS DSM 30m Global Topography Explorer
(Requires a Google Earth Engine account to access and run)
Published Web App (Optional): [https://code.earthengine.google.com/74535045ae516696ba1039f76dbcdb24?hl=zh-cn]
2. Step-by-Step Operation
Open the GEE script link and log in with your GEE account.
Draw AOI: Use the drawing tools (rectangle/polygon) on the right side of the map to select your analysis area.
Load Data: Click "Load Area Elevation" to process and visualize the terrain data (5-20 seconds, depending on AOI size).
Explore Views: Toggle between elevation and slope views with the "Switch Slope View" button.
View Stats: Check the "Area Elevation Statistics" panel for mean/min/max elevation values.
Export Data: Click "Export Elevation Data (GeoTIFF)" to save the clipped dataset to your Google Drive.
Reset: Use the "Reset View" button to clear all selections and restart the analysis.
🛠️ Technical Specifications
Dataset Details
Dataset ID: JAXA/ALOS/AW3D30/V4_1 (ALOS DSM v4.1)
Resolution: 30 meters (1 arc-second grid)
Coverage: Global (excluding Antarctica and Japan)
Key Band: DSM (Digital Surface Model, elevation in meters)
Projection: EPSG:4326 (WGS84), standardized for consistent slope calculation
Core Algorithms
Elevation Mosaic: elevation.mosaic().setDefaultProjection(proj) – Solves projection inconsistency of ALOS DSM tiles.
Slope Calculation: ee.Terrain.slope() – Follows JAXA's recommended method for slope analysis.
Zonal Statistics: ee.Reducer.mean().combine(ee.Reducer.min()).combine(ee.Reducer.max()) – Calculates key elevation metrics for AOI.
📁 Source Code
GitHub Repository: https://github.com/bilihubbili/ALOS-DSM-30m-Global-Topography-Explorer
Script Snapshot: GEE Code Editor
🤝 Contribution
Fork the repository from bilihubbili/ALOS-DSM-30m-Global-Topography-Explorer.
Create a feature branch (git checkout -b feature/YourFeature).
Commit your changes (git commit -m 'Add some feature').
Push to the branch (git push origin feature/YourFeature).
Open a Pull Request.
📄 License
This project is licensed under the MIT License - see the LICENSE file for details.
📞 Contact
GitHub: @bilihubbili
Project Link: https://github.com/bilihubbili/ALOS-DSM-30m-Global-Topography-Explorer
