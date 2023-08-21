# DiskANN
Fast Accurate Billion-point Nearest Neighbor Search on a Single Node

2019, NeurIPS, Microsoft Research India, https://papers.nips.cc/paper_files/paper/2019/hash/09853c7fb1d3f8ee67a61b6bf4a7f8e6-Abstract.html

##### High-level Ideas

- Trading index size for performance
  1. Store full-precision vectors on SSDs. 
  2. Build a denser graph by setting $\alpha > 1$ to the pruning algorithm. 
- Utilize the bandwidth of SSDs
  1. Piggyback the full-precision vectors along with the neighbors in the same 4KB page. 
  2. Do beam search to expand $W > 1$ vertices in a single disk read. 
  3. Set $\alpha > 1$ to the pruning algorithm to obtain a graph with higher out-degrees, lower diameter. 

##### Index Structure

- Store the compressed vectors in memory and graph on disk. 

##### Performance

- On the billion point SIFT1B bigann dataset, DiskANN serves > 5000 queries a second with < 3ms mean latency and 95%+ 1-recall@1 on a 16 core machine

##### IDEAs

1. Basically putting NSG to SSDs and design optimization techniques. 
2. Add a tunable parameter $\alpha$ to the pruning procedure during index build to allow for farther connections(denser graph, less hops when searching)
3. Store the full-precision vectors along with the neighbors in the same 4 KB page. Piggyback the full precision vectors so that we can use full-precision vectors for re-ranking in the $L $ vectors returned. 
4. Problem: can’t put all full-precision vectors in memory when building the graph. Solution: get overlapping k-means clusters, build graph for each cluster and take union of the graph edges. 
5. “beam search”. To utilize the SSD bandwidth, expand a number of vertices in one SSD fetch.
6. cache frequently used vertices in memory. 
##### Appendix: Procedure for a graph-based index

###### Training

1. train compressing algorithm if needed

###### Building

1. Initialize the graph randomly to be well-connected . 
2. Iterates through all points randomly. For each point $p$, run GreedySearch with $L=k=1$ on point $p$. The candidate set for $p$'s new neighbors is chosen to be the vertices visited during the search. 
3. Run RobustPrune on the candidate set. 

###### Searching

1. run GreedySearch, keep $L > k$ candidates 
2. re-rank among the L candidates to get k nearest neighbors. 
![image](https://github.com/splatformlab/vectordb/assets/67192853/cebb3ffa-905a-4e24-8ecb-9d08a2988e7e)

![image](https://github.com/splatformlab/vectordb/assets/67192853/88d1d67b-8970-448f-836e-a0d42c990c1b)


