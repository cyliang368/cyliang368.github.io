---
title: "Deep learning model for hydraulic engineering"
excerpt: "A generative deep-learning model predicts river cross-sections in data-sparse regions, reducing bathymetry prediction error by 50%.
<br/><img src='/images/portfolio/dl_reach/DEM_3D.jpg' alt='Terrain with a hydro-flattened river channel before bathymetry reconstruction' style='display: inline-block; width: 49%; margin-right: 1%;'>
<img src='/images/portfolio/dl_reach/DEM_GAN_3D.jpg' alt='Riverbed mesh generated with the deep-learning model' style='display: inline-block; width: 49%;'>"
collection: portfolio
---

During my doctoral research at Purdue University, I developed a conditional generative adversarial network (CGAN) to predict river cross-sections in data-sparse regions. Riverbed topography is essential for hydraulic modeling, but direct surveys can be expensive and spatially limited.

The model reduced bathymetry prediction error by 50% compared with a conceptual approach. Generated river geometries can support flood-inundation, sediment-transport, and water-resources modeling. I integrated these tools into the NSF-funded RIMORPHIS web platform, used by more than 10 government agencies.

[Read the journal article](https://doi.org/10.1016/j.jhydrol.2025.134450)

<br/><img src='/images/portfolio/dl_reach/DEM_3D.jpg' alt='Terrain with a hydro-flattened river channel before bathymetry reconstruction'>
Figure 1 The LiDAR technique cannot detect the topography below the water surface, so a hydro-flattened area is shown in the channel.


<br/><img src='/images/portfolio/dl_reach/DEM_GAN_3D.jpg' alt='Riverbed mesh generated with the deep-learning model'>
Figure 2 The deep-learning model generates a riverbed surface (the mesh shown above) for hydraulic analysis and modeling.
