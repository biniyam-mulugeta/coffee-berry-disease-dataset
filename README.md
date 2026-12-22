# Coffee berry disease image dataset: notebook

This repository holds the Jupyter notebook (CoffeeBerryNet_pipeline.ipynb) that reproduces all results, tables and figures of the paper. The version used for the paper, with all code files, records and trained weights, is the Zenodo code record.

Code record (notebook, code files, weights): https://doi.org/10.5281/zenodo.25442869
Dataset (images, masks, labels, split): https://doi.org/10.5281/zenodo.25285143
Licence: MIT

## How to run
1. Download code.zip and weights.zip from the code record and unzip code.zip: this gives the folder code/. Put weights.zip in code/, next to the notebook (do not unzip it).
2. Download the five dataset files (images.zip, masks.zip, labels.csv, splits.csv, details.csv) from the dataset record into a folder CoffeeBerryNet/ next to code/.
3. Install the packages of requirements.txt, open code/CoffeeBerryNet_pipeline.ipynb in Jupyter and run all cells. LOAD_WEIGHTS = True loads the released weights (about 3 min); False retrains the 15 models (recorded training time 2.24 h on one H200).

The notebook here is the same as the one in code.zip. It needs the other files of code.zip to run.
