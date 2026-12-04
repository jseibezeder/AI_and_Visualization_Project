AI-aided pair: Viktor Szolga (K12219271) and Tobias Halmdienst (k12215223).

# Early exploration: color, counterfactuals, dimensionality reduction and error images

Source: Pi session `2026-11-07T09-31-52-266Z_01a1b559-a04a-701b-96f1-d6883f81d6cf`.

Selected Phase I user turns and their assistant text replies, in session order. Tool calls, tool-result payloads and private reasoning are not rendered.

User and assistant text is reproduced from the source records. Historical results reflect the stage at which each message was written.

---

## 1. User | 2026-11-07T10:42:41.226Z

Message ID: `b702abe1`

can you go to my visualization project for university and pull the latest version of the HeuVik branch

---

## 2. Assistant | 2026-11-07T10:44:23.288Z

Message ID: `e5ee1e29`

Found it at `E:\Semester_9\vis`. The working tree is clean and currently on `main`. I’ll switch to `HeuVik` and update it using a fast-forward-only pull.

---

## 3. Assistant | 2026-11-07T10:46:03.089Z

Message ID: `fdfef59a`

The pull downloaded large Git LFS assets but timed out during checkout. I’m checking the interrupted state and will finish the update; the repository was clean before the pull.

---

## 4. Assistant | 2026-11-07T10:46:31.029Z

Message ID: `370177a0`

Updated `E:\Semester_9\vis` to the latest **HeuVik** branch.

- Commit: `f07eae3`
- Working tree clean
- Fully synchronized with `origin/HeuVik`

---

## 5. User | 2026-11-07T10:47:10.809Z

Message ID: `816b3544`

ok what experiments and visualization were already run

---

## 6. Assistant | 2026-11-07T10:48:00.119Z

Message ID: `3e9aa881`

The pulled **HeuVik** branch contains **three completed experiments**, plus an exploratory visualization notebook. These are existing saved results—I haven’t rerun them.

### 1. ResNet vs ViT prediction comparison
**Location:** `results/analysis/`

Both models evaluated on all train, validation, and test images.

Saved visualizations:
- Prediction disagreement matrices.
- Counts and image galleries for: both correct, only ResNet correct, only ViT correct, both wrong.
- Examples where models predict the same class but substantially different probabilities.

**Test accuracy:** ResNet **95.79%**, ViT **96.99%**; predictions disagree on **157 / 3,421** images.

### 2. Prediction stability under transformations
**Location:** `results/stability/`

Completed on **320 test images**, balanced across classes, with **38 transformed conditions per model**:
- Rotation and horizontal translation.
- Brightness, blur, and Gaussian noise.
- Individual red, green, and blue channel scaling.

Saved visualizations:
- **8 curve figures:** confidence retention, prediction flips, correct-label retention.
- **1 behavioral-fingerprint heatmap:** class-specific responses and model differences.
- **16 transition grids:** image transformations alongside changing predictions.
- Pilot examples.

### 3. Spatial sensitivity through patch occlusion
**Location:** `results/occlusion/`

Completed on **48 test images**, including **16 model-disagreement cases**:
- Blur a **4×4 patch** at **169 positions** per image.
- **16,224 intervention evaluations** across both models.

Saved visualizations:
- **48 side-by-side sensitivity-map figures**, comparing the same target class across models.
- Occlusion pilot examples.

These show sensitivity to artificial patch changes—not proof that a model recognizes particular biological structures.

### Additional exploratory plots
**Notebook:** `visualization/predictions.ipynb`

Saved outputs include:
- Example images, class means and variances.
- Class-frequency bars.
- PCA and truncated-SVD projections.
- A ResNet-50 prediction histogram and confusion matrix.

**t-SNE is commented out; RISE is explicitly not implemented.**

---

## 7. User | 2026-11-07T10:49:30.321Z

Message ID: `f66e6215`

ok stay with the structure of the branch and explore:
Experiment 4 — Color and background dependence

Objective: Test whether ResNet and ViT react differently to changes in color information or surrounding image regions.



This experiment should use the same 48-image explanation set.



I would separate it into two parts.

4A. Color dependence

Compare the original image against:

\- Grayscale conversion.

\- Reduced saturation.

\- Increased saturation.

\- Small red/blue channel changes.

\- Controlled brightness changes.

Create a matrix in which each row is an image and each column is a transformation. Display the change in predicted class or probability for each model.



A particularly useful outcome would be to find images where one model changes class after a mild stain-color modification, while the other does not.



However, grayscale conversion and strong saturation changes may remove diagnostically relevant information. They should be interpreted as feature-ablation tests, not necessarily realistic alternative microscope images.

4B. Cell versus background

