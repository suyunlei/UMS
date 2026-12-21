---
title: "AAAI 2027 Accepts UMS Study on Cross-Validation and Performance Evaluation of Spatial Graph Neural Networks"
image: images/aaai-2027-gcp-cv-framework.png
tags:
    - research
    - urban-morphology
    - publication
    - graph-neural-networks
    - spatial-cross-validation
---

AAAI 2027 has accepted a paper by our team at The Hong Kong University of Science and Technology (Guangzhou), in collaboration with The Chinese University of Hong Kong, that is specifically devoted to cross-validation for spatial graph neural networks.

In urban prediction, it is common to hold out an area as the test set. The problem is that, for patches of the same size, a different way of partitioning can change which model is selected as the "best."

The idea behind GCP-CV is straightforward: before training, check how similar the neighborhoods of the training and test areas are. It simulates message passing, computes the "graph context" of each area, and then selects two partitioning schemes that are similar in spatial geometry but differ most in their neighborhoods.

The experiments show that, under the same set of rules, the neighborhood differences of the two partitions can differ several-fold. On the Boston and India data, two-thirds of the paired comparisons selected different "best models." Even more sobering, when the model selected under one partition was tested under the other, the error rose by as much as 15.2%.

However, once this measure was added, the extra error caused by model selection fell by 12.4% in relative terms. The code is open source. In future studies of this kind, researchers can compute the differences before training to see whether their conclusions are really stable.

Paper: [https://arxiv.org/abs/2612.12496](https://arxiv.org/abs/2612.12496)

Code and project page: [https://github.com/MinweiZhao/GCP-CV](https://github.com/MinweiZhao/GCP-CV)
