---
title: "Accepted at AAAI 2027: GeoFedGNN for Unified Urban Federated Graph Learning"
image: images/aaai-2027-geofedgnn-paper.png
tags:
    - research
    - urban-morphology
    - publication
    - graph-neural-networks
    - federated-learning
---

UMS's latest research, accepted to the main track of the AAAI Conference on Artificial Intelligence (AAAI 2027), introduces GeoFedGNN, a unified federated graph learning framework that allows institutions to collaboratively train graph neural networks on urban and regional data while keeping their original data local.

The paper, "GeoFedGNN: Unifying Urban Graph Federation through Ownership-Conditioned Transfer," was authored by Minwei Zhao, Guangyu Xiang, Zhecheng Shi, Dailuo Zhang, Filip Biljecki, Weiming Zhuang, Qiming Liu, and Cai Wu. It is available at https://doi.org/10.48550/arXiv.2612.13178.

GeoFedGNN describes how urban data are distributed in terms of attribute ownership and spatial ownership. These two dimensions define vertical federation, in which different agencies hold different indicators for the same locations; horizontal federation, in which different jurisdictions hold separate regions; and hybrid federation, which combines both. The distribution of data determines which feature representations or model parameters participants share during training.

The team evaluated the framework by predicting per-capita prescriptions for anxiety-related medication across London, covering 33 jurisdictions, 4,994 Lower-layer Super Output Areas (LSOAs), and 155 census and environmental indicators. In the hybrid setting, the jurisdiction boundaries were retained and census and environmental indicators were assigned to two simulated agencies. Citywide weighted averaging of model components achieved a test R-squared of 0.617. When each jurisdiction trained its own fusion and prediction layers and matching encoders were shared only within groups of jurisdictions, the test R-squared rose to 0.835, exceeding the 0.806 achieved when jurisdictions trained independently. In an experiment where environmental data were retained only for the six largest jurisdictions, the other 27 jurisdictions still collaborated through their census encoders, reducing their mean absolute error by 17% compared with independent training.

Further experiments on land surface temperature in Shenzhen and poverty rates in India showed that the most effective extent of sharing depends on the prediction task. The code and project page are available at https://github.com/MinweiZhao/GeoFedGNN.

This work brought together researchers from The Hong Kong University of Science and Technology (Guangzhou), the National University of Singapore, Sony AI, and Renmin University of China, with contributions from the Urban Morphology Studio at HKUST(GZ).
