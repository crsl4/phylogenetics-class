---
layout: default
title: The coalescent (ASTRAL)
nav_order: 19
---

# The coalescent (ASTRAL)

### Previous class check-up
- We studied the coalescent model on a species tree

### Learning objectives

At the end of today's session, you will be able to
- use ASTRAL software


{: .important-title}
> Pre-class work
>
> Read the paper: [ASTRAL](https://arxiv.org/abs/1904.03826)
>
> [Install ASTRAL](https://github.com/crsl4/phylogenetics-class/blob/master/exercises/install-astral.md)

# In-class discussion

**Time:** 20 minutes

**Instructions:** Based on the ASTRAL paper you read, discuss these questions in your group.

1. What is the input of ASTRAL? How is it different from the input of IQ-Tree and MrBayes?
2. What does ASTRAL assume about the gene trees?
3. What could go wrong if the gene trees are not well estimated?

{: .important }
**Take-home message:** always read carefully the paper and the documentation of any phylogenetic method you use

{: .note }
Create your own [cheatsheet](https://github.com/crsl4/phylogenetics-class/blob/master/exercises/software-cheatsheet.md) with description, strengths, weaknesses, assumptions and user choices (and other things you find relevant).

# Computer lab

**Time:** 55 minutes

**Instructions:** Up until now, you have followed the commands I provide for the computer lab. This time work individually or in teams to run ASTRAL on the toy data `song_mammals.424.gene.tre` (in the `test_data` folder that you downloaded with ASTRAL). You can follow the instructions in the [documentation](https://github.com/smirarab/ASTRAL/blob/master/astral-tutorial.md).

Keep good notes of all the steps you are running for ASTRAL in a md file (as we have done so far in class), and answer these questions:

1. Run ASTRAL, and save the species tree and the log in two files. How many species and how many gene trees do you have?

2. Find the normalized quartet score in the log. What does it tell you about the gene trees?

3. Plot the species tree in R, and root it. Which species is the outgroup? Note that the name of the file could be different depending on what you chose.
```r
library(ape)
tre = read.tree(file="song-astral.tre")
plot(tre)
nodelabels(text = tre$node.label)
```
R will give you a warning about the branch lengths, because ASTRAL does not estimate the branch lengths of the tips.

4. Note that ASTRAL has their own support values (not bootstrap) which are done by default. More info in [this paper](https://academic.oup.com/mbe/article/33/7/1654/2579300?guestAccessKey=). Which branches have the lowest support?

5. Find a very short internal branch (you can see the branch lengths in the tree file). What are the units of the branch lengths? What does a short branch mean in the coalescent model?

6. Write down an accompanying paragraph for a Methods section in the paper describing your ASTRAL analysis.

{: .note }
There is a newer version, [ASTRAL-IV](https://github.com/chaoszhang/ASTER/blob/master/tutorial/astral4.md), that the authors now recommend. We use ASTRAL-III in class because its tutorial explains the results in more detail. By default, the branch lengths are in coalescent units in ASTRAL-III, and in substitutions per site in ASTRAL-IV. To get coalescent units in ASTRAL-IV, add the option `--length CULength`.

## Homework

See the details of the Coalescent HW in [here](https://github.com/crsl4/phylogenetics-class/blob/master/exercises/hw-coalescent.md). 


