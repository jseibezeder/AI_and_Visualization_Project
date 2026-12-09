# What do BloodMNIST classifiers learn?

A project for **UE AI and Visualization**. We compare three blood-cell classifiers, ResNet-18, ResNet-50 and a Vision Transformer (ViT), on BloodMNIST. We investigate where the models make mistakes, how they respond to changes in the input images and what they learn about the different cell types.

## Phase I: Model behavior

### Which classes are difficult to distinguish?

All three classifiers achieve high accuracy on the official test split, but they frequently confuse similar blood-cell types.

The following results come from Group 2's evaluation:

| Model | Test accuracy | High-confidence errors |
| --- | ---: | ---: |
| ResNet-18 | 96.61% | 70 |
| ResNet-50 | 95.73% | 79 |
| ViT | 96.99% | 52 |

We define high-confidence errors as incorrect predictions with a predicted class probability of at least 90%.

Immature granulocytes are involved in 77–87% of these errors, either as the true or predicted class. All three models also predict the same incorrect label with high confidence on 18 test images.

We investigate class similarity using nearest-neighbor comparisons between training images in RGB pixel space. The four class pairs with the highest cross-class nearest-neighbor rates are:

- Immature granulocytes and monocytes: 23.7%
- Basophils and immature granulocytes: 23.4%
- Basophils and monocytes: 19.2%
- Immature granulocytes and neutrophils: 14.0%

Together, these pairs account for 64–73% of the high-confidence errors across the three models. Platelets, in contrast, are comparatively easy to distinguish.

### How sensitive are the models to input transformations?

We evaluate the models under rotation, cropping, translation, brightness changes, blur, noise and individual RGB channel scaling.

- Random resized crops reduce accuracy more than random quarter-turn rotations in all three models.
- ViT is less sensitive to most of the additional transformations than the ResNets.
- At a brightness factor of 0.8, ViT retains 94.4% accuracy, compared with 46.9% for ResNet-18 and 50.1% for ResNet-50.
- Strong blur reduces accuracy to approximately 52–55% for all three models.

One possible explanation for the differences in robustness is the training procedure. The [official MedMNIST ResNet training implementation](https://github.com/MedMNIST/experiments/blob/main/MedMNIST2D/train_and_eval_pytorch.py) trains the models from scratch without random data augmentation. The [ViT checkpoint](https://huggingface.co/KiViDrag/ViT_bloodmnist_std_15) is based on a pretrained Vision Transformer that was fine-tuned on MedMNIST.

The models also use different input resolutions and preprocessing. Our experiments show that resizing alone can substantially change sensitivity to noise. We therefore cannot attribute the observed differences to architecture or pretraining alone.

## Phase II: Model internals

### Which image regions contribute to predictions?

We use saliency maps, LIME, Grad-CAM and SHAP to compare the regions associated with correct predictions and high-confidence errors.

Grad-CAM examples often show ResNet-50 focusing on the cell interior, while ViT highlights more peripheral regions. Similar patterns recur across the inspected examples.

The aggregate saliency analysis supports this difference. The central 25% of the image contains 42.8% of the normalized saliency mass for ResNet-18, 45.7% for ResNet-50 and 35.8% for ViT.

These methods measure different aspects of model behavior. They help identify relevant image regions but do not establish which biological structures cause misclassifications.

### How are the classes represented internally?

We extract the learned representations immediately before the final classification layer and visualize them using PCA and t-SNE.

The t-SNE plots show distinct clusters for most cell types. Immature granulocytes, monocytes and neutrophils remain less clearly separated, which is consistent with the classification errors observed in Phase I.

We also approximate the decision regions in t-SNE space using a k-nearest-neighbor classifier fitted to the original model predictions. The approximation reproduces approximately 98% of the original predictions on held-out embedded samples. These regions are not the exact decision boundaries of the neural networks.

### How do representations evolve across layers?

We use frozen linear probes, Centered Kernel Alignment (CKA) and layer-wise t-SNE to investigate the learned representations at different network depths.

Linear probes achieve a macro recall of 65.6% on raw RGB inputs. At the final measured network stages, recall reaches 94.8% for ResNet-18, 94.9% for ResNet-50 and 97.2% for ViT.

We also evaluate whether class information remains accessible after rotation and cropping. On a balanced subset of 768 test images, cropping reduces final-stage probe recall by 6.6–10.3 percentage points across the models. For ViT, crop recall is slightly higher at block 6 than at the final measured block.

Deeper representations are therefore not always more robust to input transformations. These results concern linear probes rather than the original classification heads. The crop also changes apparent cell size and removes border content.

Further results and visualizations are available in the [supplementary findings](suppl.md).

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

AI was useful for implementing experiments, explaining unfamiliar methods and refining visualizations. It also suggested redundant experiments and interpretations that were not always supported by the results. The groups selected the research questions, evaluated the visualizations and decided which conclusions the evidence supported.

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
