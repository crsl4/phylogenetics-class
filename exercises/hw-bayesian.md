---
layout: default
nav_exclude: true
---

# Bayesian Inference HW

**Objective:** Estimate a Bayesian tree with your own data, and add it to your manuscript for _The Fake Journal of Real Trees_.

**Instructions:**

Use the gene you chose for the semester, and the alignment you selected for your project. You only need one alignment this time.

1. Convert your alignment to the nexus format in R:
```r
library(ape)
aln = read.FASTA("my-alignment.fasta") ## add type="AA" for amino acids
write.nexus.data(aln, file="my-alignment.nex") ## add format="protein" for amino acids
```
2. Write your MrBayes block, and run MrBayes. Start early! See the [computer lab notes](https://crsl4.github.io/phylogenetics-class/lecture-notes/lecture12-2.html), and read the [MrBayes tutorial](https://github.com/gdw-workshop/2018_GDW_Workshop/blob/master/exercises/MrBayesTutorial.md) to choose the model, priors and MCMC settings for your data
    - Use at least two runs (`nruns=2`)
3. Check the convergence in Tracer: the trace plots and the ESS. If the ESS is lower than 200, run more generations
4. Plot your tree with the posterior probabilities, and root it with your outgroup
5. Write in your reproducible script (`notebook-log.md`):
    - Your MrBayes block and the commands you used
    - Your notes about the convergence
6. Update your manuscript (`manuscript.md`) with the [two parts below](#update-your-manuscript). Save your figures in your `figures` folder
7. Git add, git commit and git push. Open `manuscript.md` on GitHub, and check that you can see your figures
8. Submit the link to your commit in canvas. This commit should have your reproducible script, your manuscript and your figures

**Note:** Do not put your data or your alignments on GitHub.

## Update your manuscript

Write in full sentences, as in a real paper:

- **Methods: Bayesian inference (1-2 paragraphs).** Describe the method you used, with the version of MrBayes, and cite the papers. Answer these questions:
    - **Model:** which model of evolution did you use, and why?
    - **Priors:** which priors did you choose, and what do they assume?
    - **MCMC:** how many generations, runs and chains did you use, and what was the burnin?
    - **Convergence:** how do you know that the chain converged?
- **Results: Bayesian tree (1-2 paragraphs, and 2 figures: the tree and one trace plot).** Describe the tree and its posterior probabilities, and compare it with your maximum likelihood tree

Your manuscript will be reviewed by another student in the next round of peer review!
