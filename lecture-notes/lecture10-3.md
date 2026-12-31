---
layout: default
title: Maximum Likelihood (IQ-Tree)
nav_order: 14
---

# Maximum Likelihood (IQ-Tree)

### Previous class check-up
- We studied the algorithms for maximum likelihood and focused on the main contributors to good or poor performance

### Learning objectives

At the end of today's session, you will be able to
- explain in details the IQ-Tree inference methods
- use IQ-Tree software to estimate a tree, quantify its support, and root it

{: .important-title}
> Pre-class work
>
> Read the papers :
>  - [IQ-Tree1](https://academic.oup.com/mbe/article/32/1/268/2925592?login=true)
>  - [IQ-Tree2](https://academic.oup.com/mbe/article/37/5/1530/5721363?login=true)
>
> [Install IQ-Tree](https://github.com/crsl4/phylogenetics-class/blob/master/exercises/install-iqtree.md)


# In-class discussion

## Group work (20 minutes)

**Instructions:** Based on the IQ-Tree papers you read, discuss these questions in your group. These are the four things to care about in maximum likelihood: starting tree, model of evolution, data quality and convergence.

1. Starting tree
- How does IQ-TREE generate or accept starting trees?
- Any novel methods (e.g., random vs parsimony starting trees)?

2. Model of evolution
- What automatic model selection options exist?
- What are the assumptions or limitations of the model you choose?

3. Data quality
- How does IQ-TREE handle missing data or poorly aligned regions?
- Any quality control features?

4. Convergence
- How does IQ-TREE optimize the likelihood?
- How does IQ-TREE detect if optimization is complete?

5. Optional extra credit:
- Find one recommendation from the paper about speed vs accuracy trade-offs.

{: .important }
**Take-home message:** always read carefully the paper and the documentation of any phylogenetic method you use

{: .note }
Create your own [cheatsheet](https://github.com/crsl4/phylogenetics-class/blob/master/exercises/software-cheatsheet.md) with description, strengths, weaknesses, assumptions and user choices (and other things you find relevant).

# Computer lab

Time: 55 minutes

We will use the `primatesAA` data again. For now, we will use the alignment from MUSCLE, but it would be interesting to compare to other alignments.

## Part 1: Model and tree (15 minutes)

```shell
iqtree3 -s primatesAA-aligned-muscle.fasta
```

{: .highlight}
Which is the best model according to IQ-Tree? Do AIC and BIC choose the same model? What does the name of the model mean?

Read carefully the output file as it provides information on starting tree and parameters used. No information found on convergence criteria, but they do provide information on how long it took to converge.

IQ-Tree produces the following output files:
```
Analysis results written to: 
  IQ-TREE report:                primatesAA-aligned-muscle.fasta.iqtree
  Maximum-likelihood tree:       primatesAA-aligned-muscle.fasta.treefile
  Likelihood distances:          primatesAA-aligned-muscle.fasta.mldist
  Screen log file:               primatesAA-aligned-muscle.fasta.log
```

## Part 2: Plot and root the tree in R (15 minutes)

We can do a quick and dirty plot in R:

```r
library(ape)
tre = read.tree(file="primatesAA-aligned-muscle.fasta.treefile")
plot(tre)
```

First, we note that the tree does not seem to be rooted correctly.

{: .important-title}
> very important
>
> Maximum likelihood methods are uncapable of inferring the place of the root. We always have to root the estimated tree afterwards with an outgroup.

```r
plot(tre)
nodelabels()

rtre = root(tre, node=31, resolve.root=TRUE)
plot(rtre)
```

{: .warning}
Common mistake in final project: forget to root the estimated trees!

{: .important }
> **Check at home:**
> 
> How does this tree compare to the one estimated with a different alignment? We used the alignment from MUSCLE (`primatesAA-aligned-muscle.fasta`), but we also have the alignment from ClustalW (`primatesAA-aligned.fasta`). Note that the node to root the tree can have a different number.

## Part 3: Bootstrap (15 minutes)

It is not enough to estimate the ML tree, we also want to quantify support with non-parametric bootstrapping.
We call this non-parametric bootstrapping because we resample our alignment columns with replacement and rebuild trees many times to see which clades are consistently recovered.

We use the flag `-B 1000` to run 1000 replicates of the ultrafast bootstrap. Note that we don't do model selection anymore to reduce computational time: we choose the best model by IQ-Tree. Last, we need to add a prefix because it does not let us overwrite original files produced.

```
iqtree3 -s primatesAA-aligned-muscle.fasta -m Q.BIRD+G4 -B 1000 --prefix primatesAA-aligned-muscle.fasta-iqtree-bootstrap
```

We can plot again the tree with bootstrap support in R:

```r
library(ape)
tre = read.tree(file="primatesAA-aligned-muscle.fasta-iqtree-bootstrap.treefile")
plot(tre)
nodelabels()

rtre = root(tre, node=31, resolve.root=TRUE)
plot(rtre)
nodelabels(rtre$node.label)
```

{: .highlight}
How do we interpret those numbers? With the ultrafast bootstrap, we trust a clade when its support is 95 or more. Which clades have low support?

## Part 4: Your own data (10 minutes)

Start the same analysis with your own alignment. This is the beginning of the Maximum Likelihood HW.

# Optional work from home: RAxML

RAxML is another widely used software for maximum likelihood. Read the papers and follow the steps in the [RAxML notes](https://crsl4.github.io/phylogenetics-class/lecture-notes/lecture10-2.html).

# Learn more!

- [IQ-Tree tutorial](https://iqtree.github.io/workshop/molevol_tutorial2026) with turtle data and many genes
- [IQ-Tree documentation](https://iqtree.github.io/doc/)

# Homework

See the details of the Maximum Likelihood HW in [here](https://github.com/crsl4/phylogenetics-class/blob/master/exercises/hw-ml.md). 

