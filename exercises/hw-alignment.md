---
layout: default
nav_exclude: true
---

# Alignment Homework

**Objective:** Align your own data with two methods, compare the two alignments, and start writing your manuscript for _The Fake Journal of Real Trees_.

**Instructions:**

Work only with the gene that you chose for the analyses throughout the semester. You will use your other genes at the end, for the coalescent methods.

1. Align your data with ClustalW (everyone). See the [ClustalW class notes](https://crsl4.github.io/phylogenetics-class/lecture-notes/lecture5-3.html) for the commands
2. Choose a second method, and read its paper and its documentation:
    - MUSCLE: [paper](https://academic.oup.com/nar/article/32/5/1792/2380623) and [documentation](https://www.drive5.com/muscle5/manual/)
    - MAFFT: [paper](https://academic.oup.com/nar/article/30/14/3059/2904316) and [documentation](https://mafft.cbrc.jp/alignment/software/manual/manual.html)
    - Or another method from the [Alignathon](https://genome.cshlp.org/content/24/12/2077) paper, which has more information on how to select a MSA method
3. Align your data with your second method. You can install MUSCLE and MAFFT with [BioConda](https://bioconda.github.io/):
```
conda install -c bioconda muscle
conda install -c bioconda mafft
```
4. Open your two alignments in [AlignmentViewer](https://alignmentviewer.org/) and compare them. Look for:
    - One region where the two alignments agree
    - One region where they disagree
    - One region you would be uncomfortable using for phylogenetic inference
    - Which method tends to introduce: More gaps? Longer indels? Better conservation?
5. Write in your reproducible script (`notebook-log.md`):
    - The commands you used
    - A short description of the two algorithms, their assumptions and limitations (see the [software cheatsheet](https://github.com/crsl4/phylogenetics-class/blob/master/exercises/software-cheatsheet.md))
    - Your notes from the comparison of the two alignments
6. Start your manuscript in a Google Doc. You will use this same document for the whole semester:
    - Write the [three paragraphs below](#start-your-manuscript)
    - Share it as "Anyone with the link can view", so that your reviewers can read it
    - Add the link to the `README.md` file of your repo
7. Git add, git commit and git push
8. Submit the link to your commit in canvas

**Note:** Do not put your data or your alignments on GitHub. GitHub is for your reproducible script, and the Google Doc is for your manuscript (with its figure or table).

## Start your manuscript

_The Fake Journal of Real Trees_ requires every manuscript to report the quality of its alignment. Write in full sentences, as in a real paper:

- **Methods: Data (1 paragraph).** Describe your dataset and where it comes from. You already have this information in your notebook
- **Methods: Alignment (1 paragraph).** Describe the two methods you used, with their versions, parameters and assumptions, and cite their papers. It is not enough to say "default parameters"
- **Results: Alignment quality (1 paragraph, and 1 figure or table).** Compare your two alignments: their length, their gaps, and the regions where they disagree. Then say which alignment you will use for the rest of your project, and justify why

The figure can be a screenshot of a region where the two alignments disagree. The table can be like this one:

| | ClustalW | Your second method |
| :---: | :---: | :---: |
| Number of sequences | | |
| Alignment length | | |
| Percentage of gaps | | |

Your manuscript will be reviewed by another student in the next round of peer review!
