AI-aided pair: Viktor Szolga (K12219271) and Tobias Halmdienst (k12215223).

# Refining plots and questioning the reliability of PCA decision regions

Source: Pi session `2026-11-08T15-35-04-734Z_01a1bbcc-831d-7606-b8b9-39e0f088b856`.

Selected Phase I user turns and their assistant text replies, in session order. Tool calls, tool-result payloads and private reasoning are not rendered.

User and assistant text is reproduced from the source records. Historical results reflect the stage at which each message was written.

---

## 1. User | 2026-11-09T10:56:31.981Z

Message ID: `fc8bcf76`

continue

---

## 2. Assistant | 2026-11-09T10:57:30.778Z

Message ID: `b4efe80e`

The updated plots now render successfully from the validated full-test predictions. I’m checking reproducibility, stale text, and artifact consistency before pushing `HeuVik2`.

---

## 3. Assistant | 2026-11-09T11:00:00.421Z

Message ID: `fa5c7741`

One consistency issue surfaced: a few saturation controls were correctly classified but below 90% confidence. I’m replacing only those controls with same-class, ≥90%-confident matches and updating the captions from the resulting measurements.

---

## 4. Assistant | 2026-11-09T11:07:23.732Z

Message ID: `b80e9762`

Validation passed: all 46 figures render, probability/logit checks pass, and the expanded deterministic experiments match the earlier subset’s labels. The PCA results remain negative: surrogate agreement is only 57–58%, and the local slices do not consistently put errors nearer a boundary. I’m committing and pushing now.

---

## 5. Assistant | 2026-11-09T11:09:02.754Z

Message ID: `82ffe707`

Pushed to `HeuVik2`: commit `3cfc810`.

- Full-test analyses cover all **3,421 test images**.
- Added PCA views, surrogate regions and local black-box slices.
- Updated English interpretations and matched controls.
- Validated **46 figures**, probability/logit consistency and deterministic equivalence.

Working tree is clean.

---

## 6. User | 2026-11-09T11:34:26.572Z

Message ID: `115c3d95`

Conditional correctness transitions — normalize by the initially correct or initially wrong group; average noise repeats within images what is done in this section

---

## 7. Assistant | 2026-11-09T11:34:41.754Z

Message ID: `3f3ab420`

This section asks: **How do transformations affect images the model originally classified correctly versus incorrectly?**

For each model, it splits the unmodified test predictions into two groups and measures, at each transformation level:

- **Solid line — Correct → wrong:** fraction of initially correct images that become misclassified.
- **Dashed line — Wrong → correct:** fraction of initially wrong images that switch to the true label. Switching from one wrong class to another is **not** counted.

Each fraction uses **its own group size** as the denominator. For example, ResNet18 starts with **3,305 correct and 116 wrong** predictions. Under rotation, averaged across levels, **6.3%** of the correct group become wrong, while **39.1%** of the wrong group become correct. Overall accuracy still decreases because the first group is much larger.

For noise, each image is tested with three realizations. Their outcomes are averaged **within that image first**, so repeated noisy versions are not treated as independent images.

---

## 8. User | 2026-11-09T11:35:40.915Z

Message ID: `ca4152ce`

how should we interpret that wrong things become right under rotation?

---

## 9. Assistant | 2026-11-09T11:35:48.689Z

Message ID: `23509a6c`

It means that **some originally wrong decisions are sensitive to image orientation**: rotating the image changes the model’s class preference enough for the true class to win.

Possible explanations include orientation-dependent feature extraction, but rotation also changes pixel values through interpolation and introduces border pixels. This experiment alone cannot distinguish those causes.

Two important qualifications:
- **39.1% is averaged across rotation angles**—not the percentage of errors permanently corrected, nor the percentage corrected by at least one angle.
- Rotation also makes initially correct predictions wrong. We cannot select a helpful angle without knowing the true label.

So the finding is **orientation-dependent decision instability**, not evidence that rotation is a reliable correction strategy. It also shows that some confidently wrong predictions are not stable across equivalent-looking views.

---

## 10. User | 2026-11-09T11:42:43.602Z

