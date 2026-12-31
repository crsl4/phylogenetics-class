---
layout: default
nav_exclude: true
---

# Alignment Homework

**Objective:** Align your own data with two methods, and compare the two alignments.

**Instructions:**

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
5. Write in your reproducible script:
    - The commands you used
    - A short description of the two algorithms, their assumptions and limitations (see the [software cheatsheet](https://github.com/crsl4/phylogenetics-class/blob/master/exercises/software-cheatsheet.md))
    - What you found when you compared the two alignments, which one you choose, and why
6. Push the most updated version of your reproducible script to github, and submit the link to your commit in canvas

**Note:** Do not put your data or your alignments on GitHub. You only need the commands you used and your notes.
