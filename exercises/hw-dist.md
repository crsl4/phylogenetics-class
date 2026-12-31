---
layout: default
nav_exclude: true
---

# Distance and Parsimony HW

**Objective:** Estimate a distance-based tree and a parsimony-based tree with your own data, compare them, and add them to your manuscript for _The Fake Journal of Real Trees_.

**Instructions:**

Use the gene you chose for the semester, and the alignment you selected in the Alignment HW.

1. Estimate a distance-based tree with the `ape` R package. See the [computer lab notes](https://crsl4.github.io/phylogenetics-class/lecture-notes/lecture8-2.html) for the commands
    - The function `dist.dna` is only for nucleotides. If you have amino acids, use `dist.ml` from the `phangorn` R package
2. Estimate a parsimony-based tree with the `phangorn` R package
3. Compare your two trees. Look for:
    - One group that appears in both trees
    - One group that appears in only one tree
    - Anything that looks strange, like a very long branch or a species in an unexpected place. If so, go back to your alignment: is it the cause?
4. Write in your reproducible script (`notebook-log.md`):
    - The commands you used
    - Your notes from the comparison of the two trees
5. Update your manuscript (`manuscript.md`) with the [two parts below](#update-your-manuscript). Save your figures in your `figures` folder
6. Git add, git commit and git push. Open `manuscript.md` on GitHub, and check that you can see your figures
7. Submit the link to your commit in canvas. This commit should have your reproducible script, your manuscript and your figures

**Note:** Do not put your data or your alignments on GitHub.

## Update your manuscript

Write in full sentences, as in a real paper:

- **Methods: Distance and parsimony (1-2 paragraphs).** Describe the two methods you used, with the versions of R and the packages, and cite them. It is not enough to say "default parameters". Answer these questions in your own words:
    - **Distance:** which model did you use to compute the distances, and why?
    - **Distance tree:** how does the algorithm build the tree? Does it assume a molecular clock?
    - **Parsimony tree:** what does it minimize, and how does it search for the best tree?
    - **Errors:** when can these methods give the wrong tree?
- **Results: Distance and parsimony trees (1 paragraph, and 2 figures: one for each tree).** Report the parsimony score, and describe where the two trees agree and disagree. A simple plot of each tree is enough, as in the computer lab

Your manuscript will be reviewed by another student in the next round of peer review!
