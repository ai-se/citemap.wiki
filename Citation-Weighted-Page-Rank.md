## PageRank

PageRank was initially developed by Page et.al.[1] in 1999. Ding et.al. propose a framework to modify PageRank to add a weight component[2]. The intrinsic nature of PageRank accounts for collaboration due to the underlying Markov chain. But to account for the individual contribution of an author we weigh the algorithm proportional to the total citations.
The weighted PageRank of an author **a<sub>i</sub>** is defined as follows.




### Steps:
1. Initialize **W** to a square matrix of size **N** where **N** is the number of authors. Each cell in the matrix represents the collaboration between authors. For example **W<sub>ij</sub>** represents the collaboration between author **i** and author **j**.
2. Initialize PR to a a square matrix of size N as well using a uniform random distribution between 0 and 1.
3. For each randomly select an author and update PR(a<sub>i</sub>)using the following equation.

<img width="372" alt="screen shot 2017-05-18 at 6 11 45 pm" src="https://cloud.githubusercontent.com/assets/5582924/26225524/8886d2a4-3bf5-11e7-8f0b-8be6289ea098.png">

where **θ** is the probability of collaboration set between 0 and 1. A high value of **θ** leads to more faster convergence but can result in instability while a low value leads to slower convergence. **W(a<sub>i</sub>)** represents the weight associated with an author in this case we use the number of citations as the weight. **W(a<sub>i</sub>)** represents the collaborators of an author **a<sub>i</sub>**. For our experiments, we use **θ** = 0.4. 

### Result:

#### Top 1% authors ranked using page rank.

![page_rank_scores](https://cloud.githubusercontent.com/assets/5582924/26226112/792fee96-3bf8-11e7-9fbd-89c5c8177036.png)

Comparing against other measures:
* **Infl**: Total citations of the authors.  
* **CoA**: Total number of co-authored articles.
* **Frac**: Represents the fractional credit per co-author which is the cumulative citation count for each article weighted by the unit fractional credit. Unit fractional credit is the contribution of an author towards an article defined as the reciprocal of number coauthors in an article. 
* **Harm**: Represents the harmonic credit per co-author which is the cumulative citation count for each article weighted by the unit harmonic credit based on the co-author's position. 

#### Top 20 authors between 2009-2016 in SE using page rank compared to other measures:
<img width="434" alt="screen shot 2017-05-18 at 6 37 36 pm" src="https://cloud.githubusercontent.com/assets/5582924/26226227/22287342-3bf9-11e7-82fa-4091e4fa3cb1.png">

#### Top 20 authors between 1992-2016 in SE using page rank compared to other measures:
<img width="392" alt="screen shot 2017-05-18 at 6 37 51 pm" src="https://cloud.githubusercontent.com/assets/5582924/26226228/2231fad4-3bf9-11e7-8e44-4d48df9d21f0.png">


### References
[1] L.  Page,  S.  Brin,  R.  Motwani,  and  T.  Winograd,  "The pagerank citation ranking: 
 order to the web." Stanford InfoLab, Tech. Rep., 1999.

[2] Y. Ding, E. Yan, A. Frazho, and J. Caverlee, "Pagerank for ranking authors in co-citation  networks." Journal  of  the  American  Society  for  Information  Science  andTechnology, vol. 60, no. 11, pp. 2229–2243, 2009.