Message ID: `df11c703`

yes the analysis should mention that we observe confidence instability across transformations, or is this mentioned in the confidence analysis notebook already, is the stability analysis even necessarey(except for the forward pass it includes)?

---

## 11. Assistant | 2026-11-09T11:43:08.121Z

Message ID: `1abde22d`

**Yes—the confidence notebook already discusses this**, particularly under rotation and translation. It notes that support for the original class can fall substantially while maximum confidence barely changes: the model switches classes but remains confident.

That distinction matters: **wrong → correct demonstrates decision instability, not necessarily confidence-score instability.** A prediction can change from confidently wrong to confidently right without becoming uncertain.

The notebooks currently answer different questions:

| Confidence analysis | Stability analysis |
|---|---|
| Does confidence reflect errors under transformations? | Do decisions remain consistent under transformations? |
| Maximum confidence, entropy, confident-error frequency | Original-class support, label flips, accuracy, conditional transitions |
| Targeted error/control comparisons | Class-specific sensitivity and individual transformation sequences |

**My recommendation:** retain the stability analysis, but shorten its overlapping interpretation. Its strongest distinct contributions are the conditional transitions, class-specific responses and image sequences—not simply having the forward passes. Both notebooks already reuse the same predictions, so this distinction requires no additional inference.

The transition caption should explicitly say:

> Some originally wrong predictions become correct under rotation, showing that these decisions depend on the transformed view. This does not necessarily involve reduced confidence: a model may switch between two confident class assignments. Because rotation also introduces errors, the result indicates decision instability rather than a reliable correction mechanism.

---

## 12. User | 2026-11-09T11:47:22.914Z

Message ID: `1453a281`

Class-specific responses: equal weight per level, grouped by true class; stability is not accuracy this is basically a confusion matrix or what exactly is this

---

## 13. Assistant | 2026-11-09T11:47:36.492Z

Message ID: `5df69361`

**No—it is a class-by-transformation sensitivity heatmap, not a confusion matrix.**

- **Rows:** true cell classes.
- **Columns:** transformations, such as rotation, blur or brightness.
- **Each value:** average change in probability assigned to the image’s **originally predicted class**, relative to the unmodified image.

For example, **−0.70 for basophils under rotation** means that, among true basophil images, support for each image’s original prediction drops by an average of 70 percentage points. Images and the ten rotation levels receive equal weight; noise repeats are averaged within images.

Importantly, **the original prediction may already be wrong**. A probability drop therefore does not necessarily mean reduced accuracy—or even a label change.

A confusion matrix instead shows **which classes are predicted instead of which true classes**. This heatmap shows **which cell classes are most sensitive to which transformations**, but not the destination class. The other three panels show differences in this sensitivity between model pairs.

A clearer heading would be: **“Transformation sensitivity by true class — mean change in support for the original prediction.”**

---

## 14. User | 2026-11-09T11:48:36.466Z

Message ID: `2908401b`

what are the model - other model maps then

---

## 15. Assistant | 2026-11-09T11:48:42.581Z

Message ID: `246ae9c4`

Those maps subtract the two models’ sensitivity values **cell by cell**.

For **“ResNet50 minus ResNet18”**, if rotation gives:
- ResNet50: **−0.70**
- ResNet18: **−0.20**

the difference is **−0.50**: ResNet50 loses **50 percentage points more support** for its original prediction.

Thus:
- **Negative:** the first-named model loses more support.
- **Positive:** it retains more support—or increases support more.
- **Near zero:** similar average responses, not necessarily stable predictions.

Each model tracks **its own original predicted class**, which may differ between models. These are therefore comparisons of transformation sensitivity, **not differences in accuracy or class predictions**.

---

## 16. User | 2026-11-09T11:50:35.042Z

Message ID: `c5728b0a`

ok so i read this by saying if it is mainly blue the model is more stable under transformation? if so write that in the interpretation, all the texts should have about 1 sentence of what to look for then 1 sentence about what we see and then 1 sentence interpreting the result

---

## 17. Assistant | 2026-11-09T11:50:47.125Z

Message ID: `9b7b8dd8`

