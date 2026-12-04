AI-aided pair: Viktor Szolga (K12219271) and Tobias Halmdienst (k12215223).

# Targeted hypotheses, exploratory tools and class-confusion analysis

Source: Pi session `2026-11-08T15-35-04-734Z_01a1bbcc-831d-7606-b8b9-39e0f088b856`.

Selected Phase I user turns and their assistant text replies, in session order. Tool calls, tool-result payloads and private reasoning are not rendered.

User and assistant text is reproduced from the source records. Historical results reflect the stage at which each message was written.

---

## 1. User | 2026-11-09T13:58:42.441Z

Message ID: `2399f789`

I would be quite selective here.
Experiment or visualization    Verdict    Reason
Reliability diagram    Keep    Establishes the overconfidence problem
Shared/exclusive high-confidence error galleries    Keep    Shows actual samples and complementary failures
Per-class error rates and class substitutions    Keep    Identifies which distinctions are problematic
Transformation stability analysis    Keep, simplify    Strong comparative evidence, but four plots per transformation are excessive
Interactive transformation explorer    Keep    Clearly distinguishes recovered errors, new errors and confident new errors
Saturation intervention    Keep    Provides a concrete, testable behavioral hypothesis
Occlusion heatmaps    Simplify    Central-region dependence is unsurprising for centered cell images
RGB feature distributions    Reduce    Useful associations, but considerable overlap and correlated features
Entropy histograms    Optional    Much of the information overlaps with confidence analysis
PCA-based surrogate decision regions    Remove from main results    Only 57–58% agreement with actual model predictions
Local PCA decision slices    Remove from main results    Only 3 of 12 maps contain admitted decision switches everything you (re)move, move into an archive.ipynb

---

## 2. Assistant | 2026-11-09T13:58:52.591Z

Message ID: `c7c08a0b`

I’ll make the main notebooks more selective, keeping the strongest evidence and reducing repeated views. Anything removed or replaced—including plotting code, outputs, and interpretation—will go into `archive.ipynb`.

---

## 3. Assistant | 2026-11-09T14:10:34.702Z

Message ID: `1737d396`

The main notebooks will keep the key galleries, reliability, class errors, saturation, and explorer. I’ll reduce transformation analysis to two comparison grids, RGB features to one compact summary, and occlusion to one population-versus-matched-control figure.

PCA, entropy, and the detailed or superseded views will be in `archive.ipynb`, with their original dependencies and outputs preserved.

---

## 4. User | 2026-11-09T14:12:06.483Z

Message ID: `aad2a5f9`

A. What actually happens to individual predictions?



We have excellent aggregate results but relatively few representative image-level examples. I'd choose cells that flip under small changes, display the originals beside their transformations, and show how the eight class probabilities redistribute.



This would make the findings far easier to understand than more aggregate line graphs.









B. Is the color sensitivity really about cell appearance?



Our brightness, channel scaling and saturation interventions modify the background as well as the cell. We have not separated background information from foreground features.



A useful next experiment would compare approximate foreground-only and background-only changes, with visually checked masks. We should also test whether different resizing/interpolation choices influence the apparent CNN–ViT noise gap.









C. Why are some predictions confidently wrong?



We found associations with brightness, blue intensity, saturation and occlusion sensitivity. But we haven't convincingly established which differences distinguish an error from a correct prediction of the same class at similar confidence.



I'd tighten the matching, add image-level uncertainty intervals, and investigate the immature-granulocyte/neutrophil confusion more directly.

additionally I want an interactive visualization where we can get a randomized test image see the prediction on the 3 models and can e.g. apply some transformation or draw something on top/mask something etc to see how the models react.

Instead of organizing the work by every technique we've tried, I'd tell four connected stories:
Question → evidence → interpretation

1\. Where do the models disagree? Shared errors, class substitutions and image galleries.

2\. Can we trust their confidence? Reliability, confidently wrong examples and disagreement.

3\. Which visual changes destabilize them? Simplified robustness comparisons and the interactive explorer.

4\. What might drive the differences? Saturation attractor, targeted matched controls and a compact occlusion comparison.

---

## 5. Assistant | 2026-11-09T14:12:39.371Z

Message ID: `8ae5b209`

I’ll reorganize the notebooks around those four questions and preserve the previous versions in `archive.ipynb`.

I’ll also add the missing evidence: small-change flip examples with all eight probabilities, tighter same-class/confidence matching with bootstrap intervals, and separate foreground/background and interpolation controls. For the drawing sandbox, I’ll use a local inference app—custom edits must run through the actual models, not cached predictions.

