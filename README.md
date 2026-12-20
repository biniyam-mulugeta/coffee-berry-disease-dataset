# Coffee berry disease image dataset: code

Code DOI: 10.5281/zenodo.25442869    Licence: MIT
Dataset: https://doi.org/10.5281/zenodo.25285143    Paper: [added at publication]

## How to run
1. Download and unzip code.zip: this gives the folder code/. Put weights.zip in code/, next to the notebook (do not unzip it: the notebook does).
2. Download the five dataset files (images.zip, masks.zip, labels.csv, splits.csv, details.csv) into a folder CoffeeBerryNet/ next to code/; the notebook unzips images.zip and masks.zip there. This is DATA_ROOT = Path("../CoffeeBerryNet") in the first code cell: change it only if the dataset is elsewhere.
3. Install the packages of requirements.txt, open code/CoffeeBerryNet_pipeline.ipynb in Jupyter and run all cells. In the first code cell, LOAD_WEIGHTS = True loads the released weights (about 3 min); False retrains all models (about 4-6 h on one H200).

## Files
CoffeeBerryNet_pipeline.ipynb  the notebook: training or released weights, evaluation, tables, figures, checks
requirements.txt               Python packages and versions
code.zip                       this code: the notebook and all files below except weights.zip, in the folder code/
weights.zip                    trained weights of the 48 models and their training records
plans/                         the frozen analysis plan and its amendment
inputs/                        records the notebook reads that are not part of the dataset
results/                       the reported results the notebook compares with
colour_panels/                 CIELAB and RGB colour panels (PDF, PNG)
name_map.csv                   each image's name in the dataset, during evaluation, and in earlier studies
number_provenance.csv          source of every number in the paper
label_studio_config.xml        Label Studio labelling configuration used for the manual masks
LICENSE                        MIT licence
