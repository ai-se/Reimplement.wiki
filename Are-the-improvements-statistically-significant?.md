# Hypothesis
To find the most efficient configuration for a given workload, an accurate model of the system is not required. Rather a dumb model is 'good enough'.

# How to build this 'good enough' model?
- Split the data into 40-20-40 partitions, which are training, validation and testing dataset
- Progressive sample the configurations and build a CART model (from Guo, 2013)
- Use a new measure called **rank difference** which is mean of (actual rank - predicted rank) over the validation data. Please note that the ranks (relative ranks) of validation set is known
- Stopping Criteria: If the mean rank difference doesn't reduce in three contiguous generations, then stop

# What is minimum rank found?
- Given a software and a representative  workload, the task of a practitioner is to find the best possible configuration for the system. This can rephrased as if we sort the list of configuration based on their performance values, we need to find the configuration corresponding to the least performance score aka rank 1. Minimum rank is the lowest actual rank achieved by the models on the testing data.

# Comparisions
- Progressive Sampling: 
Progressively increase the size of the testing dataset until the prediction accuracy (mmre) doesn't reach a particular threshold (10%) in this case.
- Projective Sampling:
Using heuristic called feature-frequencies an initial population is generated and use to estimate the learning curve. Once the learning curve is found, the optimal size of the training set it also known. [code](https://github.com/vivekaxl/ase_extn_new)

 

# Summary of Results
- Wins **(15/22)**, Not so much wins (3/22), Loss (4/22)
### Not so much wins? 
Using really less number of configuration when compared with other two methods
- BDBC - 35 < 44/203 
- rs-6d-c3-obj1 - 25 < 452/653
- sol-6d-c2-obj2 - 26 < 323/1143
where as the min ranks found are statistically significantly worse than competing methods. But if you look at the minimum ranks found: BDBC 2/2561 (median 2 out of 2561 possible configurations), rs-6d-c3-obj1 2/3840 and sol-6d-c2-obj2 5/2862.

### Losses
The rank method uses more number of configuration. This is because all the data sets can be used to build accurate models with few number of configurations for eg SQL and hence terminates much faster. Our counter to these results would be in the real world, it is difficult to find systems which are so accurate. I don't have a reference to this statement but I am looking for one.
