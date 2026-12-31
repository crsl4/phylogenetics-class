---
layout: default
title: Distance and Parsimony (theory)
nav_order: 8
---

# Distance and Parsimony methods (theory)

### Previous class check-up
- We studied the overview of phylogenetic inference and the main challenges

### Learning objectives

At the end of today's session, you will be able to
- explain both algorithms to reconstruct trees: 1) based on distances and 2) based on parsimony
- assess the strenghts and weaknesses of every approach
- use R for tree estimation based on distances or parsinomy

{: .important-title}
> Pre-class work
> 
> Optional readings: HB Ch 5-6, Baum Ch 7-8

{: .new-title }
> Stop and check
> 
> **Final project datasets:** First, let's check the different datasets that will be used in the final projects (google slides link in canvas).

{: .highlight }
**Phylogenetic inference:** Step 1) Choose the criterion to use: distances, parsimony, likelihood. Step 2) Search the space of trees until you find the optimum

# Phylogenetic methods

|  | Character-based methods | Non-character-based methods | 
| :---:   | :---: | :---:       | 
| Based on an explicit model of evolution | Likelihood methods | Distance methods |
| Not based on an explicit model of evolution | Parsimony methods | |

# Distance-based methods

**Goal:** Fit a tree to a matrix of pairwise genetic distances

## Computing the distances
- For every two sequences, the distance corresponds to the fraction of positions in which the two sequences differ (p-distance)
- The p-distance underestimates the true genetic distance $d$
- Thus, we do not use the p-distances as the pairwise distances but instead we estimate the number of substitutions that occurred by applying a specific evolutionary model


<div style="text-align:center"><img src="../assets/pics/fig5.2hb.png" width="750"/></div>

_Figure 5.2 in HB 5_


- We will assume that the genetic distances have been estimated using an appropriate evolutionary model (more on Lectures 9 and 12)
- The main distance-based tree building methods are:
  - cluster analysis
  - minimum evolution
- **Advantage of distance-based methods over parsimony or likelihood:** There are algorithms that produce the optimum tree without having to search the space of trees
  - Pros: You can get the tree in a scalable manner regardless of sample size
  - Cons: 
      - Algorithmic methods tend to be approximations, so they would approximate the optimum tree, but rarely achieve it
      - However, keep in mind that searching the space would not necessarily achieve the optimum either because many times the search is not exhaustive
    

## 1. Cluster analysis

- Constructs ultrametric trees (rooted trees in which all the end nodes are equidistant from the root)
- Only possible assuming a **molecular clock**:
  - [Zuckerland and Pauling](https://www.sciencedirect.com/science/chapter/edited-volume/abs/pii/B9781483227344500176) published two fundamental papers on the evolutionary rate of proteins
  - They noticed that the genetic distance of two sequences coding for the same protein on different species seems to increase linearly with divergence time
  - This seems to imply that the rate of evolution for any given protein is constant: existence of a molecular clock
  - This assumption is used for dating the divergences in the tree
  - The molecular clock assumption aligns with the neutral theory of evolution (vs positive selection theory) and implies that deviations from clock-like behavior may reveal adaptive evolution, relaxing functional constraints or changes in effective population size
  - How to test the clock hypothesis? HB 11
- Constructs ultrametric trees (rooted trees in which all the end nodes are equidistant from the root)

<div style="text-align:center"><img src="../assets/pics/Fig11.1HB.png" width="550"/></div>

_Figure 11.1 in HB11_  

- Options for Cluster Analysis: 
  - UPGMA: unweighted-pair group methods with arithmetic means
  - WPGMA: weighted-pair group methods with arithmetic means
- Cluster analysis is extremely sensitive to unequal rates in different lineages


### UPGMA/WPGMA Algorithm

Input: Matrix of pairwise distances

1) Group together the two taxa with smallest distance (say A, B)

2) Compute the distance from AB to every other taxa