---

## 6. Assistant | 2026-11-09T14:37:19.470Z

Message ID: `525a60ef`

The original notebooks are now preserved in `archive.ipynb`, and the main scaffold is down from 48 figures to 13. I’ve visually reviewed the approximate masks and rejected one obvious spillover; the remaining masks are still ROI proxies, not verified cell segmentation.

Next I’m running the matched-pair and preprocessing controls, then I’ll integrate their results into the four stories and test the live editing app.

---

## 7. Assistant | 2026-11-09T14:38:17.640Z

Message ID: `37880553`

The targeted experiments finished successfully, including the cached-arm equivalence checks. The tighter matching retained 65/70 ResNet18 errors, 78/79 ResNet50 errors, and 49/52 ViT errors, with mean confidence gaps of roughly 0.1 percentage points.

I’ll now inspect the results, add the evidence to the four-story notebook, and test the live sandbox.

---

## 8. User | 2026-11-09T18:11:49.254Z

Message ID: `5266859a`

continue

---

## 9. Assistant | 2026-11-09T18:28:35.507Z

Message ID: `2a6df870`

The four-story notebooks now execute successfully, and the live app is running with actual three-model inference; drawing, masking, restoration and all transformation controls passed browser checks.

One important conclusion changed: tighter confidence matching reduces the earlier ~10-point extra central-occlusion loss to +1.4/−1.2/+3.3 points, with all intervals crossing zero. The notebook now explicitly weakens that earlier claim rather than preserving it as a finding.

---

## 10. Assistant | 2026-11-09T18:35:09.350Z

Message ID: `ece7eb35`

Done and pushed `8893e2e` to `HeuVik2`.

- Four-story analysis completed with the new controls and examples.
- All replaced content preserved in `archive.ipynb`.
- Both main notebooks validated; working tree clean.
- Live three-model sandbox running on this PC: http://127.0.0.1:8765

---

## 11. User | 2026-11-09T19:15:19.101Z

Message ID: `c1088dbf`

wwith right click i want to remove what i have drawn

---

## 12. Assistant | 2026-11-09T19:15:54.923Z

Message ID: `5679e511`

I’ll make right-click/right-drag restore the original pixels without switching tools.

---

## 13. User | 2026-11-09T19:15:55.032Z

Message ID: `b6ec5fef`

i.e. a ereasor

---

## 14. Assistant | 2026-11-09T19:16:37.595Z

Message ID: `76d47d85`

Done—right-click and drag now acts as an eraser, restoring the original image pixels. The brush-size slider controls its size. Refresh the app to use it.

---

## 15. User | 2026-11-09T19:19:44.869Z

Message ID: `38364814`

the main idea of this live thing is to test/investigate all the hypothesis we set up during the exploration so can oyu add support such that all that can be investigated

---

## 16. Assistant | 2026-11-09T19:20:22.212Z

Message ID: `a9116e4d`

Yes—the app should be a hypothesis workbench, not just an image editor. I’ll add guided experiments for saturation/color, foreground versus background, spatial occlusion, small-change flips, noise/resizing, class confusion and confidence/disagreement—with matched controls, severity sweeps and small TEST-cohort comparisons. Results will show what changed and where the evidence is limited.

---

## 17. Assistant | 2026-11-09T19:57:53.454Z

Message ID: `2ecfa9b3`

The workbench now has guided designs for all ten hypothesis families, plus matched-cohort experiments, editable ROI comparisons, interpolation controls and actual-model occlusion/PCA grids. Backend checks pass, including reproducing the existing tiny-flip examples, reviewed ROI interventions and all 49 occlusion queries for a reference image.

I’m checking the browser workflow now. The app also distinguishes single-image probes from cohort evidence and reports uncertainty, intervention dose and key interpretation limits.

---

## 18. Assistant | 2026-11-09T20:02:27.591Z

Message ID: `654f920a`

I found a browser-specific problem during the checks: even a pure-black canvas gains tiny pixel changes when read back. That could contaminate “unedited” controls and small-change experiments.

I’m switching inference and mask editing to exact pixel buffers, so only deliberate edits reach the models.

---

## 19. User | 2026-11-09T23:24:00.460Z

Message ID: `93259845`

what was your task

---

## 20. Assistant | 2026-11-09T23:24:07.118Z

Message ID: `8bbea7c4`

