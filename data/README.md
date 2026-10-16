# Data

This folder holds the dataset, which is not stored in the repo because the file is too large for GitHub.

## How to get it

1. Download the Global Terrorism Database from Kaggle:
   https://www.kaggle.com/datasets/START-UMD/gtd
2. Unzip `archive.zip`.
3. Put `globalterrorismdb_0718dist.csv` in this `data/` folder.

## About the file

- Source: National Consortium for the Study of Terrorism and Responses to Terrorism (START), University of Maryland
- 181,691 rows × 135 columns, covering 1970–2017 (1993 is missing)
- Load it with: `pd.read_csv("data/globalterrorismdb_0718dist.csv", encoding="ISO-8859-1", low_memory=False)`
