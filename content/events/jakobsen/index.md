---
title: "Least Absolute Shrinkage and Selection Operator (LASSO) model can perform similarly as Partial Least Squares Regression (PLSR) to estimate Plant Photosynthesis"
date: '2026-03-28T00:00:00Z'

event_name: University of Iowa Graduate College
event_url: https://gss.grad.uiowa.edu/jakobsen-graduate-development-series-research-showcase-march-28-2026

location: In-Person
address:
  street: IMU
  city: Iowa City
  region: IA
  postcode: '52242'
  country: United States

summary: Photosynthetic capacity parameters are two important leaf characteristics to understand a plant's photosynthetic ability and its responses during environmental changes. I explored algorithms to estimate their values across space and time.
abstract: |
    Photosynthetic capacity parameters (𝑉_𝑐𝑚𝑎𝑥  and 𝐽_𝑚𝑎𝑥) are two important leaf characteristics to understand a plant’s photosynthetic ability and its’ responses during environmental changes

    The parameters vary through environmental conditions, seasonal changes, and with plant stress. However, to what extent can we estimate the parameters remain unclear.
   

    Partial least squares regression (PLSR) model is a baseline standard model to estimate the parameters. However, the performance of PLSR varies across different plant species, spatial regions, or growth environments.
   

    Hence, we explored two additional regression techniques (LASSO and XGBoost) to understand their comparative capabilities.
   

    LASSO performed better than PLSR and XGBoost to estimate 𝑉_𝑐𝑚𝑎𝑥  while PLSR performed better than LASSO and XGBoost to estimate 𝐽_𝑚𝑎𝑥. 


    It indicates that LASSO can be used as a proxy model for PLSR, which is considered as a standard model to estimate the parameters.
   

    Our study provides an additional benchmark for assessing machine learning models for photosynthetic parameter estimation from hyperspectral reflectance data. 
   

    That’s why I am using a new and rapid approach, leaf reflectance, which is simply how much light a leaf can bounce back. A healthy leaf reflects very differently than a blighted one. When the disease strikes, a leaf loses chlorophyll, leaf structure, and water, which SHIFTS the reflectance. These shifts reveal what’s happening inside the leaf and help us detect disease. 

    Our results demonstrate the potentials of achieving robust model generalization across temporal conditions as well as thru different scales.
    


# Talk start and end times.
event_start: '2026-03-28T14:00:00Z'
event_end: '2025-11-06T16:00:00Z'
event_all_day: false

authors:
  - me

tags:
  - Best Poster Award
  - Jakobsen Graduate Research Showcase 2026
  - University of Iowa
  - Academic

featured: true

image:
  caption: 'Poster presented at Jakobsen Graduate Research Showcase'
  focal_point: Right

links:
#   - icon: brands/github
#     name: Star on GitHub
#     url: https://github.com/HugoBlox/kit
#   - icon: brands/youtube
#     name: Video
#     url: https://www.youtube.com/watch?v=NlXxOeNDHNc
#   - icon: book-open
#     name: Documentation
#     url: https://docs.hugoblox.com/guides/slides/

# Link to your Markdown slides
slides: ""

projects: []
---
![My poster](jakobsen.jpg)
