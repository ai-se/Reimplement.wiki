# What does the figures mean?

The figure presented in this issue report has graphs which represent the
-  MMRE - Mean MRE over 20 repeats,
- STDS - Standard Deviation of MRE, 
- Minimum Rank - Median Minimum Rank
- Evaluation - Mean Training Set size for building models

For all the sub-graphs, **lower the better**

# What is the expected trends in the graph?
- Dumb method would have higher mmre and higher standard deviation
- Min Ranks of Dumb and Random-Progressive should be similar. Note: When looking at Min-Ranks make sure to look at the y-axis
- Evaluations of Dumb should be lower than Evaluations of Random Progressive

# What is Winning?

![wc-6d-c1-obj1](https://cloud.githubusercontent.com/assets/6147456/20336003/0b39f7c2-ab95-11e6-8562-56a75796dbe4.png)

Comments:
- In the subgraphs named MMRE and STDS, we see that dumb method is doing worse in both the measures (which is the excepted trend)
- If we look at the MinGraph subgraph, all the methods are able to find min-ranks. Don't worry about the variation since, the values of the y-axis is 0.0 and 1.0

# What is not so much winning?

![sol-6d-c2-obj2](https://cloud.githubusercontent.com/assets/6147456/20336016/241b2e8c-ab95-11e6-8132-05acc729bbed.png)

Comments:
- In subgraph 3, we see that min-rank discovered is still as not good as the 'non-dumb' methods, but the min-rank method found by the dumb method is just off by 2 points 2/2862.

# What is loosing?

![apache_allmeasurements](https://cloud.githubusercontent.com/assets/6147456/20336031/3d4ce36e-ab95-11e6-8b99-61028fc4b73d.png)

Comments:
- Even though the min-ranks found by all the techniques are similar (same after 0.2) the number of evaluations of dumb is higher than random-progressive


# Wins

![dune](https://cloud.githubusercontent.com/assets/6147456/20336143/015aaf7a-ab96-11e6-8f5a-21560faeb4e2.png)
![hsmgp_num](https://cloud.githubusercontent.com/assets/6147456/20336144/015c9a38-ab96-11e6-8238-aa67024be583.png)
![sol-6d-c2-obj1](https://cloud.githubusercontent.com/assets/6147456/20336145/01629e06-ab96-11e6-9f6a-02bad5aea5c5.png)

![lrzip](https://cloud.githubusercontent.com/assets/6147456/20336393/b20896f6-ab97-11e6-9cb8-20e8eb274d3b.png)

![wc-6d-c1-obj1](https://cloud.githubusercontent.com/assets/6147456/20336147/0162ed34-ab96-11e6-952e-102ffb500369.png)
![rs-6d-c3_obj2](https://cloud.githubusercontent.com/assets/6147456/20336149/01643d1a-ab96-11e6-8164-a19481a63d79.png)

![wc-6d-c1-obj2](https://cloud.githubusercontent.com/assets/6147456/20336181/2ce913ca-ab96-11e6-9e15-e3f650779734.png)

![wc rs-3d-c4-obj1](https://cloud.githubusercontent.com/assets/6147456/20336416/d6e7aa66-ab97-11e6-8720-c616c9a5cf0c.png)

![wc rs-3d-c4-obj2](https://cloud.githubusercontent.com/assets/6147456/20336179/2ce70bf2-ab96-11e6-9a39-3fbdb8a090be.png)
![wc sol-3d-c4-obj1](https://cloud.githubusercontent.com/assets/6147456/20336423/eb9a0134-ab97-11e6-9235-63999eb0ae6e.png)

![wc sol-3d-c4-obj2](https://cloud.githubusercontent.com/assets/6147456/20336436/fcb5a98c-ab97-11e6-9db5-7f12b48917f7.png)

![wc wc-3d-c4-obj1](https://cloud.githubusercontent.com/assets/6147456/20336444/0b025332-ab98-11e6-97ae-01d2de347457.png)

![wc wc-3d-c4-obj2](https://cloud.githubusercontent.com/assets/6147456/20336449/17e8eeee-ab98-11e6-9f3b-51b74cba85a8.png)


# Not so much Winning

![sort_256_obj2](https://cloud.githubusercontent.com/assets/6147456/20336390/a8561a70-ab97-11e6-9722-7c6dd01f8418.png)
![bdbc_allmeasurements](https://cloud.githubusercontent.com/assets/6147456/20336113/c09cf48e-ab95-11e6-8458-192fec9296a5.png)
![sol-6d-c2-obj2](https://cloud.githubusercontent.com/assets/6147456/20336111/c09beabc-ab95-11e6-8920-ee62f7339011.png)
![rs-6d-c3_obj1](https://cloud.githubusercontent.com/assets/6147456/20336112/c09c5696-ab95-11e6-9997-aa52ba79c1f8.png)


# Fails

![sql_allmeasurements](https://cloud.githubusercontent.com/assets/6147456/20336085/9c3eac7c-ab95-11e6-83ef-d3205c646e4a.png)
![x264_allmeasurements](https://cloud.githubusercontent.com/assets/6147456/20336086/9c413d7a-ab95-11e6-9552-0f8b8995bcca.png)
![apache_allmeasurements](https://cloud.githubusercontent.com/assets/6147456/20336087/9c413604-ab95-11e6-8ae6-7b9011642abf.png)
![wget](https://cloud.githubusercontent.com/assets/6147456/20336088/9c436618-ab95-11e6-9e49-97f821d273b0.png)
