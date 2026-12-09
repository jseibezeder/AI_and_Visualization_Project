# What do BloodMNIST classifiers learn?

A project for **UE AI and Visualization**. We use visualization to compare three pretrained blood-cell classifiers—**ResNet-18, ResNet-50, and a Vision Transformer (ViT)**—and ask where they make mistakes, how their image representations evolve, and how sensitive they are to rotation and cropping.

## Research questions and findings

- **Phase I — Which errors recur, and how do augmentations affect predictions?** We compare predictions on the official test split for clean images, random quarter-turn rotations, and random resized crops. A recurring confusion involves **immature granulocytes, monocytes, and neutrophils**, and random crops reduce accuracy more than rotations for all three models in the saved Phase I results.
- **Phase II — What changes inside the models?** We use saliency and LIME to examine individual predictions, and frozen linear probes, CKA, and layer-wise t-SNE to compare hidden representations. On clean test images, linear probes recover class labels much better from learned features than from raw RGB. In the controlled augmentation comparison, where the probes are trained on clean features, cropping reduced final-stage macro recall by **6.6–10.3 percentage points** across the models on a class-balanced test subset. ViT's crop recall was slightly higher at block 6 than at its final measured block, so deeper features were not always more robust to this crop. These probes are not the original classifiers, and the crop changes both apparent scale and visible border content.

## Repository guide: code by phase and pair

The pairs switched roles between phases. Both analyzed model behavior in Phase I and investigated what the models learned in Phase II.

| Phase | Pair and workflow | Analysis code |
| --- | --- | --- |
| **I · Model behavior** | **AI-aided:** Viktor Szolga (K12219271) and Tobias Halmdienst (K12215223) | On `HeuVik2`: [baseline](https://github.com/jseibezeder/AI_and_Visualization_Project/blob/HeuVik2/01_baseline.ipynb), [model behavior](https://github.com/jseibezeder/AI_and_Visualization_Project/blob/HeuVik2/02_model_behavior.ipynb), and [robustness](https://github.com/jseibezeder/AI_and_Visualization_Project/blob/HeuVik2/03_robustness.ipynb) notebooks. |
| **I · Model behavior** | **Human-only:** Theresa König (K12105472) and Jakob Seibezeder (K12208532) | [`visualization/phase1_visuals.ipynb`](visualization/phase1_visuals.ipynb): clean and augmented predictions, class-level errors, and labeled test examples. |
| **II · Model internals** | **Human-only:** Viktor Szolga and Tobias Halmdienst | On `HeuVikPhase2`: [exploratory analysis notebook](https://github.com/jseibezeder/AI_and_Visualization_Project/blob/HeuVikPhase2/exloratory_analysis.ipynb), including attribution and decision boundaries. |
| **II · Model internals** | **AI-aided:** Theresa König and Jakob Seibezeder | [`visualization/phase2_visuals.ipynb`](visualization/phase2_visuals.ipynb): attribution under augmentation, linear probes, CKA, and layer-wise t-SNE. See also the [supplementary findings](suppl.md). |

Relevant results from both pairs will be consolidated on **`main`**. The branch links identify where those notebooks live before consolidation.

## GenAI documentation

- **Phase I:** [Midpoint reflection](ai_reflection_midpoint.md) and [Phase I records](ai-interactions/phase-1/), covering experiment design, confidence analysis, and decisions to exclude unreliable or redundant plots.
- **Phase II:** [Final reflection](ai_reflection_final.md) and [Phase II records](ai-interactions/phase-2/), covering attribution, hidden representations, and the strengths and limits of AI-assisted exploration.

The [`ai-interactions/` index](ai-interactions/README.md) links to the records by phase and tool. Each reflection names the AI-aided pair and their student IDs at the top. AI helped generate and refine experiments; the team decided which plots contributed evidence and which interpretations the results supported.

## Data, models, and running the notebooks

- [BloodMNIST](data/README.md) contains **17,092** RGB images at **28×28** pixels, across eight classes. We use the official train/validation/test splits (11,959 / 1,712 / 3,421 images).
- The notebooks under `visualization/` use the [ResNet architecture](models/resnets/models.py) with [local 28×28 checkpoints](weights_bloodmnist/) and the [ViT processor](models/vit/) with 224×224 inputs. All three models use the same label order. See the other pair's linked notebooks for their checkpoint and preprocessing settings.
- The [prediction CSVs](predictions/) contain saved test predictions for clean, rotated, and cropped images. [The inference notebook](visualization/preds.ipynb) shows how the augmentation predictions were generated.

To rerun the analysis, install the dependencies and start Jupyter from `visualization/`:

```sh
python -m pip install -r requirements.txt
python -m pip install jupyter pandas scikit-learn lime
cd visualization
jupyter notebook
```

Saved figures can be inspected without recomputing them. Interactive t-SNE needs a Plotly-capable viewer. Some aggregate LIME figures are saved as explicitly labeled previews; running LIME on the full test set is substantially slower.

## Sources and licenses

- [MedMNIST dataset](https://zenodo.org/records/10519652) and [project](https://github.com/MedMNIST/MedMNIST): BloodMNIST, CC BY 4.0.
- [Official experiment code](https://github.com/MedMNIST/experiments): Apache-2.0; [pretrained weights](https://zenodo.org/records/7782114): CC BY 4.0.
- [KiViDrag/ViT_bloodmnist_std_15](https://huggingface.co/KiViDrag/ViT_bloodmnist_std_15): Apache-2.0 as declared by its publisher.

Upstream assets retain their respective attribution and license notices.
