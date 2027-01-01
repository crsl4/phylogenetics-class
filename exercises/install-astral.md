---
layout: default
nav_exclude: true
---

# Install ASTRAL

Please do this before class. ASTRAL does not need an installation, but it needs Java.

## Java

Open a terminal and type:

```
java -version
```

If you see a version number, you already have Java. If not, install it with conda:

```
conda install -c conda-forge openjdk
```

or download it from [here](https://adoptium.net/).

## ASTRAL

1. Download the [zip file](https://github.com/smirarab/ASTRAL/raw/master/Astral.5.7.8.zip), and extract it in a folder of your choice
2. **Check that it works:** in the terminal, go to the `Astral` folder that you extracted, and type:

```
java -jar astral.5.7.8.jar -i test_data/song_primates.424.gene.tre
```

You should see "This is ASTRAL version 5.7.8", and a tree at the end.

If you see an error, bring your computer to office hours, or write in Slack before class.