WPGMA: $d_{(AB)k} = \frac{d_{A,k}+d_{B,k}}{2}$ (simple average)

UPGMA: $d_{(AB)k} = \frac{N_A d_{A,k}+N_B d_{B,k}}{N_A + N_B}$ (averaged by number of taxa in the cluster)

3) Repeat until all taxa are clustered

{: .highlight }
We are not searching the space of trees here. This is an algorithm that returns a tree that agrees with the distances provided.


## Cluster analysis example

**In-class dynamic:** (_Box 5.1 in HB11_) Find the WPGMA tree for the distance matrix below.

```
   A  B  C  D  E  F 
A
B  2  
C  4  4 
D  6  6  6
E  6  6  6  4
F  8  8  8  8  8
```

{: .warning-title}
> youtube
>
> Watch the complete algorithm in [YouTube video](https://youtu.be/jLQAwlODdCo).
>
> <iframe src="https://www.youtube.com/embed/jLQAwlODdCo" width="100%" height="400" allowfullscreen frameborder="0" referrerpolicy="strict-origin-when-cross-origin" title="YouTube video"></iframe>


## 2. Minimum evolution
- We want to reconstruct a tree with minimum length
- The length of the tree is inferred from the genetic distances
- It does not reconstruct ultrametric trees, but additive trees
- An additive tree is a tree that satisfies the four-point metric condition: $d_{AB}+d_{CD} \leq max(d_{AC}+d_{BD},d_{AD}+d_{BC})$
- Additive trees are always a better fit to distances under non-clock-like behavior
- There is an algorithm to estimate the ME tree: neighbor-joining (NJ) [(Saitou and Nei, 1987)](https://pubmed.ncbi.nlm.nih.gov/3447015/)
- NJ tree is the same as the ME tree only if distances are additive to begin with, but it has been shown that the NJ tree can be very similar to the ME tree most of the times
- NJ is better that UPGMA/WPGMA under unequal rates of evolution


### NJ Algorithm

Input: Matrix of pairwise distances

1. Compute the net divergence $r$ (sum of distances) for every end node: $r_j = \sum_i d_{ij}$
2. Create a rate-corrected distance matrix: $M_{ij} = d_{ij} - \frac{r_i+r_j}{N-2}$
3. Define the new node that groups taxa $i$ and $j$ for which $M_{ij}$ is minimal (say A,B)
4. Compute the branch lengths from new node U to A and B: $S_{AU} = \frac{d_{AB}}{2} + \frac{r_A - r_B}{2(N-2)}$
5. Compute new distances from node U to every other end node: $d_{kU} = \frac{d_{Ak}+d_{Bk}-d_{AB}}{2}$
6. Repeat the steps


## Minimum evolution example

**Homework (not in canvas):** Find the NJ tree for the distance matrix below.

```
   A  B   C  D  E  F 
A
B  5  
C  4  7 
D  7  10  7
E  6  9   6  5
F  8  11  8  9  8
```

{: .warning }
_Box 5.2 in HB11:_ Note that there are many errors in the book.

{: .warning-title}
> youtube
>
> See this [YouTube video](https://youtu.be/n1BEd05IpEk) with all the steps in the algorithm.
>
> <iframe src="https://www.youtube.com/embed/n1BEd05IpEk" width="100%" height="400" allowfullscreen frameborder="0" referrerpolicy="strict-origin-when-cross-origin" title="YouTube video"></iframe>


# Parsimony-based methods

- Character-based data: 4 nucleotides ACGT or 20 aminoacids => matrix of aligned characters
- It does not rely on models of evolution
- One seeks the tree that minimizes the amount of evolutionary change required to explain the data
- Justification: 
  - Ockham's razor: when two hypothesis provide equally valid explanations for a phenomenon, the simpler one should always be preferred
  - More character-state changes imply a more complex hypothesis because homoplasy (sharing identical character states that cannot be explained by inheritance from a common ancestor) is an _ad hoc_ hypothesis
- Parsimony represents a useful fall back method when model-based methods cannot be used due to computational limitations


## Assumptions
- Parsimony methods are most effective when rate of evolution is slow, but this is not a necessary assumption
- Parsimony methods can perform well under high rates of evolution as long as there are no pathological inequalities (long-branch attraction: Felsenstein zone)
- The only real assumption of parsimony is independence among characters


## Methodology

1. Determine the amount of character change required to explain the data by a given tree
2. Search over all possible tree topologies


We need to be able to calculate the length (parsimony score) of a proposed tree which is defined as the amount of character change implied by a most parsimonious reconstruction of internal nodes. Just as in MSA, we need to have costs for substitutions (equal costs or unequal costs).

**Example:** Evaluate the length of the `((W,Y),(X,Z));` tree given the site:
```
W:G
X:C
Y:A
Z:C
```

- Note that this is only one site! We need to repeat this process for every site and add up the lengths
- More on Newick (parenthetical) format [here](https://en.wikipedia.org/wiki/Newick_format) and [Instagram photo](https://www.instagram.com/p/DChwR5evREo/?utm_source=ig_web_copy_link&igsh=MzRlODBiNWFlZA==) of the restaurant where the Newick format was invented

{: .warning-title}
> youtube
> 
> Watch the full algorithm in this [YouTube video](https://youtu.be/lJaFPek3eAc)
>
> <iframe src="https://www.youtube.com/embed/lJaFPek3eAc" width="100%" height="400" allowfullscreen frameborder="0" referrerpolicy="strict-origin-when-cross-origin" title="YouTube video"></iframe>

Just as in MSA, we cannot do this by hand and there are dynamic programming algorithms that help us (what was dynamic programming?): 
- Fitch algorithm (HB Box 8.2) for equal costs
- Sankoff algorithm (HB Box 8.1) for unequal costs


### Fitch algorithm
1) Root the tree in a random place (parsimony score is not affected by the root)

2) Calculate the state-set $X_i$ for each internal node $i$ corresponding the set of states that can be assigned to each node so that the minimum possible length of the subtree can be achieved. Let $L(i)$ and $R(i)$ be the left and right child descendant nodes of $i$ respectively.

2.1) Form the intersection of the two child state sets: $X_{L(i)} \cap X_{R(i)}$

2.2) If the intersection is non-empty, set $X_i$ equal to this intersection and the accumulated length for this node as the sum of the accumulated lengths for the two child nodes: $s_i=s_{L(i)}+s_{R(i)}$

2.3) If the intersection is empty, let $X_i$ be equal to the union of the two child sets: $X_{L(i)} \cup X_{R(i)}$ and set the accumulated length for this node as the sum of the accumulated lengths for the two child nodes _plus one_: $s_i=s_{L(i)}+s_{R(i)}+1$
  
  
**Example:** Evaluate the length of the `((W,Y),(X,Z));` tree given the site:
```
W:G
X:C
Y:A
Z:C
```
using the Fitch algorithm.


{: .warning-title}
> youtube
> 
> Watch the full algorithm in this [YouTube video](https://youtu.be/bZdEkYyq2hQ).
>
> <iframe src="https://www.youtube.com/embed/bZdEkYyq2hQ" width="100%" height="400" allowfullscreen frameborder="0" referrerpolicy="strict-origin-when-cross-origin" title="YouTube video"></iframe>

{: .highlight }
**Homework (not in canvas):** Redo the algorithm with different root positions to verify that you get the same length

{: .highlight }
**Phylogenetic inference: Maximum Parsimony (MP) tree:** Step 1) Evaluate the parsimony score of a given tree (length) with Fitch algorithm. Step 2) Search the space of trees until you find the optimum.

{: .warning }
**Some downsides:** Parsimony methods have been shown to produce inconsistent trees. Read more in [Felsenstein 1978](https://academic.oup.com/sysbio/article/27/4/401/1734959?login=true)
