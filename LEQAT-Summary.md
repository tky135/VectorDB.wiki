# LEarnd Query-Aware OpTimizer

Learning-based query optimization for multi-probe approximate nearest neighbor search

2023, VLDB, SJTU, https://link.springer.com/article/10.1007/s00778-022-00762-0

##### High-level Ideas/Problems Identified

Approaches that include clusters(called multi-probe ANNS) are common. For a given query, the first step is to find some closest clusters. However, KNNs are not distributed uniformly among those closest clusters. So different configurations should be applied to different clusters for further searching. Previous SOTA uses fixed configuration for these clusters. 

![image](https://github.com/splatformlab/vectordb/assets/67192853/7ba91eac-2a77-4624-b59e-19d89f980b17)

##### Index Structure

Cluster + Flat or Cluster + Graph

##### Performance

The results show that LEQAT
consistently reduces the latency by up to 58% and improves the throughput by up to 3.9 times.

##### IDEAs

1. One prediction of the kNN distribution estimator in LEQAT takes 0.05 - 0.2ms. 

1. Machine learning approach to estimate $f_i(q, k)$, the KNN distribution among the clusters. Use simple three-layer linear layer with softmax. 

2. Use Dynamic programming to solve the optimization problem. Estimate unknow values by making heuristic assumptions. 

##### Problem

- Using simple linear layers to estimate $f_i(q, k)$ means either we need to re-train the model for a different $k$, or it's assuming that $f_i(q, k)$ is invariant to $k$, which is unlikely to be true. 



