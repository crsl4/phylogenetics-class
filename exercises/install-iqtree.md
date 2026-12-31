---
layout: default
nav_exclude: true
---

# Install IQ-Tree

Please install IQ-Tree **version 3** before class.

## Mac or Linux

Install it with [BioConda](https://bioconda.github.io/), as you did for ClustalW:

```
conda install -c conda-forge -c bioconda iqtree
```

## Windows, or if conda does not work

1. Download the zip file for your computer from the [IQ-Tree website](https://iqtree.github.io), and unzip it
2. In the terminal, go to the `bin` folder inside the folder you just unzipped:
```
cd software/iqtree-3.1.4-macOS/bin ## you need to modify to your own path
ls ## check the iqtree3 executable is there
```
3. To call it from any folder, copy the executable into `/usr/local/bin` (Mac or Linux). On Windows, you can use the whole path:
```
cp iqtree3 /usr/local/bin
```

## Check that it works

Open a new terminal and type:

```
iqtree3 --version
```

You should see version 3. If you see an error, bring your computer to office hours, or write in Slack before class.
