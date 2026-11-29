---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

[Download my resume (PDF, June 2026)](/files/Chung-Yuan-Liang-Resume.pdf)

Education
======
* Ph.D. in Civil Engineering (Hydraulics and Hydrology), Purdue University, 2020–2025
* M.S. in Electrical and Computer Engineering, Purdue University, 2023–2025
* M.S. in Civil Engineering, National Taiwan University, 2017
* B.S. in Civil Engineering, National Taiwan University, 2015

Work experience
======
### Environmental Engineer — GSI Environmental Inc.
Emeryville, California · 2025–Present

* Built surface water and coastal hydrodynamic models with MIKE21 and HEC-RAS to reconstruct contaminant transport for environmental litigation.
* Developed GIS, remote-sensing, signal-processing, and time-series workflows to prepare model inputs and reconstruct historical flow and water levels.
* Built TOUGH3, TOUGHREACT, and MODFLOW-USG models for multiphase flow, PFAS transport and remediation, and optimal well siting under hydrogeologic uncertainty; modified TOUGHREACT source code for PFAS transport.
* Developed LSTM models for diversion-discharge forecasting and pumping-signal decomposition to support water-resources planning and groundwater model calibration.
* Developed Bayesian-network models to forecast annual economic losses across natural hazards and assets.

### Graduate Research Assistant / Teaching Assistant — Purdue University
West Lafayette, Indiana · 2020–2025

* Developed Python packages and unit tests to process, quality-control, and interpolate millions of geospatial points and grids for hydraulic modeling.
* Parallelized workflows with Dask, achieving 3.25× speedup at 0.81 parallel efficiency.
* Developed a GAN-based model to synthesize river cross-sections, reducing bathymetry prediction error by 50%.
* Integrated modeling tools into the NSF-funded RIMORPHIS web platform used by more than 10 government agencies.
* Taught 30 students to apply five GIS and hydraulic software packages for flood simulation.

### Open-Source Software Developer — GRASS GIS (OSGeo)
Remote · 2024–2025

* Parallelized five core geospatial C libraries for interpolation and remote-sensing processing used by GRASS GIS and QGIS, reducing runtime by up to 85%.
* Added Python unit tests and benchmarks to support CI/CD, performance evaluation, documentation, and maintenance.

### Data Mining Researcher — BASF & Purdue University
West Lafayette, Indiana · 2024

* Led a seven-member team building crop-yield prediction models with soil, climate, and remote-sensing data.

### Research Assistant — Hydrotech Research Institute, National Taiwan University
Taipei, Taiwan · 2018–2020

* Built an economic cost-benefit assessment framework with USACE for watershed conservation.
* Developed HEC-HMS and SWMM hydrologic models for water-resources management and flood mitigation.

Technical skills
======
* **Programming:** Python, C/C++, Fortran, Java, SQL, Shell/Bash, MATLAB, Julia
* **HPC and parallel computing:** MPI, OpenMP, OpenACC, CUDA, Dask, Apache Spark
* **Machine learning and data science:** PyTorch, TensorFlow, Keras, Scikit-learn, AI agents, signal and time-series processing
* **GIS and remote sensing:** ArcGIS, QGIS, GRASS GIS, GDAL, rasterio, xarray, rioxarray, geopandas
* **Surface water and coastal modeling:** MIKE21, HEC-RAS, HEC-HMS, SWMM, SOBEK
* **Groundwater and multiphase flow:** TOUGH3, TOUGHREACT, MODFLOW-USG
* **Tools and workflow:** Git/GitHub, CI/CD, GDB, LLVM, Valgrind, Unix/Linux, OpenCV
* **Languages:** English, Mandarin Chinese

Publications
======
<ul>{% for post in site.publications reversed %}
  {% include archive-single-cv.html %}
{% endfor %}</ul>

Teaching
======
* TA for the graduate course: CE549 Computational Watershed Hydrology, Purdue University, 2022 Spring
* TA for the undergraduate course: CE 340 Hydraulics, Purdue University, 2022 Fall
* TA for the undergraduate course: CE 340 Hydraulics, Purdue University, 2023 Spring
  
Service and leadership
======
* 2021: Treasurer of the Taiwanese Student Association
  * Purdue University, West Lafayette, IN, USA
* 2014: Advisor of Debating Club 
  * Cheng Gong senior high school, Taiwan
* 2013: Treasurer of the Student Association in Civil Engineering
  * National Taiwan University, Taiwan
* 2009: Director of Debating Club
  * Cheng Gong senior high school, Taiwan