Yes—blue means a more positive change in support for the original prediction; in a difference map, it means the first-named model retains more support than the subtracted model. That is relative stability, not necessarily better accuracy. I’ll make this explicit and rewrite the interpretations as three sentences: what to look for, what we observe, and what it means.

---

## 18. Assistant | 2026-11-09T11:56:45.930Z

Message ID: `b9f5d7c7`

Updated both notebooks and pushed `a2d5073` to `HeuVik2`.

All interpretations now follow:
1. What to look for.
2. What we observe.
3. What it means.

Clarified that blue in difference maps means better **relative retention of original-class support**, not better accuracy. Code and plots are unchanged.

---

## 19. User | 2026-11-09T12:00:09.172Z

Message ID: `9b882ff0`

in Predictive entropy — normalized to [0, 1]; correct/error distributions and empirical error rate by entropy bin, with image counts the correct and incorrect have the same color also i do not understand how to read the right plots of the set

---

## 20. Assistant | 2026-11-09T12:00:45.046Z

Message ID: `5ef6c70f`

The colors do collide: `C3` wraps back to `C0` in the notebook’s three-color palette. I’ll give correct and incorrect predictions distinct fixed colors and make the right panels clearer.

On the right, each bin asks: **among images with this entropy, what percentage were misclassified?** For example, `3/10` means 3 errors among 10 images, giving a 30% error rate—not 30% of all errors.

---

## 21. Assistant | 2026-11-09T12:03:03.566Z

Message ID: `e8b01352`

Fixed and pushed `9f71b1d`:

- **Blue = correct**, **orange = incorrect**.
- Right panels now show percentages, with **errors/total images** above each bar.
- Dashed line = overall test error rate.

For example, ResNet18’s first bar is **54/3,248 = 1.7%**: among images with entropy below 0.1, 1.7% were misclassified. It does **not** mean only 1.7% of all errors have low entropy.

The notebook now explains this distinction.

---

## 22. User | 2026-11-09T12:07:06.580Z

Message ID: `3a9dced2`

can you just for me explain how to read the entropy section i am struggling with that

---

## 23. Assistant | 2026-11-09T12:07:24.116Z

Message ID: `187d2392`

Think of the section as asking **two different questions about the same predictions**.

### First: what does entropy mean?

Entropy describes how the model distributes probability across the eight classes:

- **Near 0:** one class gets almost all the probability—the model strongly favors one answer.
- **Near 1:** probabilities are spread almost equally—the model has no clear favorite.

**Low entropy does not mean the answer is correct.** The model can strongly favor the wrong class.

### Left plots: where do correct and incorrect predictions lie?

- **Blue:** correctly classified images.
- **Orange:** incorrectly classified images.
- Further left means a more concentrated prediction.

Each curve is normalized **separately**, so you compare their shapes—not how many correct versus incorrect images there are.

For ResNet18, about **47% of its errors have entropy below 0.1**. That tells us: *many mistakes happen even when the model strongly favors one answer.*

### Right plots: how risky is a particular entropy range?

Each bar selects **all images in one entropy range**, then asks what fraction were wrong.

For ResNet18:

| Entropy range | Wrong / total images | Error percentage |
|---|---:|---:|
| 0–0.1 | 54 / 3,248 | 1.7% |
| 0.2–0.3 | 14 / 42 | 33.3% |
| 0.5–0.6 | 1 / 1 | 100% |

The last bar is based on **only one image**, so it is weak evidence—not proof that this entropy range always means failure.

The dashed line shows the model’s overall error percentage. Bars above it indicate a higher observed error rate than usual.

### Why “47%” and “1.7%” are both correct

They describe the **same 54 images**, but divide by different groups:

- **54 out of 116 errors:** 47% of errors have low entropy.
- **54 out of 3,248 low-entropy images:** only 1.7% of low-entropy predictions are wrong.

**The takeaway:** low entropy usually accompanies correct predictions, but it cannot guarantee correctness; higher entropy often signals greater error risk, although the high-entropy bins contain relatively few images.

---

## 24. User | 2026-11-09T12:12:16.289Z

Message ID: `e46e1557`

