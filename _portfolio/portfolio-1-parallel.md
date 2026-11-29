---
title: "Parallel computing in GIS"
excerpt: "Parallel computing speeds up programs, allowing the usage of large-scale and high-resolution data in a reasonable time.
<br/><img src='/images/portfolio/grass/rhorizon_raster_speedup.png' alt='GRASS GIS r.horizon raster-mode speedup benchmark' style='display: inline-block; width: 49%; margin-right: 1%;'>
<img src='/images/portfolio/grass/rhorizon_raster_efficiency.png' alt='GRASS GIS r.horizon parallel efficiency benchmark' style='display: inline-block; width: 49%;'>"
collection: portfolio
---

Large-scale geospatial data can make interpolation and remote-sensing analysis computationally expensive. During 2024–2025, I contributed parallel computing improvements to GRASS GIS, whose libraries are also used by QGIS.

I parallelized five core geospatial C libraries, reducing runtime by up to 85%. My contributions included OpenMP support for tools such as <i>r.horizon</i>, <i>v.surf.rst</i>, and <i>r.texture</i>, along with Python unit tests and benchmarks for CI/CD and performance evaluation. At the GRASS Community Meeting in summer 2024, I worked with the development team on improving CPU performance and scalability.

Selected pull request: <br/>
[r.horizon: Support parallel computing for the raster mode by OpenMP #3890](https://github.com/OSGeo/grass/pull/3890) <br/>
[r.texture: support parallel computing by OpenMP #3857](https://github.com/OSGeo/grass/pull/3857) <br/>
[v.surf.rst: Cross-validation OpenMP support #3590](https://github.com/OSGeo/grass/pull/3590) <br/>

<br/><img src='/images/portfolio/grass/2024_community_meeting_collage.png' alt='GRASS GIS Community Meeting in Prague in 2024'>
[Report from the GRASS Community Meeting 2024](https://grass.osgeo.org/news/2024_08_02_report_community_meeting_prague_2024/)
