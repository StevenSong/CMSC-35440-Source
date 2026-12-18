# CMSC-35440-Source
Homeworks for UChicago CMSC 35440 Machine Learning for Biology and Medicine

Each `hwN/` folder contains the student starter notebook and any code used to build that homework's data.

| Homework | Topic | Data |
|---|---|---|
| [HW1](hw1/) | Embedding research articles with TF-IDF | Articles listed in [`hw1/article-metadata.csv`](hw1/article-metadata.csv). PDFs are not redistributed, see [`hw1/README.md`](hw1/README.md) |
| [HW2](hw2/) | Molecular subtyping of lung cancer from RNA-seq | [`tcga-nsclc-rnaseq-v1`](https://github.com/StevenSong/CMSC-35440-Source/releases/tag/tcga-nsclc-rnaseq-v1) |
| [HW3](hw3/) | Domain adaptation of LLMs for pathology reports | [`tcga-reports-v1`](https://github.com/StevenSong/CMSC-35440-Source/releases/tag/tcga-reports-v1) |

## Versioning
- **Course offerings** are tagged `winter-YYYY` (e.g. [`winter-2025`](https://github.com/StevenSong/CMSC-35440-Source/tree/winter-2025)). Browse a tag to see the homeworks as they were released that quarter. `main` holds the current or upcoming offering.
- **Datasets** are published as GitHub Releases named after the dataset, not the homework (e.g. `tcga-nsclc-rnaseq-v1`), since homework numbers and topics change between offerings. Release assets are never modified after publishing; changed data gets a new version. Each release's notes list the offerings and homeworks that use it. Notebooks download from a specific release and verify its SHA-256 checksum.
