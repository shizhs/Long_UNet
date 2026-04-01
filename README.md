# Long-UNet for Automated Segmentation of Enlarged Perivascular Spaces (PVS)
### Code and Data-Sharing Information for Peer Review

This repository accompanies the manuscript:

**“Longitudinal deep-learning segmentation of enlarged perivascular spaces in multi-cohort MRI – Elevated blood pressure is associated with greater PVS progression”**  
*Hayashi et al., preparing review for Medical Image Analysis, 2026*

This pre-acceptance repository provides:
- A description of the model architecture  
- Data preparation instructions  
- Example input/output files  
- Code availability statement (full code released after acceptance)

---

## 1. Project Overview

Long-UNet is a deep convolutional neural network designed for accurate segmentation of MRI-visible perivascular spaces (PVS) in:

- Basal Ganglia (BG)
- Centrum Semiovale (CSO)

Model features include:
- Long skip connections  
- Feature fusion  
- Noise-robust training  

The approach supports:
- Cross-sectional segmentation  
- Cross-cohort generalisation  
- Longitudinal segmentation stability  

---

## 2. Repository Structure (Pre-Acceptance)

```
LongUNet-PVS/
│
├── data/
│   ├── ukbb/
│   ├── adni/
│   └── mas/
│
└── README.md
```

**Full source code will be released upon acceptance.**

---

## 3. Data Availability

Due to licensing and privacy restrictions, full MRI datasets (UK Biobank, ADNI, MAS) cannot be shared.

Access can be requested from:
- UK Biobank: https://www.ukbiobank.ac.uk  
- ADNI: http://adni.loni.usc.edu  
- MAS: https://www.unsw.edu.au/cheba/research-and-impact/research-projects/sydney-memory-and-ageing-study-mas

This repository includes only **non-identifiable example images**.

---

## 4. Code Availability (Pre-Acceptance)

The implementation of Long-UNet, including training, validation, inference, and preprocessing, will be made publicly available **after manuscript acceptance**.

A DOI-linked repository will be provided at that time.

---

## 5. Contact

**Shizuka Hayashi**  
Centre for Healthy Brain Ageing (CHeBA), UNSW Sydney  
Email: s.hayashi@student.unsw.edu.au

---

End of README (Pre-Acceptance Version)