Compare the small changes in maximum confidence with the fraction of confidently wrong predictions under rotation. ResNet50 loses only 0.9 percentage points of maximum confidence, while its original-class support falls by 12.8 points in the stability analysis and its high-confidence-error fraction averages 11.1%. Rotation can therefore replace one concentrated class assignment with another rather than making the model visibly uncertain, and the error fraction includes pre-existing errors. i don't really understand what this is trying to tell me

---

## 25. Assistant | 2026-11-09T12:12:26.205Z

Message ID: `cc729803`

The main point is: **rotation can change the model’s answer without making it less confident.**

Imagine an illustrative prediction:

| | Before rotation | After rotation |
|---|---:|---:|
| Probability of class A | **99%** | 2% |
| Probability of class B | 1% | **98%** |

- **Maximum confidence** barely changes: 99% → 98%.
- **Support for the original class A** collapses: 99% → 2%.
- The answer changes from A to B, but the model remains very confident.

That is what the ResNet50 averages suggest: **confidence looks fairly stable, even though class assignments are less stable.**

The **11.1%** is a separate correctness measurement: averaged across the tested rotation angles, 11.1% of predictions are **wrong with at least 90% confidence**. Some were already wrong before rotation, so rotation did not necessarily cause all those errors.

In simpler wording:

> Look at whether rotation changes the model’s confidence or mainly changes its answer. ResNet50 often remains highly confident even when support shifts away from its original prediction. Therefore, nearly unchanged confidence does not mean that the model gives consistent—or correct—answers across rotated views.

---

## 26. User | 2026-11-09T12:17:24.897Z

Message ID: `52649b62`

oh so der plot lebt davon dass die scaling achsen ganz anders sind

---

## 27. Assistant | 2026-11-09T12:17:33.966Z

Message ID: `f3deafc3`

Ja, **die unterschiedlichen y-Achsen können den visuellen Eindruck stark beeinflussen**: Eine kleine Änderung wirkt bei engem Achsenbereich schnell groß.

Die Aussage beruht aber vor allem auf **zwei verschiedenen Messgrößen**:
- **Maximale Konfidenz:** Wie sicher ist das Modell bei seiner *jeweiligen* Antwort?
- **Wahrscheinlichkeit der ursprünglichen Klasse:** Wie viel Unterstützung behält die Antwort *vor* der Rotation?

Für ResNet50 sinken diese im Mittel um **0,9 bzw. 12,8 Prozentpunkte**. Das ist ein tatsächlicher Unterschied, nicht nur ein Skalierungseffekt.

**Die Darstellung ist trotzdem unnötig schwer vergleichbar**, weil die Werte sogar aus verschiedenen Notebook-Abschnitten stammen. Beide Größen nebeneinander mit derselben y-Skalierung würden die Aussage wesentlich verständlicher zeigen.

---

## 28. User | 2026-11-09T12:17:46.169Z

Message ID: `30b4fc4c`

ja update all diese plots

---

## 29. Assistant | 2026-11-09T12:17:54.008Z

Message ID: `53b21ee3`

Ich passe die Transformationsplots so an, dass die Änderung der maximalen Konfidenz und die Unterstützung der ursprünglichen Klasse direkt nebeneinander mit identischer y-Skalierung stehen. Außerdem vereinheitliche ich die Skalen über alle Transformationen, damit ihre Effekte visuell vergleichbar sind.

---

## 30. Assistant | 2026-11-09T12:25:24.210Z

Message ID: `93e9d4dc`

Die aktualisierten Plots sind gerendert und geprüft: Beide Wahrscheinlichkeitsänderungen stehen jetzt auf derselben Skala in Prozentpunkten; Fehlerraten und Entropie haben ebenfalls feste Skalen über alle Transformationen. Auch die entsprechenden Stabilitäts- und Fehler/Kontroll-Vergleiche sind angepasst. Die Vorhersagedaten bleiben unverändert.

---

## 31. Assistant | 2026-11-09T12:25:43.455Z

Message ID: `786df173`

Erledigt und auf `HeuVik2` gepusht (`06a61ac`).

