---
layout: default
nav_exclude: true
---

# Coalescent HW

**Objective:** Estimate a species tree from many gene trees. Note that coalescent models are not part of your project as your project involves just one gene.

**Data:** Use these two files in the `test_data` folder that you downloaded with ASTRAL. They have 424 gene trees of 103 plants and algae:

- `1KP-genetrees.tre`: the original gene trees
- `1KP-genetrees-BS10.tre`: the same gene trees, without the branches with very low support (10% or less)

**Instructions:**

1. Run ASTRAL with each file, and save the species trees and the logs. See the [computer lab notes](https://crsl4.github.io/phylogenetics-class/lecture-notes/lecture14-2.html) and the [ASTRAL documentation](https://github.com/smirarab/ASTRAL/blob/master/astral-tutorial.md)
2. Root the two species trees, and plot them with the support values. The outgroup is a group of four green algae: `Monomastix_opisthostigma`, `Pyramimonas_parkeae`, `Nephroselmis_pyriformis` and `Uronema_sp`
3. Write in your reproducible script (`notebook-log.md`) the commands you used
4. Create a new file `coalescent.md` in your repository, next to your `manuscript.md`, with:
    - One figure of a species tree, saved in your `figures` folder
    - The answers to the [questions below](#questions)
5. Git add, git commit and git push. Open `coalescent.md` on GitHub, and check that you can see your figure
6. Submit the link to your commit in canvas

## Questions

- **Gene trees:** what is the normalized quartet score with each file? Why does it change?
- **Species tree:** did the species tree change? And the support?
- **Discordance:** choose one short branch with low support. Which species are around it? What does it tell you about the history of these plants?
- **Assumptions:** what does ASTRAL assume is the reason for the differences between gene trees? Name another reason that it does not consider
