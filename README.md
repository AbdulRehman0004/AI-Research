# AI Research

Code and summaries for my published work in medical image analysis, signal classification and hybrid CNN-transformer design, together with a comparison study of vision transformer architectures.

## Contents

| Work | Venue | What is here |
|---|---|---|
| [ResGLPyramid: early diagnosis of Alzheimer's disease from 18F-FDG PET](Medical%20AI%20Research/ResGLPyramid) | [IEEE Access, 2024](https://doi.org/10.1109/ACCESS.2024.3418508) | Model definition and paper summary |
| [Computer-aided diagnosis of COVID-19 from chest X-ray images](Medical%20AI%20Research/Covid_19%20diagnose) | [Expert Systems, 2022](https://doi.org/10.1111/exsy.12919) | Model, data loading, augmentation, training and test scripts |
| [Vision transformer comparison](Vision%20Transformers) | Study notes | Training script for CIFAR-10 and CIFAR-100, notes on ViT, DeiT, Swin, Twins and CrossViT, accuracy and loss curves |
| [Cucumber leaf disease classification](Machine-Learning/Agricultural) | [ICAI, 2021](https://doi.org/10.1109/ICAI52203.2021.9445237) | Method summary and result figures |
| [Automatic modulation classification under a blind scenario](Machine-Learning/Communication) | [ICAI, 2021](https://doi.org/10.1109/ICAI52203.2021.9445234) | Method summary and result figures |
| [Coronary artery disease classification from ECG signals](Machine-Learning/Healthcare) | [ICETST, 2020](https://doi.org/10.1109/ICETST49965.2020.9080694) | Method summary and result figures |

## ResGLPyramid

A hybrid CNN-transformer network for classifying mild cognitive impairment and Alzheimer's disease from 18F-FDG PET scans. It combines convolutions with MobileViTv3 blocks and a global-local attention module, and is trained with a softened cross-entropy loss. Results are reported in the paper. The data comes from ADNI, which requires an access request, so it is not included here.

![ResGLPyramid model overview](Medical%20AI%20Research/ResGLPyramid/Model%20Overview.png)

## Repository structure

```
Medical AI Research/
├── ResGLPyramid/         model.py and paper summary
└── Covid_19 diagnose/    model, dataloader, augmentation, train.py, test.py
Vision Transformers/      train_test.py, architecture notes, training curves
Machine-Learning/
├── Agricultural/         cucumber leaf disease classification
├── Communication/        modulation classification
└── Healthcare/           coronary artery disease classification from ECG
```

## Citation

If you use this code, please cite the corresponding paper:

```bibtex
@article{aziz2022computer,
  title={Computer-aided diagnosis of COVID-19 disease from chest x-ray images integrating deep feature extraction},
  author={Aziz, Sumair and Khan, Muhammad Umar and Rehman, Abdul and Tariq, Zain and Iqtidar, Khushbakht},
  journal={Expert Systems},
  volume={39},
  number={5},
  pages={e12919},
  year={2022},
  publisher={Wiley Online Library}
}

@ARTICLE{10570178,
  author={Rehman, Abdul and Yi, Myung-Kyu and Majeed, Abdul and Hwang, Seong Oun},
  journal={IEEE Access}, 
  title={Early Diagnosis of Alzheimer’s Disease Using 18F-FDG PET With Soften Latent Representation}, 
  year={2024},
  volume={12},
  number={},
  pages={87923-87933},
  keywords={Feature extraction;Accuracy;Convolutional neural networks;Positron emission tomography;Brain modeling;Transformers;Alzheimer's disease;Deep learning;18F-FDG PET;Alzheimer’s disease;deep learning;global feature representation;local feature representation;MobileViT},
  doi={10.1109/ACCESS.2024.3418508}}

```

Citations for the conference papers are in [Machine-Learning/README.md](Machine-Learning/README.md).

## Contact

[LinkedIn](https://www.linkedin.com/in/abdul-rehman-204ba41ab) · [Google Scholar](https://scholar.google.com/citations?hl=en&user=Ey1L1DAAAAAJ)

## License

The code is released under the [MIT License](LICENSE). Figures and text taken from the papers remain under the terms of their publishers.
