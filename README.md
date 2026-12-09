# What do BloodMNIST classifiers learn?

A project for **UE AI and Visualization**. We use visualization to compare three pretrained blood-cell classifiers—**ResNet-18, ResNet-50, and a Vision Transformer (ViT)**—and ask where they make mistakes, how their image representations evolve, and how sensitive they are to rotation and cropping.

## Research questions and findings

- **Phase I — Which errors recur, and how do augmentations affect predictions?** We compare predictions on the official test split for clean images, random quarter-turn rotations, and random resized crops. A recurring confusion involves **immature granulocytes, monocytes, and neutrophils**, and random crops reduce accuracy more than rotations for all three models in the saved Phase I results.
- **Phase II — What changes inside the models?** We use saliency and LIME to examine individual predictions, and frozen linear probes, CKA, and layer-wise t-SNE to compare hidden representations. On clean test images, linear probes recover class labels much better from learned features than from raw RGB. In the controlled augmentation comparison, where the probes are trained on clean features, cropping reduced final-stage macro recall by **6.6–10.3 percentage points** across the models on a class-balanced test subset. ViT's crop recall was slightly higher at block 6 than at its final measured block, so deeper features were not always more robust to this crop. These probes are not the original classifiers, and the crop changes both apparent scale and visible border content.

## Repository guide: code by phase and pair

Both groups analyzed model behavior in Phase I and investigated what the models learned in Phase II. They switched GenAI roles between phases. Their code is organized by group on `main`.

| Group | Phase I · Model behavior | Phase II · Model internals |
| --- | --- | --- |
| **[Group 1](group1/):** Theresa König (K12105472) and Jakob Seibezeder (K12208532) | **Human-only.** [Prediction analysis](group1/phase1_visuals.ipynb): clean and augmented predictions, class-level errors, and labeled examples. | **AI-aided.** [Model analysis](group1/phase2_visuals.ipynb): attribution under augmentation, linear probes, CKA, and layer-wise t-SNE. See the [supplementary findings](suppl.md). |
| **[Group 2](group2/):** Viktor Szolga (K12219271) and Tobias Halmdienst (K12215223) | **AI-aided.** [`group2/Phase1/`](group2/Phase1/): [baseline](group2/Phase1/01_baseline.ipynb), [model behavior](group2/Phase1/02_model_behavior.ipynb), and [robustness](group2/Phase1/03_robustness.ipynb). | **Human-only.** [Exploratory analysis](group2/Phase2/exploratory_analysis.ipynb): attribution, decision boundaries, and representations. |

The dataset, model files, and prediction caches are shared at the repository root.

## GenAI documentation

- **Phase I:** [Midpoint reflection](ai_reflection_midpoint.md) and [Phase I records](ai-interactions/phase-1/), covering experiment design, confidence analysis, and decisions to exclude unreliable or redundant plots.
- **Phase II:** [Final reflection](ai_reflection_final.md) and [Phase II records](ai-interactions/phase-2/), covering attribution, hidden representations, and the strengths and limits of AI-assisted exploration.

The [`ai-interactions/` index](ai-interactions/README.md) links to the records by phase and tool. Each reflection names the AI-aided pair and their student IDs at the top. AI helped generate and refine experiments; the team decided which plots contributed evidence and which interpretations the results supported.

## Data, models, and running the notebooks

- [BloodMNIST](data/README.md) contains **17,092** RGB images at **28×28** pixels, across eight classes. We use the official train/validation/test splits (11,959 / 1,712 / 3,421 images).
- The [local checkpoints](weights_bloodmnist/) include separate 28×28 and 224×224 ResNet-18 models. Group 1 uses the 28×28 ResNets; Group 2 uses 224×224 ResNet-18 and 28×28 ResNet-50. The [local ViT processor](models/vit/) uses 224×224 inputs. All models share the same label order.
- The [prediction directory](predictions/) contains Group 1's CSVs and Group 2's NPZ caches. Group 1's [inference notebook](group1/preds.ipynb) shows how the augmentation predictions were generated.

Install the dependencies and start JupyterLab from the repository root, then open a notebook from the group folders above:

```sh
python -m pip install -r requirements.txt
jupyter lab
```

Saved figures can be inspected without recomputing them. Interactive t-SNE needs a Plotly-capable viewer. Some aggregate LIME figures are saved as explicitly labeled previews; running LIME on the full test set is substantially slower.

## Sources and licenses

- [MedMNIST dataset](https://zenodo.org/records/10519652) and [project](https://github.com/MedMNIST/MedMNIST): BloodMNIST, CC BY 4.0.
- [Official experiment code](https://github.com/MedMNIST/experiments): Apache-2.0; [pretrained weights](https://zenodo.org/records/7782114): CC BY 4.0.
- [KiViDrag/ViT_bloodmnist_std_15](https://huggingface.co/KiViDrag/ViT_bloodmnist_std_15): Apache-2.0 as declared by its publisher.

Upstream assets retain their respective attribution and license notices.
