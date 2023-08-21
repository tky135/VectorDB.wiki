# SPANN

Highly-efficient Billion-scale Approximate Nearest Neighbor Search

2021, NeurIPS, Microsoft, https://arxiv.org/abs/2111.08566

##### Index Structure
Store centroids of clusters in memory and other points on disk. Build an in-memory index for centroids. 

##### performance
SPANN is 2× faster than the state-of-the-art ANNS solution DiskANN to reach the same recall quality 90% with same memory cost in three billion-scale datasets. It can reach 90% recall@1 and recall@10 in just around one millisecond with only about 10% of original memory cost.

##### IDEAs

1. All full-precision
1. Can be efficiently scaled to a distributed system (while graph-based cannot). 
2. Balance the size of clusters by using a constraint clustering algorithm. 
3. Replace centroids with the point closest to the centroids to reduce a little searching. 
4. To avoid large computation during index build, use hierarchical clustering. 

![image](https://github.com/splatformlab/vectordb/assets/67192853/2099cf34-c818-4fe1-bf53-4aa5d6d57316)

5. To reduce cluster size, Assign only boundary vectors to multiple clusters. ie, assign a vector to a non-closest cluster iff the distance is close to minimum. 

![image](https://github.com/splatformlab/vectordb/assets/67192853/a942ede1-b880-496a-ae14-6d0102f4c3c5)

6. Avoid searching close clusters because they are likely to be both recalled by the in-memory index. Use RNG rule when assigning boundary vectors to clusters. Skip if the two clusters are close.

![image](https://github.com/splatformlab/vectordb/assets/67192853/f764adb0-3834-4db1-9270-d318426547b8)

7. Query aware searching. Instead of searching a fixed number of clusters, we search a non-closest centroid only if it’s distance is close to minimum. 

##### Problem
- They still need to build an in-memory index for 16% of the points(centroids) for spann to work well. 