Your task was to turn the live image editor into a **hypothesis-testing workbench** for everything explored in the notebooks—not just a drawing demo.

That includes matched controls, foreground/background edits, saturation and noise/resizing comparisons, occlusion, small-change flips, confidence and class confusion—all using the three actual models.

Those features are implemented. I’m finishing validation and fixing browser-induced pixel noise so unedited controls remain exact.

---

## 21. User | 2026-11-09T23:24:30.862Z

Message ID: `8639a565`

ok for now we do not work at that anymore have you created the storyline for the visualization project

---

## 22. Assistant | 2026-11-09T23:24:45.560Z

Message ID: `320a426e`

Yes—the storyline is implemented and pushed in `confidence_analysis.ipynb`, organized as **question → evidence → interpretation**:

1. **Where do models disagree?** Shared/exclusive errors, galleries and class substitutions.
2. **Can we trust confidence?** Reliability and confidently wrong examples.
3. **Which visual changes destabilize predictions?** Robustness comparisons, small-change flips and preprocessing controls.
4. **What might drive differences?** Saturation, matched controls and spatial/color interventions.

`stability_analysis.ipynb` supports story 3; all replaced analyses remain in `archive.ipynb`.

The newer live-workbench work is now paused, not finalized.

---

## 23. User | 2026-11-10T00:02:09.225Z

Message ID: `68c894fe`

ok add one last investigation to the confidence analysis notebook: : why immature granulocytes and neutrophils are confused.

---

## 24. Assistant | 2026-11-10T00:02:17.604Z

Message ID: `ee05e583`

I’ll add a focused investigation of IG–neutrophil confusion, comparing both error directions with tightly matched correct examples and the existing intervention evidence. I’ll distinguish plausible explanations from what the data can actually establish.

---

## 25. Assistant | 2026-11-10T00:14:50.884Z

Message ID: `4ac80cdb`

Added and pushed `c4b1f10` to `confidence_analysis.ipynb`.

The investigation compares both confusion directions using matched images, appearance measurements, occlusion and mild interventions.

**Finding:** IG→neutrophil errors show stronger appearance differences than the reverse direction, but no single causal explanation is established. Loss of maturation detail at 28px remains plausible, not proven.

Previous results and paused live-app work were untouched.

---

## 26. User | 2026-11-10T00:18:34.672Z

Message ID: `a9f4107b`

I found three limitations worth distinguishing.

1. The analysis tests correlation more convincingly than explanation. Brighter, less saturated IG images are more likely to appear among these mistakes, but that doesn't prove those characteristics caused the models to confuse them. The notebook appropriately acknowledges this.

2. It identifies saturation differences without testing a focused saturation intervention. The five new tests involve brightness, blur and translation. A small saturation experiment specifically on the matched IG ↔ neutrophil pairs would connect the appearance finding to the earlier color-sensitivity work. That's the one additional experiment I'd consider, but it isn't essential for Phase I.

3. The cohorts are small and selected after inspecting the errors. There are only 6 IG → neutrophil pairs for ViT, for example. The bootstrap intervals condition on those selected pairs, and multiple comparisons aren't corrected. The notebook discloses these limitations, which is good.

---

## 27. Assistant | 2026-11-10T00:18:41.188Z

Message ID: `9a220547`

Agreed. The Phase I conclusion should remain **direction-dependent appearance associations, not a causal explanation**.

A focused saturation intervention on the same matched pairs is the clearest optional follow-up: track true corrections, switches into other wrong classes, and damage to correct controls—not merely exits from the original confusion.

The small, post-hoc cohorts and conditional, uncorrected intervals make the findings exploratory. I’d leave Phase I as-is and reserve saturation for a follow-up unless you want it added now.

---

## 28. User | 2026-11-10T00:19:13.719Z

Message ID: `782c0553`

I'd make one editorial improvement: change the section's emphasis from “why these classes are confused” to “which observable properties distinguish their misclassifications.” That matches the evidence more precisely.

---

## 29. Assistant | 2026-11-10T00:19:50.989Z

Message ID: `ceb662d9`

I’ll reframe the heading, question and conclusion around observable differences in the misclassifications, without changing the analysis or results.

---

## 30. Assistant | 2026-11-10T00:20:35.599Z

Message ID: `bfcccc64`

Updated and pushed `e7f515e`.

The section now asks **which observable properties distinguish IG–neutrophil misclassifications**. The question and conclusion use descriptive rather than causal framing; code and results are unchanged, and previous wording is archived.