- Maximale Konfidenz und Unterstützung der ursprünglichen Klasse jetzt direkt nebeneinander mit **identischer Skalierung**.
- Feste Achsen über alle Transformationen, auch im Stabilitätsnotebook.
- Interpretationen angepasst; Vorhersagedaten unverändert.

---

## 32. User | 2026-11-09T12:31:01.419Z

Message ID: `8a561ff0`

idk if all 4 plots for each experiment are important there because this whole experiment is just soo much information, is there some way to aggregate this, leave al the plots above and maybe we add some information aggregation plot/visualization at the bottom

---

## 33. Assistant | 2026-11-09T12:31:56.959Z

Message ID: `5e1b3b85`

Yes. I’ll keep the detailed plots and add a compact summary at the bottom of `confidence_analysis.ipynb`, combining the two main questions:

- **How often does the answer change?**
- **How often is the prediction confidently wrong?**

Two heatmaps will show all models and transformations at once. They’ll average over the tested levels, so they’re an overview—not a replacement for the severity curves above.

---

## 34. Assistant | 2026-11-09T12:36:48.282Z

Message ID: `21aa4105`

Added a compact summary at the bottom of `confidence_analysis.ipynb`:

- **Left heatmap:** how often the answer changes.
- **Right heatmap:** how often the answer is confidently wrong.
- All models and transformations, with one shared color scale and percentages in each cell.

All detailed plots remain unchanged. Pushed to `HeuVik2` as `09d56b9`.

---

## 35. User | 2026-11-09T12:38:50.228Z

Message ID: `e89f976a`

where are the heatmaps completely at the bottom? because those make no sense to be there and really tell us nothing at all

---

## 36. Assistant | 2026-11-09T12:38:56.619Z

Message ID: `b114ffc8`

Yes—they’re at the very bottom, after Findings. That placement was poor: a transformation summary belongs directly after the transformation plots.

You’re also right about their value. Averaging over severity hides **when failures start**, combines different behaviors, and mostly repeats the curves without explaining them. The heatmaps compress the numbers, but don’t add much insight.

A more useful summary would show **how label changes and confident errors develop from mild to strong transformations**, keeping the severity information. The current heatmaps should be removed rather than presented as an additional finding.

---

## 37. User | 2026-11-09T12:39:40.107Z

Message ID: `f759251b`

yes remove them find something better thing about it and search online about visualization techniques, you may also create some interactive visualization below the static plots

---

## 38. Assistant | 2026-11-09T12:41:01.771Z

Message ID: `f43bda9c`

I’ll remove the heatmaps and look for a view that preserves every transformation level. A promising alternative is to separate **new errors from recovered errors**, showing which new errors remain highly confident—so the visualization explains what drives the accuracy change rather than averaging it away.

---

## 39. Assistant | 2026-11-09T12:45:19.002Z

Message ID: `b1b17bbe`

The visualization guidance points toward small multiples with shared scales, plus filtering and details on demand. I’ll use that approach rather than a dense trajectory plot.

The replacement will let you select a transformation while retaining **all ten levels**. It will show recovered errors above zero, new errors below zero, highlight confidently wrong new errors, and trace the resulting accuracy change. Clicking a level will reveal counts for all three models. I’ll place it directly below the static transformation plots, with a static preview for GitHub.

