---
layout: default
nav_exclude: true
---

# Submit your final project as a PDF

**Objective:** Save your `manuscript.md` as a PDF called `Lastname-final-project.pdf`, and submit it in canvas.

You will first convert your manuscript to a web page, and then save that web page as a PDF.

**Before you start:**

- Write the link to your GitHub repository under your name in `manuscript.md`, so that we can find your reproducible script:

  ```
  **Reproducible script:** https://github.com/your-username/your-repo
  ```

- Open `manuscript.md` on GitHub, and check that you can see all your figures

**Instructions:**

1. Install [pandoc](https://pandoc.org/installing.html) (only once):

   ```
   conda install -c conda-forge pandoc
   ```

   If conda does not work, download the installer from the [pandoc website](https://pandoc.org/installing.html), and open a new terminal after you install it
2. In the terminal, go to the folder of your repository (the one that has `manuscript.md`)
3. Convert your manuscript to a web page. Write your own last name in the two places:

   ```
   pandoc manuscript.md -f gfm -s --metadata pagetitle="Lastname-final-project" -o Lastname-final-project.html
   ```

4. Find the new file `Lastname-final-project.html` in your folder, and open it with Chrome or Edge. Do not move the file: it needs your `figures` folder to show the figures
5. Print the page (Ctrl+P, or Cmd+P in Mac), and choose:
    - Destination: **Save as PDF**
    - More settings: uncheck **Headers and footers**
6. Save it as `Lastname-final-project.pdf`
7. Open your PDF, and check that:
    - All your figures and tables are there, and none is cut between two pages
    - You can read the names of the species in your trees
    - The link to your repository works
8. Submit the PDF in canvas

## If something looks wrong

After any change in `manuscript.md`, repeat steps 3 to 7.

- **A figure is cut between two pages, or is too big.** Replace its line in `manuscript.md` with this one, and try smaller numbers until it fits:

  ```
  <img src="figures/tree.png" width="350">
  ```

- **A figure is missing.** Check that the name in `manuscript.md` is exactly the same as the name of the file. Your figures need to be images (`.png` or `.jpg`), not PDF files
- **"pandoc: command not found"** (or "not recognized" in Windows). Close the terminal, open a new one, and try again
