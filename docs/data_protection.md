# Data protection

- **Kermany (pediatric, Guangzhou)** and **RSNA** are read from Kaggle. No image is copied into this repository.
- **VinDr-PCXR** is credentialed (PhysioNet data use agreement). Images, masks and per-image scores stay on the local computer that holds the licensed copy.
  Only aggregate tables from the local notebooks are stored here.
- Do not commit the `local_only/` output folder or any file with per-image identifiers from VinDr-PCXR.
- The artifact annotation set and lung masks are planned for release on Zenodo, separate from this repository.
- MedGemma and MedSigLIP need a Hugging Face token. The notebook reads it from a Kaggle secret named `HF_TOKEN`. Never paste a token into a notebook or commit it.
