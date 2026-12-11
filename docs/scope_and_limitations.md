# Scope and limitations

- The claims cover consistency and faithfulness of model behavior under artifact edits. They do not cover medical correctness, and no radiologist took part.
- The artifact annotation set has 200 images annotated by non-clinical annotators.
- Lung masks come from a model trained on adult radiographs and were checked on pediatric images by visual inspection only.
- Fixed decision thresholds chosen on Kermany validation data do not transfer to the external sets, so external results are reported as AUROC.
- The artifact-invariant training used one untuned setting and its training was unstable in several seeds.
- Synthetic artifacts covered markers, text, wires and devices. External objects were not modeled.
- VinDr-PCXR results exist for DenseNet121 and BiomedCLIP only. The NB6 models were tested on RSNA only.
