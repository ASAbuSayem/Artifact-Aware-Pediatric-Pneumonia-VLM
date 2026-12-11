# Artifact-Aware and Faithful Pneumonia Detection in Pediatric Chest Radiographs Using Vision-Language Models

<p align="center"><img src="assets/pipeline.svg" alt="Pipeline overview" width="100%"></p>

Pediatric chest radiographs often carry side markers, text, wires and devices. This project annotates those artifacts in the Kermany pediatric
dataset, builds a counterfactual benchmark that edits them out, and compares how a CNN, a Transformer and a vision-language model react,
with the lung view and artifact-invariant training as the two interventions.

## Folders

| Folder | Content |
|---|---|
| [`notebooks/`](notebooks) | Nine notebooks in run order (Kaggle for most, two run locally because of a data-use agreement) |
| [`results/`](results) | Aggregate tables and figures from every notebook |
| [`docs/`](docs) | Data protection notes, scope and limitations |
| [`assets/`](assets) | Figures used by this page |

## Data

The notebooks read public or credentialed datasets from their original sources and do not redistribute any image. Details are in [`docs/data_protection.md`](docs/data_protection.md).

The artifact annotations (boxes, image flags, lung masks and the annotation guideline) for 200 Kermany images are on Zenodo: [10.5281/zenodo.25101499](https://doi.org/10.5281/zenodo.25101499).

## License

Code is released under the MIT license (see `LICENSE`).
