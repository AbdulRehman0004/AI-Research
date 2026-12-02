# AI-Research

Code and summaries accompanying my peer-reviewed research in medical imaging, signal classification and neural network design.

This repository is a companion to the papers, not a full reproduction package. The table states what each folder contains. Results quoted in the folder READMEs are the results reported in the corresponding paper; the training data, weights and full training pipelines are not included here.

## Contents

| Folder | Paper | What is in the folder |
|---|---|---|
| [`Medical AI Research/ResGLPyramid`](Medical%20AI%20Research/ResGLPyramid) | Early Diagnosis of Alzheimer's Disease Using 18F-FDG PET With Soften Latent Representation, *IEEE Access*, 2024 (first author) | PyTorch model definition of the hybrid CNN-transformer network. The softened cross-entropy loss, preprocessing and training code are not included. |
| [`Medical AI Research/Covid_19 diagnose`](Medical%20AI%20Research/Covid_19%20diagnose) | Computer-aided diagnosis of COVID-19 disease from chest X-ray images integrating deep feature extraction, *Expert Systems*, 2022 | A simplified PyTorch sketch of the deep-feature and feature-selection idea. It is not the pipeline used in the paper and is not currently runnable as committed. |
| [`Machine-Learning/Healthcare`](Machine-Learning/Healthcare) | Classification of Coronary Artery Diseases using Electrocardiogram Signals, *ICETST 2020* | Method summary and figures. No code. |
| [`Machine-Learning/Agricultural`](Machine-Learning/Agricultural) | Cucumber Leaf Disease Classification using Local Tri-directional Patterns and Haralick Features, *ICAI 2021* (first author) | Method summary and figures. No code. |
| [`Machine-Learning/Communication`](Machine-Learning/Communication) | Automatic Classification of Modulation Schemes under Blind Scenario, *ICAI 2021* | Method summary and figures. No code. |
| [`Vision Transformers`](Vision%20Transformers) | none | A `timm` fine-tuning script for CIFAR-10/100 and notes on ViT, DeiT, Swin, Twins and CrossViT. A study exercise, not a benchmark. |

## Publications

- A. Rehman, M.-K. Yi, A. Majeed, S. O. Hwang. "Early Diagnosis of Alzheimer's Disease Using 18F-FDG PET With Soften Latent Representation." *IEEE Access*, vol. 12, pp. 87923-87933, 2024. [doi:10.1109/ACCESS.2024.3418508](https://doi.org/10.1109/ACCESS.2024.3418508)
- S. Aziz, M. U. Khan, A. Rehman, Z. Tariq, K. Iqtidar. "Computer-aided diagnosis of COVID-19 disease from chest X-ray images integrating deep feature extraction." *Expert Systems*, vol. 39, no. 5, e12919, 2022. [doi:10.1111/exsy.12919](https://doi.org/10.1111/exsy.12919)
- A. Rehman, Z. Tariq, S. Memon, A. Zaib, M. U. Khan, S. Aziz. "Cucumber Leaf Disease Classification using Local Tri-directional Patterns and Haralick Features." *ICAI 2021*, pp. 258-263. [doi:10.1109/ICAI52203.2021.9445237](https://doi.org/10.1109/ICAI52203.2021.9445237)
- Z. Tariq, A. Rehman, T. Aslam, M. U. Khan, S. Aziz, S. Z. H. Naqvi. "Automatic Classification of Modulation Schemes under Blind Scenario." *ICAI 2021*, pp. 203-208. [doi:10.1109/ICAI52203.2021.9445234](https://doi.org/10.1109/ICAI52203.2021.9445234)
- M. U. Khan, S. Aziz, S. Z. H. Naqvi, A. Rehman. "Classification of Coronary Artery Diseases using Electrocardiogram Signals." *ICETST 2020*. [doi:10.1109/ICETST49965.2020.9080694](https://doi.org/10.1109/ICETST49965.2020.9080694)

Current citation data: [Google Scholar](https://scholar.google.com/citations?hl=en&user=Ey1L1DAAAAAJ).

## Citation

```bibtex
@article{rehman2024early,
  author  = {Rehman, Abdul and Yi, Myung-Kyu and Majeed, Abdul and Hwang, Seong Oun},
  title   = {Early Diagnosis of Alzheimer's Disease Using 18F-FDG PET With Soften Latent Representation},
  journal = {IEEE Access},
  volume  = {12},
  pages   = {87923--87933},
  year    = {2024},
  doi     = {10.1109/ACCESS.2024.3418508}
}

@article{aziz2022computer,
  author  = {Aziz, Sumair and Khan, Muhammad Umar and Rehman, Abdul and Tariq, Zain and Iqtidar, Khushbakht},
  title   = {Computer-aided diagnosis of COVID-19 disease from chest x-ray images integrating deep feature extraction},
  journal = {Expert Systems},
  volume  = {39},
  number  = {5},
  pages   = {e12919},
  year    = {2022},
  doi     = {10.1111/exsy.12919}
}
```

## Contact

[LinkedIn](https://www.linkedin.com/in/abdul-rehman-204ba41ab)
