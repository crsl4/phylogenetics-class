---
layout: default
nav_exclude: true
---

# Maximum Likelihood HW

**Objective:** Estimate a maximum likelihood tree with your own data, and add it to your manuscript for _The Fake Journal of Real Trees_.

**Instructions:**

Use the gene you chose for the semester, and your **two alignments** from the Alignment HW.

1. Run IQ-Tree with each alignment. This command chooses the model, estimates the tree and runs the bootstrap. See the [computer lab notes](https://crsl4.github.io/phylogenetics-class/lecture-notes/lecture10-3.html) for more details. Start early! If it takes more than one day, write in Slack
```
iqtree3 -s my-alignment.fasta -B 1000 -T AUTO
```
2. Root your two trees with your outgroup, and plot them with the bootstrap support
3. Compare your two trees. Look for:
    - Did IQ-Tree choose the same model for the two alignments?
    - Which clades are different, and what is their support?
4. Write in your reproducible script (`notebook-log.md`):
    - The commands you used
    - Your notes from the comparison of the two trees
5. Update your manuscript (`manuscript.md`) with the [two parts below](#update-your-manuscript). Save your figures in your `figures` folder
6. Git add, git commit and git push. Open `manuscript.md` on GitHub, and check that you can see your figures
7. Submit the link to your commit in canvas. This commit should have your reproducible script, your manuscript and your figures

**Note:** Do not put your data or your alignments on GitHub.

## Update your manuscript

Write in full sentences, as in a real paper:

- **Methods: Maximum likelihood (1-2 paragraphs).** Describe the method you used, with the version of IQ-Tree, the type of bootstrap and number of replicates, and your outgroup. Cite the papers. Answer the four questions we discussed in class:
    - **Starting tree:** how does IQ-Tree choose it?
    - **Model of evolution:** which model did you use, how was it chosen, and what does it assume?
    - **Data quality:** how does IQ-Tree treat the gaps and missing data in your alignment?
    - **Convergence:** how does IQ-Tree decide when to stop the search?
- **Results: Maximum likelihood tree (1-2 paragraphs, and 2 figures: one tree for each alignment).** Describe the tree and its support, compare the trees from the two alignments, and compare them with your distance and parsimony trees

Your manuscript will be reviewed by another student in the next round of peer review!