For a manually checked subset, create approximate masks separating the central cell from the surrounding region.



Compare the models on the original image, an image with its background modified, and an image with the cell region modified.



The interpretation must account for the area and intensity of the change. Modifying a small background area and replacing an entire cell are not comparable interventions.



To reduce this issue, use matched modifications where possible and include controls with similar altered pixel areas.



This allows you to investigate whether the models are more responsive to cell-centered content or peripheral/background information.

---

## 8. Assistant | 2026-11-07T10:49:39.854Z

Message ID: `eec9e7d3`

I’ll add Experiment 4 using the branch’s existing protocol, caching, and reporting structure, and reuse the exact 48-image set from Experiment 3.

For 4B, I’ll keep approximate central-region masks distinct from verified cell masks and include area/intensity-matched controls so the comparisons aren’t misleading.

---

## 9. Assistant | 2026-11-07T10:54:50.517Z

Message ID: `877d71f1`

The exact 48-image set is available. For 4B, I’ll use 16 images—two per class—with individually checked approximate masks. Some images have cropped or off-center cells, so I’ll exclude those from the region subset and record why.

I’ll compare whole-region blur/desaturation and, separately, equal-pixel-area, equal-intensity changes inside versus outside each mask. The masks will be labeled as assistant-reviewed approximations, not expert biological segmentations.

---

## 10. Assistant | 2026-11-07T10:58:15.926Z

Message ID: `b2c508f2`

The implementation passes five focused tests, including byte-for-byte equivalence with the existing color/brightness transforms and exact area/intensity matching for the region controls.

I’ve inspected the color previews and all 16 mask overlays. I’ll now run both models on the GPU, first checking that their predictions on the 48 originals agree with the saved baseline exports.

---

## 11. Assistant | 2026-11-07T11:01:23.333Z

Message ID: `23a19066`

Experiment 4 completed, and both models passed the baseline-equivalence checks. The resume check also validated all caches without rerunning inference.

On this selected set, a 5% red-channel reduction changed ResNet’s label on **8/48 images**, versus **2/48 for ViT**. For image **#194**, both were initially correct; ResNet changed from neutrophil to monocyte while ViT stayed correct.

The matched regional controls showed larger average central-region responses for both models. I’m documenting that as sensitivity of these approximate regions—not proof of biological feature use or model superiority.

---

## 12. Assistant | 2026-11-07T11:03:03.253Z

Message ID: `da66918b`

Implemented and ran **Experiment 4** on `HeuVik`, preserving previous experiments.

- **4A:** Exact same 48 images; grayscale, saturation, red/blue-channel and brightness changes.
- **4B:** 16-image subset with approximate masks, whole-region ablations, and controls matching **64 changed pixels and identical intensity changes**.

**Findings**
- Red channel −5% changed ResNet’s prediction on **8/48 images**, versus **2/48 for ViT**.
- Found **106 mild one-model-only flip cases** across 31 images.
- Both models showed larger average central-region responses under matched controls.

**Caveats:** Masks are assistant-reviewed—not human/expert segmentations. Color sensitivity does not establish realistic stain robustness or model superiority.

Five tests passed; baseline equivalence and cache-resume checks passed. **No commit or push.**

[Detailed findings](E:/Semester_9/vis/results/color_background/FINDINGS.md) · [Complete results, figures and code — 3.1 MB](E:/Semester_9/vis/results/color_background/experiment4_results.zip)

E:\Semester_9\vis\results\color_background\figures\color_probability_matrix.png

E:\Semester_9\vis\results\color_background\figures\matched_region_comparison.png

---

## 13. User | 2026-11-07T11:03:21.625Z

Message ID: `79951381`

ok perfect then the final experiment for now:
Experiment 5 — Counterfactual decision boundaries

This is the optional experiment I would add if you have time.



Choose images that show particularly interesting behavior in Experiments 1–4.



For each image, search for the smallest change along a specified transformation axis that causes a class switch.



For example:

\- What is the smallest translation causing ResNet's prediction to change?

\- Does the ViT require a smaller or larger translation?

\- At what rotation does the predicted class switch?

\- Does the prediction switch back after further rotation?

Use a coarse-to-fine grid search, rather than assuming a single monotonic decision boundary.



A useful visualization consists of the original image, the minimally changed image causing a switch, and the two models' prediction probabilities.



This is a powerful qualitative result because it shows exactly how a model's behavior changes under a controlled intervention.



The counterfactual remains specific to the transformation family used. The smallest rotation causing a switch is not necessarily the smallest possible perturbation in any mathematical sense.

---

## 14. Assistant | 2026-11-07T11:03:31.190Z

Message ID: `17e43860`

