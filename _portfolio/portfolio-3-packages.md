---
title: "Python packages for geospatial data"
excerpt: "Python packages were developed to automatically load and process geospatial data related to river hydraulics.
<br/><img src='/images/portfolio/python_tools/mesh_example.jpg' alt='Riverbed mesh interpolated from bathymetry survey data with cstools'>"
collection: portfolio
---

During my doctoral research, I developed Python packages to process, quality-control, and interpolate bathymetry, LiDAR, and DEM data into continuous channel-floodplain terrain for hydraulic modeling.

Boat-mounted echosounder surveys often follow irregular paths. **cstools** processes these survey data to locate cross-sections and interpolate dense riverbed meshes. **rastertools** merges land topography and river bathymetry into terrain suitable for flood simulation and watershed analysis.

These workflows processed millions of geospatial points and grids. Dask parallelization achieved 3.25× speedup at 0.81 parallel efficiency, while unit tests supported reliable data processing. The tools were integrated into the NSF-funded RIMORPHIS platform, used by more than 10 government agencies.

[Related research on cost-effective bathymetry surveys](https://doi.org/10.1016/j.geomorph.2025.109803)

GitHub repositories <br/>
cstools: [https://github.com/cyliang368/cstools](https://github.com/cyliang368/cstools) <br/>
rastertools: [https://github.com/cyliang368/rastertools](https://github.com/cyliang368/rastertools)

<br/><img src='/images/portfolio/python_tools/mesh_example.jpg' alt='Riverbed mesh interpolated from bathymetry survey data with cstools'>
Figure 1 Apply <i>cstools</i> to create dense mesh of riverbed surface from irregular survey data.

<br/><img src='/images/portfolio/python_tools/raster_example.jpg' alt='Land topography and river bathymetry merged with rastertools'>
Figure 2 Apply <i>rastertools</i> to merge land topography and river bathymetry.
