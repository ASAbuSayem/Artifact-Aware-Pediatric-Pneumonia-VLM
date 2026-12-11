# Results

Aggregate tables and figures only. No image, mask or per-image prediction is stored here.

## `kermany_and_counterfactual/`

| File | Content |
|---|---|
| `metrics_summary.csv` | AUROC, sensitivity, specificity per model, view and test set (seed ensembles, bootstrap intervals) |
| `artifact_masking_nb3.csv` | Artifact excess by model, view, artifact type, fill method and scale |
| `ai_vs_standard_auroc.csv` | Invariant versus standard training, AUROC change with DeLong test |
| `ai_vs_standard_masking.csv` | Invariant versus standard training, change in artifact excess |
| `geometry_only.csv` | Baseline that uses only the lung box geometry |
| `fig_excess_by_type.png`, `fig_invariant_change_by_type.png` | Figures for the two comparisons above |

## `external/`

| Files | Content |
|---|---|
| `nb4_*` | DenseNet121 on VinDr-PCXR (children), aggregate only |
| `nb4b_*` | BiomedCLIP zero-shot on VinDr-PCXR, aggregate only |
| `nb5_*` | DenseNet121 and BiomedCLIP on RSNA (adults, lung opacity label) |
| `nb7_*` | All NB6 models on RSNA |
| `external_table.csv`, `external_auroc.png` | Combined external-test table and figure |

The VinDr-PCXR sample is enriched for pneumonia, so only AUROC, sensitivity and specificity are reported.
The RSNA label is lung opacity in adults and does not equal a pneumonia diagnosis.

## `vlm_faithfulness/`

| File | Content |
|---|---|
| `vlm_decision_shift.csv` | MedGemma and MedSigLIP, score change after artifact removal against matched control regions |
| `text_faithfulness.csv` | Agreement between the measured score change and the generated description, per artifact type |
| `text_probe_summary.csv` | Rate of artifact mentions and probe answers for original, edited and control images |
| `vlm_excess_by_type.png`, `vlm_text_vs_decision.png` | Figures for the tables above |

Generated descriptions and per-image scores are not stored here. Text counts use a keyword list and are approximate.