I’ll add Experiment 5 in the same structure, selecting a small set of interesting images from the existing results. I’ll search rotation and translation in both directions, refine every detected class transition, and check for switches back—not assume one monotonic boundary.

I’ll report the smallest **tested** changes at the chosen resolution, not claim globally minimal perturbations.

---

## 15. Assistant | 2026-11-07T11:14:23.284Z

Message ID: `c814738a`

The eight images are now fixed using documented criteria from Experiments 1–4, before any new predictions.

The search will cover:
- **Rotation:** ±30°, scanning every 0.25° and refining detected transitions to 0.025°.
- **Horizontal translation:** ±3 pixels, scanning every 0.125 pixels and refining to 0.0125 pixels.

Six tests pass, including a non-monotonic case that switches and then switches back between coarse-grid endpoints. I’ll now run the searches and compare overlapping geometry results with Experiment 2’s saved outputs.

---

## 16. Assistant | 2026-11-07T11:18:32.557Z

Message ID: `942a98b2`

The search completed: **137 observed class transitions**, including **57 returns to the original class**. All **72 checks** against Experiment 2’s saved geometry results passed.

One useful example is image **#2878**: ResNet switches at **+5.025°**, returns at **+5.05°**, then switches again at **+5.075°**. I’ll check repeatability at the transition endpoints before presenting those fine-scale switches.

---

## 17. Assistant | 2026-11-07T11:22:14.333Z

Message ID: `95bcb4a1`

Completed **Experiment 5** with eight images selected from Experiments 1–4.

- Searched rotation and horizontal translation in both directions using coarse-to-fine grids.
- Recorded **137 class transitions**, including **57 returns to the original prediction**.
- Six tests, 72 comparisons with Experiment 2, and repeated checks of all transition endpoints passed.

**Highlight:** On image **#2878**, ResNet switches at **+5.025°**, switches back at **+5.05°**, then switches again at **+5.075°**. ViT remains unchanged there.

These are **nearest observed switches on finite grids**, not globally minimal perturbations.

[Detailed findings](E:/Semester_9/vis/results/counterfactual/FINDINGS.md) · [Results, figures and code — 5.8 MB](E:/Semester_9/vis/results/counterfactual/experiment5_results.zip)

Previous experiments preserved. No commit or push.

E:\Semester_9\vis\results\counterfactual\figures\boundary_zoom_sample_02878.png

E:\Semester_9\vis\results\counterfactual\figures\nearest_switch_comparison.png

---

## 18. User | 2026-11-07T11:27:24.553Z

Message ID: `f7352afa`

ok now let's analyze the data, do not write report files you may write a notebook exploring all the visualization we did and the data we collected do not push anything for this request

---

## 19. Assistant | 2026-11-07T11:27:53.083Z

Message ID: `b52bfc06`

I’ll build an exploratory notebook covering Experiments 1–5, using the saved data and figures without rerunning inference or modifying results. I’ll examine accuracy versus stability, model disagreements, color and regional sensitivity, and the non-monotonic decision paths. Nothing will be pushed.

---

## 20. Assistant | 2026-11-07T11:37:22.487Z

Message ID: `7e4adfd0`

The exploration already shows an important control: among the **30 explanation images both models initially classify correctly**, ResNet flips in **35 of 300 mild-color image/condition pairs**, while ViT flips in **none**. That makes this sensitivity difference harder to attribute solely to ResNet’s higher baseline error rate.

I’m also separating genuinely changed evidence from visualization artifacts: unequal region budgets, low target probabilities, and the adaptive sampling density around decision boundaries.

---

## 21. Assistant | 2026-11-07T11:43:26.441Z

Message ID: `0a0921a9`

Another useful distinction: the regional averages are driven by a few images. For ViT’s stronger matched central-region changes, **three of the 16 images contribute about 78% of the total absolute probability response**. I’m adding per-image and median views so the average isn’t mistaken for typical behavior.

---

## 22. Assistant | 2026-11-07T11:44:32.129Z

Message ID: `623c6d3c`

Created and executed the [exploration notebook](E:/Semester_9/vis/visualization/experiments_1_to_5_exploration.ipynb): **25 embedded figures**, data checks, and links to all **148 saved visualizations**.

Key findings:
- On 30 images both models initially classify correctly, mild color changes cause **35/300 ResNet flips versus 0/300 ViT flips**.
- Regional averages hide concentrated vulnerabilities: three images contribute **78% of ViT’s stronger central-region response**.
- Selection matters: disagreement is **33.3% in the explanation set versus 4.6% on the full test set**.

All 24 code cells execute successfully. Only the notebook was created—**no report files, inference, commits, or pushes**.

---

## 23. User | 2026-11-07T11:46:21.858Z

Message ID: `6d866e02`

