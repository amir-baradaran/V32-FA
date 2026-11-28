# V32-FA: Persian Numerical Radio Speech Recognition

**The First Technical ASR Investigation of the V32-FA Dataset**

V32-FA is a research project focused on automatic speech recognition (ASR) for Persian numerical transmissions from the V32 shortwave numbers station. The project investigates the adaptation of multilingual Whisper models to this specialized real-world radio-speech domain, with particular emphasis on parameter-efficient fine-tuning, group-aware evaluation, and reliable numerical transcription.

The dataset was compiled from publicly available V32 recordings and manually prepared to support model training and evaluation. This repository provides the dataset organization, experimental notebooks, training outputs, evaluation results, and documentation to facilitate reproducibility and further research.

## Project Objectives

- Develop a dedicated dataset for Persian numerical speech recognition using real-world V32 radio recordings.
- Adapt pretrained Whisper models to the V32 numerical speech domain.
- Compare LoRA, partial encoder fine-tuning, frozen-encoder training, and full fine-tuning strategies.
- Apply training-only audio augmentation to improve domain adaptation.
- Evaluate model generalization using group-based cross-validation and an independent test group.
- Provide reproducible experimental resources for future research and community-driven development.

## Repository Structure

```text
V32_FA_Project/
│
├── outputs/
│   ├── whisper_medium_groupcv_v3/
│   └── whisper_large_v3_groupcv_v3/
│
├── v32/
│   └── Model-ready V32-FA dataset
│
├── Org_data/
│   └── Original collected source materials
│
├── V32_FA_Whisper_Medium_GroupCV_Augmentation.ipynb
│
├── V32_FA_Whisper_Large_v3_GroupCV.ipynb
│
└── README.md
```

### Directory Description

**`outputs/`**

Contains the experimental outputs generated during model training and evaluation. Separate directories are maintained for Whisper-medium and Whisper-large-v3 experiments. These outputs include experiment configurations, cross-validation summaries, test metrics, model predictions, and available trained-model artifacts.

**`v32/`**

Contains the prepared V32-FA dataset used for model training and evaluation. The dataset includes audio segments and their verified textual transcriptions.

**`Org_data/`**

Contains the originally collected data and source materials obtained from the websites and archives used during dataset construction. These materials are retained separately from the model-ready dataset to preserve source provenance and support future data verification.

**`V32_FA_Whisper_Medium_GroupCV_Augmentation.ipynb`**

Contains the Whisper-medium training and evaluation pipeline, including audio augmentation, group-based cross-validation, adaptation strategies, and independent testing.

**`V32_FA_Whisper_Large_v3_GroupCV.ipynb`**

Contains the Whisper-large-v3 experiments, including domain adaptation, group-based validation, and independent testing.

## Dataset Overview

The model-ready V32-FA dataset contains:

| Property | Description |
|---|---|
| Language | Persian |
| Domain | Shortwave numerical radio transmissions |
| Total audio segments | 315 |
| Original recordings | 10 |
| Independent groups | 7 |
| Development samples | 294 |
| Independent test samples | 21 |
| Test group | March 15, 2026 |

The dataset uses a manually verified transcription field (`transcript`) as the training and evaluation target. The `Reference` field preserves original source annotations when transcription discrepancies were identified and is retained for provenance and auditing rather than model training.

## Experimental Methodology

Two pretrained multilingual ASR models were investigated:

- OpenAI Whisper-medium
- OpenAI Whisper-large-v3

The following domain-adaptation strategies were evaluated:

- Low-Rank Adaptation (LoRA)
- Partial Encoder Fine-Tuning
- Frozen Encoder with Trainable Decoder
- Full Fine-Tuning (Whisper-medium only)

Three-fold group-based cross-validation was performed on the development data. The independent test group was excluded from training and model selection.

Training-only audio augmentation was incorporated to increase acoustic diversity while preserving the separation between training, validation, and test samples.

## Evaluation Metrics

Model performance was evaluated using five metrics:

- Digit Error Rate (DER)
- Aligned Number-Group Accuracy (AGA)
- Exact Numeric Sequence Accuracy (ENSA)
- Character Error Rate (CER)
- Word Error Rate (WER)

DER was used as the primary model-selection criterion, followed by AGA, ENSA, CER, and WER.

## Main Experimental Results

Whisper-medium with LoRA achieved the best cross-validation DER among the completed adaptation configurations.

| Model | Adaptation | Mean DER (%) |
|---|---|---:|
| Whisper-medium | LoRA | 10.03 ± 3.76 |
| Whisper-medium | Full Fine-Tuning | 10.06 ± 3.25 |
| Whisper-medium | Partial Encoder FT | 19.84 ± 12.79 |
| Whisper-medium | Frozen Encoder | 25.66 ± 14.27 |
| Whisper-large-v3 | LoRA | 10.70 ± 3.71 |
| Whisper-large-v3 | Partial Encoder FT | 19.15 ± 9.97 |
| Whisper-large-v3 | Frozen Encoder | 71.58 ± 50.52 |

On the independent test set, Whisper-medium with LoRA achieved:

| Metric | Pretrained Whisper-medium | Whisper-medium + LoRA |
|---|---:|---:|
| DER (%) | 92.06 | 6.01 |
| AGA (%) | 0.00 | 70.21 |
| ENSA (%) | 0.00 | 14.29 |
| CER (%) | 431.59 | 7.04 |
| WER (%) | 631.96 | 28.87 |

The results demonstrate the substantial improvement obtained through task-specific domain adaptation. The selected Whisper-medium LoRA configuration updated approximately 0.61% of the model parameters.

## Reproducibility

The Jupyter notebooks provide the main experimental workflows. Researchers can inspect the preprocessing, training, augmentation, validation, and evaluation procedures and use the available configurations and outputs to reproduce or extend the experiments.

The original Whisper model checkpoints are not duplicated in this repository unless explicitly provided as project artifacts. Researchers should obtain the corresponding pretrained models from their official distribution sources.

## Data Sources and Attribution

The original V32 recordings and associated materials were collected from publicly accessible sources, including:

- [Priyom – V32](https://priyom.org/number-stations/other/v32)
- [The Shortwave Radio Audio Archive](https://shortwavearchive.com/)
- [Wikimedia Commons](https://commons.wikimedia.org/)
- [Crypto Museum](https://www.cryptomuseum.com/)

Third-party audio and textual materials remain subject to their respective source licenses and terms of use. Files are redistributed only where permitted; otherwise, users should obtain them directly from the original sources.

## Future Development

Future work may include:

- Expanding the dataset with additional V32 transmissions.
- Improving robustness to radio-channel noise and reception variations.
- Investigating digit-aware decoding and sequence-level optimization.
- Evaluating additional multilingual and specialized ASR architectures.
- Improving automated transcription and error-review workflows.

## Contributing

Researchers and developers are welcome to examine the notebooks, reproduce the experiments, identify limitations, and contribute improvements through GitHub Issues and Pull Requests.

The objective is to establish an open and reproducible research foundation that can be extended by the wider research community.

## Citation

Citation information will be added following publication of the associated research paper.

---

**Project:** V32-FA  
**Research Area:** Automatic Speech Recognition, Persian Numerical Speech, Domain Adaptation, Whisper, LoRA
