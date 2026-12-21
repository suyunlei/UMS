---
title: "Accepted at AAAI 2027: Graph-Context Profiling for Spatial GNN Validation"
image: images/aaai-2027-gcp-cv-paper.png
tags:
    - research
    - urban-morphology
    - publication
    - graph-neural-networks
    - spatial-cross-validation
---

UMS's latest research, accepted to the main track of the AAAI Conference on Artificial Intelligence (AAAI 2027), introduces GCP-CV, a graph-context-based spatial cross-validation method for testing how sensitive the evaluation of spatial graph neural networks is to the choice of partition.

The paper, "Beyond Holdout Geometry: Graph-Context Profiling for Spatial GNN Validation," was authored by Minwei Zhao, Sitao Fang, Stephen Law, Guangyu Xiang, Dailuo Zhang, Yunlei Su, Jiawang Du, and Cai Wu. It is available at https://doi.org/10.48550/arXiv.2612.12496.

GCP-CV measures the neighborhood differences between training and test areas before model training, and uses them to select two partitions that are similar in spatial geometry. The study covers four prediction tasks: median housing value in Boston, per-capita prescriptions for anxiety-related medication in London, the poverty rate in India, and county-level homicide rates in the United States. Across 20 pairs of matched partitions, the median discrepancy ratio was 4.19, and 19 of the pairs exceeded a factor of three.

In Boston and India, two-thirds of the paired comparisons selected different best models. When the model selected under one partition was evaluated under the other, the error rose by as much as 15.2%. After graph context was used to match the validation partitions, the extra error caused by model selection in Boston fell by 12.4% in relative terms. The code and project page are available at https://github.com/MinweiZhao/GCP-CV.

This work was conducted by researchers affiliated with The Hong Kong University of Science and Technology (Guangzhou) and the Department of Geography and Resource Management at The Chinese University of Hong Kong, with contributions from the Urban Morphology Studio at HKUST(GZ).