can you also write a general interpretatino of the findings in the bottom if it doesn't exist yet. talking about how each of the 2 models behave and what we found out

---

## 24. Assistant | 2026-11-07T11:47:32.730Z

Message ID: `f848dbbb`

There’s a brief methodological summary, but no model-by-model interpretation yet. I’ll add one at the bottom covering their behavior, the main findings, and the limits of those conclusions. Nothing will be pushed.

---

## 25. Assistant | 2026-11-07T11:48:14.708Z

Message ID: `f3979725`

Added **“General interpretation: how the two models behave”** at the bottom of the [notebook](E:/Semester_9/vis/visualization/experiments_1_to_5_exploration.ipynb).

It covers each model’s strengths and weaknesses, color/spatial dependence, non-monotonic boundaries, confidence, and what we can—and cannot—conclude.

Existing outputs preserved. Nothing committed or pushed.

---

## 26. User | 2026-11-07T11:49:11.056Z

Message ID: `a154e596`

ok push the notebook

---

## 27. Assistant | 2026-11-07T11:49:36.264Z

Message ID: `cd6f8269`

Pushed the notebook, including the final interpretation, to `HeuVik`.

Commit: `a17aff7` — plain subject, no gitmoji or model suffix. Working tree clean.

---

## 28. User | 2026-11-08T15:09:02.270Z

Message ID: `c339af81`

hey can you also run an experiment using dimensionality reduction to illustrate the model behavior without looking at the model treat it as a black box

---

## 29. Assistant | 2026-11-08T15:11:00.133Z

Message ID: `aeee48ba`

I’ll use only the saved outputs—no weights, activations, attention, gradients, or model code.

I’ll create two shared maps: one of the prediction probability vectors, and another of how each model responds to controlled image changes. The second should reveal more than simply grouping predictions by class. I’ll keep the exploration in a local notebook and won’t push anything.

---

## 30. User | 2026-11-08T15:18:44.666Z

Message ID: `ffd919a7`

update the experiments 1 to 5 notebook to include the new experiment and write simple explanations of what each plot shows and how it should be interpreted first update the notebook then continue with the experiment then add the last to the notebook once finished

---

## 31. Assistant | 2026-11-08T15:19:46.352Z

Message ID: `0a276c06`

I’ll first update the existing notebook with plain-language explanations of its plots and a placeholder for Experiment 6. Then I’ll finish the dimensionality-reduction analysis and add its executed plots and interpretation to that same notebook. Nothing will be pushed.

---

## 32. User | 2026-11-08T15:30:21.826Z

Message ID: `e532f5a6`

we also have the variance and mean of the data i want the exact same plot but only with all missclassified examples for each of the 2 models

---

## 33. Assistant | 2026-11-08T15:31:54.398Z

Message ID: `0d49d5ae`

I’ll repeat the same per-class example/mean/variance layout separately for ResNet and ViT, using **all misclassified test images**, grouped by their true class. I’ll show the counts and mark empty groups so small or missing subsets aren’t misleading.

---

## 34. Assistant | 2026-11-08T15:34:54.034Z

Message ID: `4dbd1423`

The two error-only plots are now executed in the main notebook: **144 ResNet errors** and **103 ViT errors**. Neither model misclassified any platelets in this test set, so those columns are marked “No errors.”

I’ll now finish Experiment 6 and integrate its plots and explanations into the same notebook.

---

## 35. Assistant | 2026-11-08T15:42:54.091Z

Message ID: `f8187777`

Experiment 6 is finished and integrated. The maps mainly show a sensitivity gradient, not hidden model features; the model differences also persist in the original response data and on images both models initially classify correctly.

I’m checking that the complete notebook runs from a fresh kernel, including the two error-only mean/variance plots.

---

## 36. User | 2026-11-08T15:43:54.905Z

Message ID: `16b600da`

for the mistakes mean and variance plots pls also make a variant where the mean image of the class is removed from the wrong ones so we see what the features in the missclassified images were that caused a missclassification

---

## 37. Assistant | 2026-11-08T15:44:42.238Z

Message ID: `ed21ef19`

I’ll add a version subtracting each image’s **true-class training mean**, showing the residual example, mean residual and variance for each model.

This highlights patterns associated with mistakes—not necessarily their cause. Subtracting a fixed mean also leaves variance unchanged, so I’ll make that explicit.

---

## 38. Assistant | 2026-11-08T15:47:21.714Z

Message ID: `1039d7e8`

Added and executed both models’ residual plots, subtracting the true-class training mean from every misclassified image.

These highlight differences associated with errors—not proven causes. Variance remains unchanged, as expected.

[Updated notebook](E:\Semester_9\vis\visualization\experiments_1_to_5_exploration.ipynb)

Nothing pushed.
