---
layout: default
title: "Peer Review 5: Bayesian"
nav_order: 19.5
---

# Peer Review 5: Bayesian

Your manuscript for _The Fake Journal of Real Trees_ now has a Bayesian tree! In this fifth round, the reviewers look at your priors, your MCMC and its convergence.

### Learning objectives

At the end of today's session, you
- will be able to review the Bayesian analysis of a manuscript, and the script behind it
- will be able to justify your choice of priors, and judge if an MCMC converged

{: .important-title }
> Pre-class work
>
> None.

# In-class activity: You are the reviewer (Bayesian)

Total time: 75 minutes

**Instructions:** We will make new pairs in class. You do not need to work with the same person as in the previous rounds. As before, everyone is first a **reviewer** and then an **author**, and reviewers and authors only communicate in writing. Remember: a good review is specific, constructive and respectful.

1. **Start (5 minutes):** make the pairs, and share the links to your GitHub repos
2. **Read as a reviewer (15 minutes):** open the repo of the author, and read two files:
    - `manuscript.md`: the Bayesian methods, the tree and the trace plot
    - `notebook-log.md`: the reproducible script with the commands and notes
3. **Write your review (20 minutes):** open an issue in their repo called "Peer Review 5" with:
    - **Summary:** what did the author do, and what does the tree show? (2-3 sentences)
    - **Strengths:** one thing that is done well
    - **Reproducibility (script):** is the complete MrBayes block there? Could you get the same tree with only this script and the data? What is missing?
    - **Methods (manuscript):** did the author answer the four questions of the [Bayesian Inference HW](https://github.com/crsl4/phylogenetics-class/blob/master/exercises/hw-bayesian.md#update-your-manuscript) (model, priors, MCMC and convergence)? Are the answers correct, and do they match the script?
    - **Results (manuscript):** look at the trace plot: do you agree that the chain converged? Is the tree rooted with the outgroup, and does it have the posterior probabilities? Does the text trust clades with low posterior probability?
    - **Justification:** ask the author to justify one choice, for example a prior or the burnin
    - **Suggestion:** one change that would improve the manuscript for publication
4. **Respond as an author (15 minutes):** reply in the issue to every comment. Explain what you will change, or defend your choice. Your response is due at the end of class
5. **Whole group discussion (20 minutes):** did your chain converge in the first run? Did the Bayesian tree agree with your maximum likelihood tree? Were the posterior probabilities higher than the bootstrap support? Why?

# Homework: Revise your work

1. Make the changes that you promised to the reviewer, in your manuscript and in your script. If your chain did not converge, run more generations and update your tree
2. Git add, git commit and git push
3. Submit in canvas:
    - The link to the review you wrote
    - The link to the review you received, with your response
    - The link to the commit with your changes
