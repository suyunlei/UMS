---
title: "Published in CEUS: FlowAnchorNetwork for Parcel-Level Urban Land Surface Temperature Prediction"
image: images/ceus-flowanchornetwork-land-surface-temperature.png
tags:
    - research
    - urban-morphology
    - publication
    - graph-neural-networks
    - urban-heat
---

UMS's latest research, published in Computers, Environment and Urban Systems (CEUS), introduces FlowAnchorNetwork (FAN), a theory-guided graph neural network that separates the influence of a land parcel's own characteristics from that of its neighbors when predicting urban land surface temperature.

The paper, "Self-governed or neighbor-dependent? A theory-guided graph neural network for parcel-level urban land surface temperature prediction," was authored by Dailuo Zhang, Minwei Zhao, Stephen Law, Jiawang Du, and Cai Wu. It appears in volume 133, article 102582, and is available at https://doi.org/10.1016/j.compenvurbsys.2026.102582.

FAN retains each parcel's own features with a fixed weight and adds neighborhood influence as a separate term. It weights individual neighbors according to their geometric relationships and learns a distinct coupling coefficient for each parcel, indicating how strongly its prediction depends on surrounding parcels. The team evaluated the model on 9,709 parcels across Shenzhen and compared it with 15 baseline models. Under random train-test splits, FAN achieved a test R-squared of 0.887 and a root mean square error of 0.902 °C. Its accuracy was slightly higher than that of the closest baseline, edge-conditioned convolution, while using approximately 470,000 parameters compared with 8.92 million. When entire regions were held out for testing, spatial and graph models no longer had an overall advantage.

Across the city, densely built parcels tended to have higher coupling coefficients, whereas parcels with more or taller vegetation tended to have lower ones. Parcels with similar temperatures can therefore differ in their dependence on neighboring areas. The authors suggest that these differences could help planners consider whether cooling interventions should focus on a site itself or include its surroundings, a hypothesis that requires verification through physical simulations or field observations.

This work was conducted by researchers affiliated with The Hong Kong University of Science and Technology (Guangzhou) and the Department of Geography and Resource Management at The Chinese University of Hong Kong, with contributions from the Urban Morphology Studio at HKUST(GZ).
