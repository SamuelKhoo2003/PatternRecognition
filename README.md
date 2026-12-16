# Pattern Recognition

MATLAB coursework exploring how tactile measurements can distinguish objects by shape and material. The dataset contains force and displacement measurements from a PapillArray sensor interacting with cylindrical, hexagonal, and oblong objects.

## What It Does

1. **Extracts contact features.** Detects force peaks and extracts the corresponding force and displacement measurements.
2. **Visualizes and compares the data.** Uses PCA and t-SNE to explore force measurements, then applies linear discriminant analysis to separate selected materials using displacement.
3. **Clusters and classifies samples.** Compares k-means and Gaussian mixture clustering, then evaluates a bagged decision-tree classifier on held-out samples.

## Run Locally

Open the repository folder in MATLAB with the Statistics and Machine Learning Toolbox installed, then run [`main.m`](main.m). From a terminal at the repository root:

```bash
matlab -batch "run('main.m')"
```

The script runs Parts A through G using the data in [`PR_CW_mat`](PR_CW_mat) and regenerates `extractedData.mat`.

## Report and Credits

See the [coursework report](CVPR.pdf), co-authored by Anson Chin and Samuel Khoo, for the analysis and results. This personal copy preserves the commit history of the [original coursework repository](https://github.com/chinjyanson/PatternRecognition).
