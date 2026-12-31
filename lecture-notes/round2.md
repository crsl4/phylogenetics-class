---
layout: default
title: "Peer Review 2: Alignment"
nav_order: 7.5
---

# Peer Review 2: Alignment

Your manuscript for _The Fake Journal of Real Trees_ is back in peer review! In this second round, the reviewers look at your alignment. Our journal requires every manuscript to report the quality of its alignment.

### Learning objectives

At the end of today's session, you
- will be able to review the alignment section of a manuscript, and the script behind it
- will be able to justify your choice of alignment

{: .important-title }
> Pre-class work
>
> None.

# In-class activity: You are the reviewer (alignment)

Total time: 75 minutes

**Instructions:** We will make new pairs in class. You do not need to work with the same person as in Peer Review 1. As before, everyone is first a **reviewer** and then an **author**, and reviewers and authors only communicate in writing. Remember: a good review is specific, constructive and respectful.

1. **Start (5 minutes):** make the pairs, and share the links to your GitHub repos
2. **Read as a reviewer (15 minutes):** open the repo of the author, and read two files:
    - `manuscript.md`: the data, the alignment methods and the alignment quality
    - `notebook-log.md`: the reproducible script with the commands and notes
3. **Write your review (20 minutes):** open an issue in their repo called "Peer Review 2" with:
    - **Summary:** what did the author do, and which alignment did they choose? (2-3 sentences)
    - **Strengths:** one thing that is done well
    - **Reproducibility (script):** could you run the two alignments again with only this script? What is missing?
    - **Methods (manuscript):** did the author answer the four questions of the [Alignment HW](https://github.com/crsl4/phylogenetics-class/blob/master/exercises/hw-alignment.md#start-your-manuscript) for each method? Are the answers correct, and do they match the script?
    - **Results (manuscript):** do the text and the figure or table support the alignment they chose?
    - **Justification:** ask the author to justify one choice, for example the method or a parameter
    - **Suggestion:** one change that would improve the manuscript for publication
4. **Respond as an author (15 minutes):** reply in the issue to every comment. Explain what you will change, or defend your choice. Your response is due at the end of class
5. **Whole group discussion (10 minutes):** which methods did we choose, and why? Which choice was hard to justify?
6. **[Final MSA insights](#final-msa-insights) (10 minutes)**

# Final MSA insights

- No perfect method
- No automatic method
  - All methods require manual work of comparing results from different alignment parameters and from different sofware
- Take notes of the choices you made and keep track of all comparisons to justify final choice
- We probably don't spend as much time as we should on the alignment step of the phylogenomic pipeline
  - We want a blackbox that does not exist yet!

## Other algorithms

### Genetic algorithm
- SAGA uses the WSP objective function but uses genetic algorithms instead of dynamic programming (individual=alignment)
- very accurate
- not scalable

### Hidden markov model
- [UPP](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-015-0688-z)
- [pasta](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4424971/)

### Simultaneous estimation tree/alignment
- [sate](https://phylo.bio.ku.edu/software/sate/sate.html)


## Which program to choose?
- Not a clear answer
- Scalability vs accuracy
- Reading: [Alignathon](https://genome.cshlp.org/content/24/12/2077)
- **Strategy:**
  - Run multiple programs and parameter choices
  - Filtering is more important than the specific program used (more on filtering later)
  - Read program papers and documentation carefully
  - Take good note of choices and keep track of all comparisons to justify final choice

# Homework: Revise your work

1. Make the changes that you promised to the reviewer, in your manuscript and in your script
2. Git add, git commit and git push
3. Submit in canvas:
    - The link to the review you wrote
    - The link to the review you received, with your response
    - The link to the commit with your changes
