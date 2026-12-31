---
layout: default
nav_exclude: true
---

# Choose your data HW

**Objective:** Choose the data that you will use for the rest of the semester, and write the biological question that you want to answer with them. This is the start of your manuscript for _The Fake Journal of Real Trees_!

**What your data need:**

- Nucleotide or amino acid sequences. Morphological characters are not ok for this class
- 10 to 100 taxa (for the sake of computational running time). If you want to use more taxa, please come talk to me first
- More than one locus/gene/marker. You will choose one gene for the analyses throughout the semester, and use all your genes at the end for the coalescent methods
- Genes or loci should be orthologs and single copies
- An outgroup: one or more species that are related to your organisms, but that are outside your group. For example, a seal is an outgroup for the bears. You will need it to root your trees. It must have the same genes as your other species

**Instructions:**

1. Get your data: follow [Option 1](#option-1-you-have-your-own-data) if you have your own data, or [Option 2](#option-2-you-need-public-data) if you need public data
2. Save the data in the `data` folder of your local project folder, and add this folder to your `.gitignore` file. **Do not put data on GitHub!**
3. Add a short description of your dataset to your notebook (`notebook-log.md`). Include:
    - Your organisms, and why you care about them
    - Your biological question
    - Your data: where they came from (link to the paper and to the data), the date you downloaded them, the number of taxa, and the genes
    - The gene you chose for the analyses throughout the semester, and why you chose it
    - Your outgroup, and why you chose it
4. Add one slide describing your dataset to share with the class in the [class google slides](https://docs.google.com/presentation/d/13z6hNqMjarj_jECzLgm6-qLcVpoRuaOAItoFgEopeZs/edit)
5. Git add, git commit and git push
6. Submit the link to your commit in canvas

## Option 1: You have your own data

These can be data from your research or from your lab.

1. Check that your data have everything in the list above. If you have more taxa or genes than you need, you can choose a subset. If you don't have an outgroup, look for the same genes of a related species in GenBank
2. Ask your advisor or lab if you can use the data for this class.

## Option 2: You need public data

1. Choose organisms that you care about: your favorite animal, a plant you like, a virus you have heard of
2. Find a published paper on their evolution. Search for your organisms and the word "phylogeny" in [Google Scholar](https://scholar.google.com/), for example: `bears phylogeny`
3. Find the data in the paper. Look at the "Data availability" section, the supplementary material, or a table with "accession numbers". Check which species the authors used as outgroup, and download it too
4. Download the data. They will usually be in one of these places:
    - **A genetic database (GenBank):** the paper gives a list of accession numbers (codes like `EF196661`). You can use them to download the sequences
    - **A data repository (Dryad, Zenodo or Figshare):** the paper gives a link to the files. You might need a free account to download them
5. Write your question. Read what the authors wanted to know: you can ask the same question, or a new one with the same data

If you use AI to look for papers or data, open every link and check that it is real. AI tools can invent papers and accession numbers.

### Example: the bears

1. The organisms: bears
2. The paper: [Yu et al. (2007)](https://doi.org/10.1186/1471-2148-7-198) studied all eight living species of bears, using their mitochondrial genomes
3. The accession numbers of the eight bears are in Table 1. The paper also uses three outgroups: a walrus, a sea lion and a seal
4. Go to [GenBank](https://www.ncbi.nlm.nih.gov/nuccore/), paste all the accession numbers in the search box, and click "Search":
```
AF303110,AF303111,EF196661,AF303109,EF196664,EF196662,EF196665,EF196663,AJ428576,AJ428578,X63726
```
5. You should see 11 items. Click "Send to", choose "Coding Sequences" and the format "FASTA Nucleotide", and click "Create File"
6. Open the file in your text editor. It has the genes of all the species together, so you still need to make one file per gene
7. The question: _Which species is the closest relative of the polar bear?_

**Be careful:** mitochondrial genes are inherited together, so they behave like a single gene. This is a good example to practice how to download data, but for your project, look for a paper that also has nuclear genes.

## More ideas

See [examples of data from previous years](https://github.com/crsl4/phylogenetics-class/blob/master/exercises/data-examples.md)
