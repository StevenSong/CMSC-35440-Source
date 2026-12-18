# CMSC-35440-Source
Homeworks for UChicago CMSC 35440 Machine Learning for Biology and Medicine

The top-level `hwN/` folders hold the homeworks for the current or upcoming offering. Each contains the student starter notebook and any code used to build that homework's data.

| Homework | Topic | Data |
|---|---|---|
| [HW1](hw1/) | Embedding research articles with TF-IDF | Articles listed in [`hw1/article-metadata.csv`](hw1/article-metadata.csv). PDFs are not redistributed, see [`hw1/README.md`](hw1/README.md) |
| [HW2](hw2/) | Molecular subtyping of lung cancer from RNA-seq | [`tcga-nsclc-rnaseq-v1`](https://github.com/StevenSong/CMSC-35440-Source/releases/tag/tcga-nsclc-rnaseq-v1) |
| [HW3](hw3/) | Domain adaptation of LLMs for pathology reports | [`tcga-reports-v1`](https://github.com/StevenSong/CMSC-35440-Source/releases/tag/tcga-reports-v1) |

## Past offerings
Homeworks from past offerings are in [`archive/`](archive/), one folder per offering.

| Offering | Homeworks | Tag (as released) |
|---|---|---|
| Winter 2025 | [`archive/2025-winter/`](archive/2025-winter/) | [`2025-winter`](https://github.com/StevenSong/CMSC-35440-Source/tree/2025-winter) |

## Versioning
- **Course offerings** are tagged `YYYY-quarter` (e.g. `2025-winter`) at the state students received that quarter. When a new offering starts, the previous offering's homeworks are copied into `archive/YYYY-quarter/` and the top-level folders are updated for the new one. Archived notebooks have their data links kept up to date; the tag preserves the original as released.
- **Datasets** are published as GitHub Releases named after the dataset, not the homework (e.g. `tcga-nsclc-rnaseq-v1`), since homework numbers and topics change between offerings. Release assets are never modified after publishing; changed data gets a new version. Each release's notes list the offerings and homeworks that use it. Notebooks download from a specific release and verify its SHA-256 checksum.
