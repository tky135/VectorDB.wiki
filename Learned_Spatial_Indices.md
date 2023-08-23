Build a learned 2-D index(theoretically N-D): 

1. Order the points: build a mapping from 2-D points to 1-D values and order by the 1-D values

1. map 2-D points to their rank space so that they are more evenly distributed

2. STORE THE DATA according to the order defined above

3. Learn a neural network to directly map from 2-D coordinates to rank (Why define & learn)

4. Calculate a MAXIMUM error bound

5. If the mapping(space-filling curve) is well-designed (rank is reasonable), we can enable efficient window query 

6. KNN query is derived from window queries in the most straightforward way possible

7. difference from 1-D learned index: need to define a rank and store in that rank