Sources: [effective visualization principles](https://pmc.ncbi.nlm.nih.gov/articles/PMC7733875/) and [overview, filter, details on demand](https://data.europa.eu/apps/data-visualisation-guide/the-information-seeking-mantra).

---

## 40. Assistant | 2026-11-09T12:54:11.056Z

Message ID: `9f4c19dd`

The replacement is built and tested across all 80 transformation/level combinations. It now explains a concrete result: at +20° rotation, ResNet50 recovers 60 errors but introduces 668 new errors, including 547 highly confident ones—hence the net accuracy loss.

The controls, bar-click selection, and noise-repeat handling work. The standalone explorer runs offline without a widget backend or external JavaScript libraries.

---

## 41. Assistant | 2026-11-09T12:56:15.684Z

Message ID: `566cab33`

Removed the heatmaps. The replacement sits **directly below the static transformation plots** and preserves all ten levels.

It separates **new errors, recovered errors, and confidently wrong new errors**, with a line showing their net accuracy impact. Dropdown, slider and clickable bars provide details for all three models.

[Download the offline interactive explorer](C:/Users/Viktor/projects/AI_and_Visualization_Project/visualizations/transformation_explorer.html)

Tested all 80 settings; pushed to `HeuVik2` as `de2633e`.

---

## 42. User | 2026-11-09T13:00:23.610Z

Message ID: `ddb92a8b`

make the plots zoomable and make the explorer cleaner there is so much text and noise

---

## 43. Assistant | 2026-11-09T13:00:56.674Z

Message ID: `4f0753d0`

I’ll simplify the explorer’s layout and move definitions into a collapsed help section. I’ll also add zoom and reset controls, keeping the three model plots synchronized so their scales remain comparable.

---

## 44. Assistant | 2026-11-09T13:13:56.088Z

Message ID: `297ddd0e`

The explorer is now more compact, with explanations collapsed and counts condensed into one row per model. Wheel zoom, rectangle zoom, Fit, and Reset are working; zoom stays linked across all three plots. I also retested level selection and all 80 transformation/level combinations.

---

## 45. User | 2026-11-09T13:14:06.524Z

Message ID: `ee209212`

hurry up

---

## 46. Assistant | 2026-11-09T13:14:18.969Z

Message ID: `b68c5e56`

Done and pushed (`774f68f`).

Cleaner layout, collapsed explanations, and linked **wheel/drag zoom**, **Fit**, and **Reset**.

[Updated explorer](C:/Users/Viktor/projects/AI_and_Visualization_Project/visualizations/transformation_explorer.html)

---

## 47. User | 2026-11-09T13:16:11.049Z

Message ID: `0e45f41f`

explain how you did the decision boundary stuff

---

## 48. Assistant | 2026-11-09T13:16:36.854Z

Message ID: `e28791e0`

There are **two different kinds of “decision-region” plots** in the notebook. Only the second directly queries the neural models on modified images.

## 1. Global PCA map: an approximation

Each original image has **28 × 28 × 3 = 2,352 pixel values**. I used PCA to place all 3,421 test images on a shared 2D map; its two axes retain **35.6% of pixel variance**.

To color the background:
1. Take each real image’s position and the class predicted by a neural model.
2. Fit a **distance-weighted 25-nearest-neighbor classifier** to those positions and predictions.
3. Let that simple classifier assign colors across a grid, hiding areas far from real images.

**These are the surrogate’s regions, not the neural network’s actual boundaries.** On held-out test images, the surrogate reproduced only **57–58%** of the neural models’ predictions, so the approximation is weak.

## 2. Local slices: actual model predictions

Here I selected **two confidently wrong images and two same-class correct controls**.

Around each image, I generated a **41 × 41 grid of modified images**. Moving horizontally changes the image along PC1; moving vertically changes it along PC2:

\[
\text{modified image}=\text{original image}+a\,PC1+b\,PC2
\]

Crucially, I **kept all the original image information outside those two directions**—I did not reconstruct the image using only two PCs.

Each generated image then went through the **actual neural model**:

- **Color:** its predicted class.
- **Center ×:** the unchanged original image.
- **Black contour:** where the original predicted class stops winning.
- **Gray:** excluded because more than 5% of RGB channel values needed clipping into the valid range.

The center was checked to reproduce the original image and prediction.

## What this tells us

The local maps show **sampled boundaries along two chosen directions**, not the complete boundary in 2,352-dimensional image space. “No switch” means only that we did not observe a class change within the admitted grid.

For example, error **#340 never switched**, while its correct control **#2098 switched for both CNNs**. These examples therefore **do not support the idea that confidently wrong images must be nearer a boundary**—at least along these two PCA directions.

---

## 49. User | 2026-11-09T13:18:13.433Z

Message ID: `8cc6bac9`

hm sad i really like the pca plot with the decision boundaries but it seems to be very unreliable...

---

## 50. Assistant | 2026-11-09T13:18:21.757Z

Message ID: `6d0183fc`

Yes—the colored regions look convincing, but **57–58% agreement is too low to treat them as the models’ boundaries**.

The PCA plot itself is still useful; the weak part is the background approximation. Two images can sit close together in PCA while differing in information discarded by the projection—and the models may rely on that information.

**A better compromise would be:**
- Keep the PCA scatter and highlighted errors.
- Show background colors only where **held-out checks demonstrate reliable local agreement**; leave unreliable areas blank.
- Keep actual black-box slices as separate, explicitly local views.

That would preserve some of the visual appeal without implying a reliable boundary everywhere. The honest result may still contain large blank areas—we should not tune the visualization just to produce attractive regions.

---

## 51. User | 2026-11-09T13:18:52.601Z

Message ID: `bb7ac301`

yes can you add this version below the current version

---

## 52. Assistant | 2026-11-09T13:22:31.833Z

Message ID: `049c8e1b`

I’ll add it below the current surrogate plot and keep the original unchanged. The new view will leave unreliable regions blank, use held-out checks to decide where to show color, and report how much of the data is covered. It will still be labeled as a surrogate approximation, not a true model boundary.

---

## 53. User | 2026-11-09T13:33:36.673Z

Message ID: `445732b6`

hurry up what is taking so long

---

## 54. Assistant | 2026-11-09T13:34:05.770Z

Message ID: `7cf974c5`

It’s added below the original. I’m finishing the checks and pushing now. The screened regions reach about 99% agreement, but cover only 12–13% of audit images—mostly the platelet region—so the rest stays blank.

---

## 55. Assistant | 2026-11-09T13:34:21.639Z

Message ID: `4ce4f61f`

Done—added directly below the original and pushed as `8ee69ba`.

Retained regions show **~99.1% model agreement**, but cover only **12–13% of audit images**. Only the platelet region qualifies; unreliable areas remain blank.

---

## 56. User | 2026-11-09T13:37:14.513Z

Message ID: `0ff6b80e`

Simple RGB features — boundary gradient energy is only a proxy for edge content, not cell location or segmentation explain this analysis

---

## 57. Assistant | 2026-11-09T13:38:01.829Z

Message ID: `1b7a503e`

This section asks: **Do confidently wrong images have a different overall appearance from correctly classified images?**

It measures seven simple properties of each original image:

| Feature | What it measures |
|---|---|
| Mean brightness | How light or dark the image is |
| Mean saturation | How strong its colors are |
| Mean red, green and blue | Average intensity of each color channel |
| Luminance contrast | How much brightness varies across the image |
| Boundary gradient fraction | How much edge-like variation lies near the **image border** |

### Which images are compared?

For each model:
- **Errors:** its wrong predictions with ≥90% confidence.
- **Controls:** correctly classified images, weighted to have the **same true-class proportions** as the errors.

That weighting matters: otherwise, an apparent brightness difference might simply arise because one group contains more of a naturally brighter cell class.

### How to read the plots

The **seven histograms** compare each feature’s distribution. A shift indicates an appearance difference; substantial overlap means that feature cannot cleanly distinguish errors from correct predictions.

The **eighth panel** summarizes mean differences in **control-group standard deviations**:
- **Positive:** errors have higher feature values.
- **Negative:** errors have lower values.
- **+0.5:** half a standard deviation higher—not 50% higher.

For example, ViT errors are brighter by **0.50 SD** and have a lower boundary gradient fraction by **0.53 SD**.

### What exactly is “boundary gradient fraction”?

Here, “boundary” means the **outer four-pixel strip of the image**, not the outline of the cell.

We measure how strongly brightness changes between nearby pixels, then calculate:

**Gradient strength in the outer strip ÷ gradient strength in the whole image**

A value of **0.3** means 30% of the measured gradient strength lies in that strip. It does **not** mean 30% of the cell lies there.

Lower values suggest that brightness changes are more concentrated toward the interior. But cell structures, staining, background texture and noise can all contribute—we have no segmentation identifying which changes belong to the cell.

**The conclusion:** some errors have associated appearance differences, but these measurements neither establish why the model failed nor reliably detect individual errors.
