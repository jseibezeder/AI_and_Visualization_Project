# BloodMNIST project — Chat prompts

Remaining user prompts in chronological order, renumbered 1–7. Original wording, spelling and Markdown are preserved. Image attachments are indicated by descriptions; the image files and assistant responses are not included.

## Prompt 1

explain these and how they work/show: | Panel | What it shows |
|---|---|
| Saliency | Maximum absolute input gradient across channels: local sensitivity, not direction. |
| Grad-CAM / attention | CNN: signed, contrastive Grad-CAM at the last convolutional stage. ViT: genuine CLS-to-patch attention rollout across all blocks, with residual connections. Attention is class-agnostic and is not equivalent to Grad-CAM. |
| Integrated Gradients | Signed attribution relative to a flat per-image mean RGB baseline, on a 7×7 grid. |
| LIME | Locally weighted ridge surrogate on binary masks of a 4×4 grid. The held-out local R² can be negative; low R² means the map poorly approximates these edited inputs. |
| KernelSHAP | Approximate Shapley values from a stratified sample of those block coalitions with the SHAP kernel and efficiency constraint. The sum constraint is built in, not a fidelity test. |
| kNN | Three closest validation images in the final representation; the rival fraction uses the closest 15. Similarity is not itself a pixel attribution. |

## Prompt 2

### Selected text:

#### Selection 1
3. ViT Attention Rollout — How is information aggregated across patches?

### My request:
is this some sort of salience map for transformers?

## Prompt 3

explain what this plots show: ## Representation diagnostics

To rerun this section by itself, run the setup, `load_model`, and representation collection code cells above, then the cells below. The saved figures can be inspected without running earlier analyses.

- **Linear probing:** freeze the networks; fit the same ridge linear classifier at every stage using a balanced subsample of the official train split, and score on the entire test split. Include raw RGB as a baseline. Linear decodability does not imply the original classifier uses that information.
- **Centered Kernel Alignment (CKA):** compare centered linear Gram matrices using identical, class-balanced held-out examples across every layer pair. The same sample includes all eight classes. CKA compares geometry without requiring the same feature dimensions; high CKA does not imply identical decisions.

## Prompt 4

what does this mean I changed the t-SNE layouts themselves, not just the animation speed. Each animated layer now starts from the previous
 layer’s layout before fitting its own features. No class labels are used to position the points.

 Across the three models, this reduced the average movement of class centers between layers by 75–80%. The trade-off is
 that each animated layout depends on the previous one, so the static plots remain independently fitted for comparison.

## Prompt 5

what do these plots say: ### Signed deletion and insertion curves

**Read solid purple versus dashed gray.** If the purple curve is higher, changing the LIME-ranked blocks changes the model’s score margin more in the expected direction than changing random blocks. The dashed vertical guide marks 25% of the blocks; the Δ label gives the LIME-minus-random difference there, in logit points. A negative Δ means random did better at that point.

- **Deletion:** start with the original image and replace blocks. A higher value means the chosen side’s score margin fell more.
- **Insertion:** start with a masked image and restore blocks. A higher value means the chosen side’s score margin rose more.

There is one figure for rival-favoring blocks and one for true-class-favoring blocks. The two rankings must meet at 100%, when the final image is identical. The plots use a mean-RGB replacement; the table below checks whether the 25% result changes with Gaussian blur. Both baselines use the same rankings and five seeded random orders per image.

Run the **Method comparison gallery** first. This check uses its IG, monocyte and neutrophil examples, including errors and correct predictions. The x-axis counts blocks, not pixels; block sizes vary slightly on the 28×28 images. Results are descriptive for these examples and synthetic masks, not a population-wide ranking.

## Prompt 6

*[Image attachment: `output(3).jpeg` — signed deletion and insertion curves for true-class-favoring blocks, mean-RGB masking, seven images per model.]*

what does this say?

## Prompt 7

give me a md file of all prompts from this chat
