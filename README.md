# What do BloodMNIST classifiers learn?

A project for **UE AI and Visualization**. We compare three blood-cell classifiers, ResNet-18, ResNet-50 and a Vision Transformer (ViT), on BloodMNIST. We investigate where the models make mistakes, how they respond to changes in the input images and what they learn about the different cell types.

## Repository structure

Both groups investigated model behavior in Phase I and model internals in Phase II. The groups switched their GenAI roles between phases.

| Group | Phase I: Model behavior | Phase II: Model internals |
| --- | --- | --- |
| **Group 1**: Theresa König (K12105472), Jakob Seibezeder (K12208532) | Human-only | AI-aided |
| **Group 2**: Viktor Szolga (K12219271), Tobias Halmdienst (K12215223) | AI-aided | Human-only |

### Group 1

- [Phase I: Prediction analysis](group1/phase1_visuals.ipynb). Classification errors, confidence, rotation, cropping and pixel-space representations.
- [Phase II: Model analysis](group1/phase2_visuals.ipynb). Saliency, LIME, linear probes, CKA, layer-wise t-SNE and representations under augmentation.
- [Prediction generation](group1/preds.ipynb). Inference on original and augmented images.
- [Supplementary findings](suppl.md). Additional results on learned representations and robustness.

### Group 2

- [Phase I: Baseline](group2/Phase1/01_baseline.ipynb). Verification of checkpoints, predictions and test-set consistency.
- [Phase I: Model behavior](group2/Phase1/02_model_behavior.ipynb). High-confidence errors, calibration, class similarity and matched error analysis.
- [Phase I: Robustness](group2/Phase1/03_robustness.ipynb). Classification performance under input transformations.
- [Phase I: Interactive transformation explorer](group2/Phase1/visualizations/transformation_explorer.html). Comparison of prediction changes across models and transformation strengths.
- [Phase I: Results and reading guide](group2/Phase1/RESULTS.md). Detailed findings and methodological limitations.
- [Phase II: Exploratory analysis](group2/Phase2/exploratory_analysis.ipynb). SHAP, Grad-CAM, feature-space PCA and approximate decision regions in t-SNE space.

Both groups share the dataset, model checkpoints and prediction caches at the repository root.

### Presentation

The final presentation can be found in the [presentation pdf](presentation.pdf).

## GenAI documentation

- [Phase I reflection](ai_reflection_midpoint.md)
- [Phase I interaction records](ai-interactions/phase-1/)
- [Phase II reflection](ai_reflection_final.md)
- [Phase II interaction records](ai-interactions/phase-2/)

The [AI interaction index](ai-interactions/README.md) organizes the records by phase and tool.

## Dataset and models

[BloodMNIST](data/README.md) contains 17,092 RGB images of eight blood-cell classes at a resolution of 28 × 28 pixels.

| Split | Images |
| --- | ---: |
| Training | 11,959 |
| Validation | 1,712 |
| Test | 3,421 |

The dataset uses the following class order:

| Label | Class |
| ---: | --- |
| 0 | Basophil |
| 1 | Eosinophil |
| 2 | Erythroblast |
| 3 | Immature granulocytes |
| 4 | Lymphocyte |
| 5 | Monocyte |
| 6 | Neutrophil |
| 7 | Platelet |

The [ResNet checkpoints](weights_bloodmnist/) include separate ResNet-18 models for 28 × 28 and 224 × 224 inputs. Group 1 uses the 28 × 28 ResNets, while Group 2 uses the 224 × 224 ResNet-18 and the 28 × 28 ResNet-50.

Both groups use the same [ViT checkpoint and image processor](models/vit/) with 224 × 224 inputs.

The [prediction directory](predictions/) contains Group 1's CSV files and Group 2's NPZ caches. Differences in checkpoints and preprocessing should be considered when comparing results between groups.

## Running the notebooks

Clone the repository and install the dependencies:

```sh
git clone https://github.com/jseibezeder/AI_and_Visualization_Project.git
cd AI_and_Visualization_Project
git lfs pull
python -m pip install -r requirements.txt
jupyter lab
```

Git LFS is required to retrieve the model checkpoints.

The notebooks contain saved outputs that can be inspected without repeating the experiments. Group 2's Phase I analysis uses cached predictions and does not require GPU inference.

Experiments that extract model representations or compute attribution maps require the model checkpoints. Full-dataset LIME calculations can take considerably longer than the other visualizations. Some saved aggregate LIME figures use smaller, explicitly labeled preview subsets.

Interactive t-SNE figures require a Plotly-capable viewer.

## Sources and licenses

- [MedMNIST v2 paper](https://www.nature.com/articles/s41597-022-01721-8)
- [MedMNIST project](https://github.com/MedMNIST/MedMNIST) and [dataset](https://zenodo.org/records/10519652). BloodMNIST is licensed under CC BY 4.0.
- [Official MedMNIST experiment code](https://github.com/MedMNIST/experiments), Apache-2.0.
- [MedMNIST model weights](https://zenodo.org/records/7782114), CC BY 4.0.
- [KiViDrag/ViT_bloodmnist_std_15](https://huggingface.co/KiViDrag/ViT_bloodmnist_std_15), Apache-2.0 as declared by its publisher.

Upstream datasets, model weights and source code retain their respective licenses and attribution notices.
