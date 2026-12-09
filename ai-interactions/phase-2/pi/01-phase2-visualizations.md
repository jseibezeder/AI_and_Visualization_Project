# Phase II · AI interaction record

Tool: Pi coding assistant. Scope: user prompts in this Phase II conversation, in order, verbatim.

## Impact on the analysis

- **Implemented:** The assistant used Phase I's repeated immature-granulocyte confusions to choose two specific rivals (monocytes and neutrophils). It proposed layer-wise neighborhoods, contrastive Integrated Gradients, and a linked example gallery. The notebook combines these on the same error/control pairs rather than picking visually striking examples. Human review of these decisions and comparison with the other pair are pending.
- **Refined:** The assistant added a raw-RGB reference, controls whose runner-up was the same rival, and an equal-area random masking baseline. Replay reproduced all saved clean class decisions on this branch. Checking the other pair's Phase I notes revealed a different ResNet-18 checkpoint; the analysis uses this branch's native 28px model and does not pool the results.
- **Failure and verification:** The first AI-generated notebook creation command exceeded the tool's input limit; it produced no file and had to be split into smaller steps. More importantly, the measured ranked masks did not beat random masks for either CNN's neutrophil errors. The resulting interpretation treats those heatmaps as hypotheses rather than reliable explanations of that error group. The notebook reports a completeness diagnostic and separates ranked and random drops so the failed check is visible.
- **Practice to carry forward:** Verify checkpoint/preprocessing provenance before comparing pair results. Require a same-area control before interpreting a heatmap, and report where the check fails rather than keeping only supportive examples.

## Prompt 1 · 2026-12-06T09:47:23.156Z

````text
Overview
In this lab assignment, you will gain hands-on experience in both Vis4AI and AI4Vis. The main track of this assignment focuses on Vis4AI, where you will use visualization to investigate an AI model through two phases that ask two complementary questions:

Phase I: How does the model behave?

Phase II: What did the model learn?

You will work in groups of four students, divided into two pairs. To experiment with AI4Vis, in each phase of the Vis4AI track, one pair will conduct the process with the support of Generative AI, while the other pair will conduct it without Generative AI. The pairs will switch roles between the two phases. You will reflect on and communicate the lessons learned from this experience.

Note: Creative team names are welcome so the groups can be easily distinguished during presentations and grading. You can also use a team name generator.

Choosing a task and a model
You must choose a model trained on a specific task. You may use a pre-trained model, or train or fine-tune a model on your task. Your model can be discriminative or generative. For general-purpose LLMs, you may narrow your analysis to a specific task such as problem-solving, scientific question answering, text summarization, harmful prompt handling, etc. Your analysis may focus deeply on one model or compare several models. For LLMs, you may also compare different personas or prompting strategies. All four group members should work together to select the model and task they will investigate.

Vis4AI
Phase I: How does the model behave?
In this phase, you will treat the model as a black box; you don’t look inside it. You only look at inputs and outputs and build up a picture of its behavior from that alone. To this end, you need a dataset of inputs from which you can obtain model outputs. This dataset can be:

an official test set released with the model

an established benchmark for the same task

a synthetic dataset designed by you to investigate particular edge cases or hypotheses

The dataset needs to be large enough that any pattern you report can be shown to be systematic behavior, not a handful of cherry-picked examples.

What counts as “behavior” can include specific error patterns, biases, hallucinations, or shifts in output characteristics like diversity, confidence, style, etc. 

If you have access to the training data, you can also explore it as a source of hypotheses. For example, exploring the training data might show that a class is underrepresented; you would then go back to the model outputs to confirm or disconfirm that this shows up as biased behavior.

Note that we are not aiming for a model performance report; a table of benchmark scores is not sufficient. Your visualization should expose behaviors that cannot be understood from aggregate performance measures alone. Additionally, simply identifying a pattern is not sufficient; you are supposed to understand it in depth. For example, if you have a 2D projection of inputs, discovering a cluster for which the model makes many incorrect predictions is not enough. You are expected to ask further questions like: What distinguishes this cluster from other clusters? Why is the cluster particularly dense or sparse? Does it have sub-clusters where the model behaves differently? etc.

Phase II: What did the model learn?
In this phase, you will investigate how the model produces particular predictions or outputs, ideally continuing directly from where Phase 1 left off. For example, try to dig into the behaviors you found in Phase I. This means opening the black box (weights, representations, attention, gradients).

You might compare how different input groups are organized in the learned representation space, or investigate how these representations change from one layer to another. If you train or fine-tune the model yourself, you may also examine when a particular behavior emerges during training or visualize how input representations change across checkpoints. You may use explanation techniques such as saliency maps, attention maps, LIME, SHAP, and K-nearest neighbors, or other techniques. Each pair should use at least two techniques and compare or combine the insights they provide.

The goal is not simply to visualize how the model represents an arbitrary set of examples, but to understand which regions of the representational space are associated with different behaviors or input groups. For example, instead of displaying several saliency maps and describing them individually, you might hypothesize that the model relies more heavily on background information for an error group discovered in Phase I. You would then compare saliency maps across correct and incorrect examples to understand whether this difference is consistent.

AI4Vis
At the beginning of the assignment, each group must divide into two pairs:

AI-aided pair: conducts the Vis4AI track with Generative AI as an active part of the process. This can include using LLMs (e.g., ChatGPT, Claude) to brainstorm analytical directions, interpret visualizations, suggest or generate visualizations, and write or modify visualization code.

Human-only pair: conducts the Vis4AI track without using Generative AI. They should rely on their own reasoning and coding skills. They can still use AI lightly for code completion (not generation) and for searching and understanding documentation.

At the end of Phase I, the two pairs must switch roles. 

Both pairs must work on the same model and task. At the beginning of each phase, the group should also agree on a common direction. This should include, for example:

The main question(s) to investigate 

The data to use

The initial visualization to start from

Which findings from Phase I are worth investigating further in Phase II

…

After agreeing on the common direction, the two pairs should conduct their investigations separately. The two pairs may also communicate and align throughout the assignment. However, the goal of this communication should not be to make the two pipelines identical. For example, when one pair discovers an interesting result, the other pair does not automatically need to reproduce the same analysis. Instead, the group should preserve differences in how the two approaches develop, while maintaining a shared overall direction, so these differences can be meaningfully discussed later.

At the end of each phase, the two pairs should come together to compare their processes and findings. The aim is not to determine a winner but to identify what changes when Generative AI becomes part of the visualization pipeline. Therefore, you should, for example,  examine:

Were there insights found by the human-only pair that the AI-aided pair overlooked, or vice versa?

How did their visualization choices differ?

Did AI assistance change the breadth or depth of the investigation?

Did it help the AI-aided pair move more quickly, or did verifying and correcting AI suggestions introduce additional work? 

How did the two pairs differ in their confidence in their conclusions, and what evidence justified that confidence?

…

Additional expectations for the AI-aided pair
Because Generative AI can accelerate the process, the AI-aided pair is expected to use this opportunity to implement richer interaction or broaden the analysis.

They must maintain a clear record of their AI use throughout the process. This record should document interactions that influenced the analysis or provide evidence about the strengths and limitations of AI assistance, including:

The important prompts used

How AI-generated suggestions affected subsequent analytical decisions

Which suggestions were accepted, modified, or refined, and why

They must also report:

Failure patterns observed during AI-assisted analysis

Emerging best practices for using AI effectively during visualization and model analysis

Deliverables
Group Formation
Please form groups of four with your colleagues to work on the assignments. The same group will work on both Phase I and Phase II. You can use the Discussion Forum to find group members. One member must register the group by making an entry here.

Deadline: 21.10.2026 23:59

Task Selection
Decide on a task, model, and input dataset. Let one of your group members register it by making an entry here.

Deadline: 28.10.2026 23.59

Midpoint Submission - End of Phase I
Each group must submit:

Their public GitHub repository link.

The AI interaction record for Phase I, in the repository.

The reflection on GenAI usage report, in the repository.
A link to a recorded progress-update video of up to 5 minutes. Exceeding the time limit results in a point deduction.

Please refer to the organizational details section for more information on how to organize your GitHub repository.

Update video structure: Briefly introduce the problem, summarize what each pair did and found, and show key visualizations in slides, a notebook, or the UI.

Deadline: 11.11.2026 23:59

Final Submission - End of Phase II
Each group must submit:

Complete code from both pairs.

AI interaction records from both phases.

An updated reflection on GenAI usage report, in the repository.
A 10-minute recorded presentation and a slide deck. Running longer or shorter than the time limit results in a point deduction. Sped-up videos won't be viewed.

Please refer to the organizational details section for updated information on how to organize your GitHub repository.

Presentation structure: The final presentation should tell a coherent story of the whole project: Problem and motivation, methods and findings by both pairs for Phase I and Phase II, and AI4Vis reflection. Please refer to the guidelines for more details.

Live presentation: The last 5 lab slots will be dedicated to live presentations. A random subset of projects will be selected for live presentation during these slots. If your project is selected, you will present it live instead of having your recorded presentation played during the session. The whole group or a single member can give the presentation.

Deadline: 09.12.2026 23:59

Grading
This assignment is intentionally open-ended to encourage creativity. When grading, we will therefore consider the ambition and originality of the problem you choose to tackle. The quality of the resulting analysis still matters most. However, a group that successfully investigates a challenging problem may receive more credit than a group that reaches the same basic assignment goals using a relatively simple problem. We encourage you to choose a project that is feasible within the available time but gives you room to go beyond the most straightforward solution. look throught the repo and this are the gradining guidlines, we are ciurretnly in phase 2, if you want to code something ONLY create the file phase2_visuals.ipynb in visualization/ also document all teh prompts i send you in a specific file
````

## Prompt 2 · 2026-12-06T10:07:45.728Z

````text
implement thosesaliency maps, attention maps, LIME, SHAP, and K-nearest neighbors, or other techniques for all the models and give multiple classes as example, especialy those who where hard to distinguish, afterwards I compare them visually and tell you which to keep
````

### Impact on the analysis

- The user requested a broad comparison before narrowing the methods. The assistant retained the cohort analysis and added a side-by-side gallery using identical images and class contrasts across models, with both directions of the main confusions and correct controls.
- The assistant used real ViT attention rollout and signed Grad-CAM for CNNs rather than treating CNN responses as attention. It used the same block masks and baseline for the LIME and approximate KernelSHAP comparisons, showed LIME holdout fit, and displayed the validation neighbors as actual images.
- The visual comparison and decision about which methods to retain are still up to the user.

## Prompt 3 · 2026-12-06T10:20:35.112Z

````text
i cant see the section in the nodebook? Method-comparison-gallery
````

The assistant verified that the local notebook contains the section and all nine saved figures, then replaced the renderer-dependent link with directions to the notebook outline and gallery output cell.

## Prompt 4 · 2026-12-06T10:23:54.521Z

````text
now additionally implement Linear probing    II    Investigate information learned at different layers
Centered Kernel Alignment (CKA)    II    Compare internal representations
Weight and filter visualization    II    Investigate learned filters
Checkpoint representation analysis    II    Investigate how representations evolve during training is everything clear about the techniques or do you need additional information?
````

The assistant added frozen linear probes fit only on training examples, CKA on aligned held-out samples (including the hard-class subset), first-layer filter visualizations, and checkpoint comparisons. Inspection found no step or run metadata in the bundled ResNet weights and only one bundled ViT snapshot. The assistant used unordered comparisons by default and implemented a separate timeline mode for verified same-run snapshots instead of interpreting filename suffixes as epochs.


## Prompt 5 · 2026-12-06T10:57:57.882Z

````text
now also implement: 1. Sample-wise prediction trajectories across layers
Best extension of your current linear probing analysis.

Your existing linear probing plot shows how recall and misclassification rates change across layers. However, it does not show whether the same individual images remain misclassified.

You could visualize how the linear probe prediction changes for each individual test image.
Prediction trajectories — True class: IG

IG (correct)

Monocyte

Neutrophil

Each row represents the same test image across different layers.
You can identify four interesting behaviors: consistently correct samples, errors corrected in deeper layers, persistent errors and errors introduced in deeper layers.

Research question: Are systematic IG → Mono errors already present in early representations, or do they emerge during deeper feature processing?

You could subsequently apply your signed attribution maps to each of these groups.

Implementation: Seaborn heatmap using your existing linear probe predictions.

Effort: Very low, since you already have most of the required data. 2. Sankey diagram — How misclassifications change across layers
A Sankey diagram provides another way to visualize prediction transitions, but aggregated across an entire class.
Prediction flow for 100 true IG samples

IG

Monocyte

Neutrophil

Simplified example restricted to the three classes. Ribbon width represents the number of samples transitioning between predictions.
Unlike your existing line plots, a Sankey diagram allows you to investigate where the misclassified samples go.

For example, does a reduction in IG → Mono errors correspond to more correct IG predictions, or are some of those errors simply becoming IG → Neut errors?

You could create one Sankey diagram for each of your three architectures.

Implementation: plotly.graph_objects.Sankey

Effort: Low. 4. Decision-margin distributions — Violin or box plots
Your signed explanation visualization already uses the difference between the rival and true class scores.

You could extend this idea to the entire test dataset.

Define a decision margin:
\[
m(x)=z_{\text{true}}(x)-z_{\text{rival}}(x)
\]

Positive values favor the true class, while negative values favor the rival class.
IG versus Monocyte decision margin
Hypothetical distribution of linear probe score margins across layers.
This visualization is more informative than simply reporting recall, because it shows how clearly the representations separate two classes.

You could investigate whether difficult samples remain strongly associated with the wrong class throughout the network, or whether the decision only becomes problematic at a later stage.

Implementation: seaborn.violinplot() or seaborn.boxplot().

Use probe scores for intermediate layers and consider normalizing margins before comparing different probes, since their score scales may differ.

Effort: Low. . Aggregate signed attribution maps
Probably the most useful extension of your existing explainability visualization.

Your current figure shows several explanation techniques for one individual misclassified image. Instead, you could aggregate attribution maps across entire error groups.
Average signed attribution — IG versus Mono
ResNet18

ResNet50

ViT

Correctly classified immature granulocytes



Immature granulocytes misclassified as Monocytes





Supports Monocyte

Supports IG

Schematic examples of group-level attribution patterns.
You could create separate aggregate maps for correctly classified IG samples, IG → Mono errors, IG → Neut errors, errors shared by all three models and errors unique to one architecture.

Importantly, use the same rival-versus-true attribution target for both the correct and incorrect groups.

You could also visualize the difference between the average correct and incorrect attribution maps.

Research question: Are particular spatial regions systematically associated with misclassification across an entire error group?

Limitation: Averaging unaligned cells can blur important structures. Align the cells where possible or aggregate attribution using anatomical region masks. Consider averaging positive and negative attribution separately to prevent cancellation.

Effort: Low–medium, since you already generate signed maps. 8. Concept Activation Vectors (TCAV)
Instead of explaining predictions through individual pixels, TCAV allows you to investigate human-interpretable concepts within learned representations. It measures the sensitivity of predictions to directions associated with user-defined concepts. 
Proceedings of Machine Learning Research+1


For BloodMNIST, possible concepts could include a segmented nucleus, round nucleus, large nucleus, irregular cell boundary, dark purple staining, cytoplasmic granularity or nucleus-to-cytoplasm ratio.
Concept sensitivity across architectures
Example TCAV scores for Monocyte predictions

ResNet18

ResNet50

ViT


00.250.50.751Nucleus shapeCell boundaryDark stainingCell sizeBackground















Illustrative scores representing the fraction of samples with positive sensitivity to a concept.
You could compare concept sensitivity across layers, architectures and correct versus incorrect predictions.

For example, you could test whether ViT relies more strongly on nuclear shape, whereas the ResNet models are more sensitive to staining characteristics.

This would move your project from pixel-level explanations toward semantically interpretable explanations.

Implementation: Captum TCAV.

Effort: Medium–high, because you need reliable concept examples, appropriate control groups and statistical validation. The resolution of your BloodMNIST images may also limit which morphological concepts can be identified reliably. 7. Deletion and insertion curves — Evaluating explanation quality
This would make your existing explainability analysis considerably stronger.

You currently visualize what the explanation techniques identify as important. But do those highlighted regions actually affect the prediction?

Deletion and insertion curves test explanation faithfulness by progressively removing or restoring input features according to their estimated importance. 
Vitali Petsiuk+1

Deletion curve
Confidence in the original predicted class as important regions are removed
Integrated GradientsGrad-CAMSHAPRandom masking

0%25%50%75%100%0%10%20%30%40%50%100%
















Insertion curve
Confidence as the most important regions are gradually restored
Integrated GradientsGrad-CAMSHAPRandom restoration

0%25%50%75%100%0%10%20%30%40%50%100%















Hypothetical results. Faster deletion drops and insertion increases generally indicate more faithful feature rankings under the chosen perturbation.
For your signed maps, you could go even further:
- Remove regions supporting the rival class and check whether the rival-versus-true score margin decreases.
- Remove regions supporting the true class and check whether the margin increases.
- Compare both results with random masking.
This would directly test whether the red and blue regions in your signed attribution maps behave as expected.

Use several masking strategies to reduce the risk of drawing conclusions from artificial masking artifacts.

Effort: Medium.

Research value: Very high.
````

The assistant retained per-image probe scores to link trajectories, Sankey transitions, and train-scaled margin distributions. It reused matched cohorts for signed map aggregates, and reused gallery examples for signed faithfulness curves with matched random orders under two baselines. Anatomy labels were unavailable, so TCAV uses paired color and fine-detail image proxies, a validation separability check, and random within-pair swaps; anatomical claims remain out of scope.


## Prompt 6 · 2026-12-06T12:09:08.198Z

````text
ok i got an idea code it: for each model exract the hidden reps per layer as you already do and visualize them with the right classes as tsne, as done in phase 1.
````

The user proposed extending Phase I’s class-colored t-SNE to hidden representations. The assistant used the same balanced test sample and class palette for all models, preserved a shared RGB reference, and explained why independently fitted projections cannot be compared by their coordinates.


## Prompt 7 · 2026-12-06T12:13:08.570Z

````text
can you also make an animation/ interactive, where we have a slider/button and the points move the next position
````

The assistant added stage sliders and Play/Pause controls using stable test IDs. It aligned successive t-SNE layouts to reduce arbitrary rotation, reflection and scale changes, and documented that tweened motion is not a measured feature trajectory.

## Prompt 8 · 2026-12-06T12:15:51.402Z

````text
do the same but with PCA
````

The assistant reused the same samples and hidden features for PCA, and shared the animation controls between PCA and t-SNE. The static PCA plots expose the original axes and per-component variance, while the animations align successive layouts and label the combined explained variance.

## Prompt 9 · 2026-12-06T14:06:38.949Z

````text
for the lime plots can you makr it into a higher resolution?
````

The assistant refit the gallery’s LIME maps on 49 regions instead of 16, evaluating new perturbations instead of smoothing the display. It retained the 16-region LIME fit for the common-grid deletion/insertion comparison.

## Prompt 10 · 2026-12-06T14:13:53.292Z

````text
is it normal that for the saliency maps for the ViT we dont see anything?
````

The assistant replayed the gallery’s input gradients for ViT and ResNet-18. All nine ViT maps had nonzero saliency at every input location, but scaling opacity by the maximum made most of the overlay faint. The assistant suggested percentile-based display scaling or pooling the gradient to the native image resolution; the notebook was not changed.

## Prompt 11 · 2026-12-06T14:15:04.173Z

````text
can you make them visually better
````

The assistant replaced the faint saliency overlays with standalone heatmaps beside the original images. It average-pooled ViT saliency for display at the native 28×28 resolution and chose a per-image 99th-percentile color cap, without changing how the underlying gradients are computed.

## Prompt 12 · 2026-12-06T14:21:15.247Z

````text
can you include all of it again, also you can delete grad-cam/vision rollout and integrated gradient,also the resolution for lime and kernelshap should be 10x10
````

The assistant kept the remaining Phase II analyses and nine gallery cases, removed the three requested techniques, and fit both LIME and KernelSHAP on 100 regions using the same actual masking evaluations. The cohort attribution analysis switched to signed saliency, and deletion/insertion now compares the new LIME and KernelSHAP rankings against random orders.

## Prompt 13 · 2026-12-06T14:31:24.403Z

````text
also remove kernalSHAP and why didnt you change salency map to include everything
````

The assistant removed KernelSHAP from the notebook and interpreted “include everything” as showing the whole input with all RGB gradients contributing. The gallery now displays 224×224 ViT and 28×28 ResNet saliency maps without spatial averaging or percentile clipping. Deletion/insertion compares the 10×10 LIME fits against randomized orders.

## Prompt 14 · 2026-12-06T14:37:14.461Z

````text
you can delete the method 1 and 2 at the beginning of the nodebook as well as the PCA part
````

The assistant removed the opening Method 1 and 2 analyses and the standalone PCA plots and animations. Shared cohort preparation was relocated so aggregate saliency and TCAV still run independently of the removed sections. The gallery and t-SNE plots and animation were retained.

## Prompt 15 · 2026-12-06T14:47:01.561Z

````text
in the representation geometry you can delete the 3 class case and only keep all classes, also delete the filter visualization adn the different checkpoint representations
````

The assistant retained only the all-class CKA heatmap and removed filter visualization and checkpoint comparisons. The linear probes and remaining analyses were not changed.

## Prompt 16 · 2026-12-06T14:50:24.437Z

````text
delete the sankey diagram and instead add an extra individual probes traj with all classes
````

The assistant kept the focused trajectory heatmap and replaced the Sankey with per-image prediction heatmaps for all eight true classes. Final-stage errors appear first in each model panel.

## Prompt 17 · 2026-12-06T14:51:51.086Z

````text
also delete the violin plot
````

The assistant removed the margin violin plot and kept the focused and all-class trajectory heatmaps.

## Prompt 18 · 2026-12-06T14:57:51.104Z

````text
imporve the Signed deletion and insertion curves plots(better/easier to explain)
````

The assistant simplified the figures to two curves per panel: LIME-ranked blocks versus random blocks, with a guide at 25% and the margin difference annotated. It moved the blur-baseline comparison to a compact table while keeping the rankings and underlying experiment unchanged.

## Prompt 19 · 2026-12-06T15:02:58.689Z

````text
for the animation of TSNE the specific clusters "jump" very far per step, could this be animated more smoothly
````

The assistant slowed both slider and playback transitions, applied easing, and added a short pause between layers in playback. Every frame retains stable point IDs, and the saved layer coordinates were verified unchanged.

## Prompt 20 · 2026-12-06T15:05:28.000Z

````text
no i did not meant the animation per se, but for example on cluster jumps from top right to bottom left
````

The user clarified that the problem was the positions of clusters between layers, not animation speed. The assistant used the previous layer’s layout to initialize each animated t-SNE fit, with no class labels used to place the points. The separate static plots remained independently fitted at this point.

## Prompt 21 · 2026-12-06T15:13:49.546Z

````text
delete the TCAV, aggregated signe attribution and the # All-class counterpart to the focused trajectory heatmap above. and change the static TSNE to TSNE with warm init
````

The assistant removed TCAV, aggregate signed attribution, and the all-class trajectory heatmaps, keeping the focused trajectory heatmap. Static t-SNE and its animation now share one warm-started layout sequence per model.

## Prompt 22 · 2026-12-06T15:16:08.997Z

````text
finally clean up the file, delete everything thats not needed anymore, withour changeing any of the plots or important info
````

The assistant removed unused probe score calculations left over from the violin plots and simplified the LIME-versus-random bookkeeping. It verified that all 21 saved outputs were unchanged and that the simplified probe returned identical predictions in both solver branches.

## Prompt 23 · 2026-12-06T15:35:03.858Z

````text
delete the Signed deletion and insertion curves section
````

The assistant removed the section, its code, and its saved figures and table. The other 18 saved outputs were retained.

## Prompt 24 · 2026-12-07T08:31:26.730Z

````text
make the tsne animation more compact, they are too big currently/too much white space
````

The assistant reduced the size and margins of all three animated charts and tightened the plot bounds without changing point coordinates, layer controls, or animation timing.

## Prompt 25 · 2026-12-08T17:59:45.081Z

````text
in the salency/LIME plot delete the kNN plot and also the code for it, additional there should be an option to define in a list what networks shoule be shown, so if ["resnet18", "resnet50", "Vit"] each plot has 3 rows. Further, there should be less plots, just one good case, one bad case, and keep TEST 1797 sample
````

The assistant removed the kNN column and its validation-embedding code. The gallery now uses `GALLERY_NETWORKS` to choose and order rows, with fixed test images 135 (correct IG), 290 (IG misclassified as monocyte), and 1797 (platelet).

## Prompt 26 · 2026-12-08T18:29:49.380Z

````text
in phase 2 can you do some visualizations reagard data augmentaion made in phase 1, so like how roation or size matter for prediction, do this at the very end
````

The assistant appended a comparison of saved Phase I clean, rotation, and crop predictions and a controlled study of quarter turns and crop sizes. Both plots compare accuracy and prediction changes versus the clean images for all three models.

## Prompt 27 · 2026-12-08T18:32:53.826Z

````text
yes, we had these plots already in phase 1, but phase 2 is about looking into the model and analyizing why it behaves this way
````

The assistant replaced the accuracy comparisons with paired hidden-layer drift and a decomposition of IG-versus-rival margin changes through the actual classifier heads.

## Prompt 28 · 2026-12-08T18:46:23.980Z

````text
what does the second plot say
````

The assistant explained how to read the margin decomposition and what differs between ViT and the ResNets.

## Prompt 29 · 2026-12-08T18:48:42.530Z

````text
but thats still not fully what i wanted, can you come up with a salency map for the rotated and croped version for all in comparision ti the original image
````

The assistant added side-by-side input images and full-resolution saliency maps for the original, rotated, and cropped views of all three gallery examples, with one row per model and a shared saliency scale within each row.

## Prompt 30 · 2026-12-08T18:54:54.521Z

````text
delete the What moves the classifier toward or away from immature granulocyte plot and the How far does the same image move in feature space? not all points are inside the image adjust the max accordingly
````

The assistant removed the classifier margin plot and its dedicated calculations. The feature-drift plot now uses a shared y-axis maximum set 15% above the largest point, with the legend below the panels.

## Prompt 31 · 2026-12-08T18:57:05.716Z

````text
now in phase 2 write for all plots an interpretation
````

The assistant added or expanded interpretations for all eight plot groups in the Phase II notebook, with per-example notes for both saliency galleries. All code cells and saved outputs were verified unchanged.

## Prompt 32 · 2026-12-08T18:59:32.543Z

````text
look ar the ai-interation folder the numbering is inconsistent
````

The assistant verified that the retained prompts were numbered 1–31 without gaps and continued from the current numbering without restoring deleted entries.

## Prompt 33 · 2026-12-08T19:05:19.860Z

````text
is this true Patch embedding artifacts: The grid-like structures visible in your ViT saliency maps are consistent with its patch-based architecture. and if yes fix it for all plots with ViT salency maps
````

The assistant confirmed that the ViT uses 16×16 patches and applied labeled, display-only smoothing to its saliency maps in both galleries. The notebook keeps raw gradients and predictions unchanged.

## Prompt 34 · 2026-12-08T19:09:42.023Z

````text
do the same for rotation/croping for LIME
````

The assistant added signed 10×10 LIME comparisons for the original, rotated, and cropped images. The views share a coefficient scale within each model row and report held-out fit quality.

## Prompt 35 · 2026-12-08T20:45:55.908Z

````text
what do you mean by clean image distance in this plot ## How do rotation and cropping change learned features?
````

The assistant explained that the denominator is the root-mean-square Euclidean distance between distinct unaugmented test images in the same model’s feature space at the same layer.

## Prompt 36 · 2026-12-08T21:58:44.057Z

````text
ok the phase_2 file has some added code so do not delete this, now do linear probing on the various representions through layers and compare them with the data aug techniques, for each model a lineplot with 3 lines, one per setting and 4 points for the 4 layers as already done
````

The assistant appended layer-wise comparisons for clean, rotated, and cropped images, with a single clean-trained probe per layer and model. All existing notebook cells were preserved.

## Prompt 37 · 2026-12-08T22:04:09.245Z

````text
above you did a plot for the clean image but with several classes, change this to a single plot with 3 curves, one for each model
````

The assistant replaced the clean-test class-specific panels with a single macro-recall plot containing one curve per model and a shared raw RGB starting point. The separate augmentation comparison was left unchanged.

## Prompt 38 · 2026-12-09T09:52:52.517Z

````text
can add at the end lime again using the Lime image expaliner package
````

The assistant appended a `LimeImageExplainer` comparison using SLIC superpixels and true-class probabilities for the original, rotated, and cropped gallery images. The earlier grid-based LIME analysis was left intact.

## Prompt 39 · 2026-12-09T09:57:30.491Z

````text
delete the last plot and replace all lime plots generated by you with the line library
````

The assistant removed the duplicate LIME section at the end and switched the existing LIME panels to the library’s `LimeImageExplainer`, keeping the 10×10 grid and true-versus-rival comparison.

## Prompt 40 · 2026-12-09T11:25:53.935Z

````text
make a plot of the mean saliency maps over all test images
````

The assistant added full-test-set mean saliency maps for the three models. Each image contributes equal saliency mass, and all three heatmaps use the same scale relative to a uniform map.

## Prompt 41 · 2026-12-09T11:30:47.844Z

````text
now also the mean lime
````

The assistant added mean absolute and signed 10×10 LIME maps. The saved figure is a labeled balanced preview with 24 test images; the notebook is configured to run all 3,421 test images by default.

## Prompt 42 · 2026-12-09T11:35:40.570Z

````text
now do both mean saliency and LIme for the augmenations
````

The assistant added paired original, rotated, and cropped comparisons for mean saliency and mean absolute and signed LIME. Each image keeps the same class contrast across views.

## Prompt 43 · 2026-12-09T13:11:52.650Z

````text
change the README to be more specific on the context of the project, look into ai_reflection for extra context, plus all relevant results will be merged into the main
````

The assistant rewrote the README using the AI reflection and supplementary findings, documented both phases and pairs, and noted that relevant results will be consolidated on `main`.

## Prompt 44 · 2026-12-09T13:40:57.271Z

````text
now compare the mean saliency map between correctly classified examples and incorrect samples
````

The assistant added model-specific correct and incorrect mean saliency maps, difference maps, and a summary of central saliency for the clean test set.

## Prompt 45 · 2026-12-09T13:58:11.288Z

````text
what are the top 3 prompts used in the ai-interaction folder
````

The assistant selected three prompts by their impact on the final analysis: layer-wise augmentation probes, individual prediction trajectories, and paired augmentation saliency.

## Prompt 46 · 2026-12-09T14:00:59.032Z

````text
what are the next 3
````

The assistant continued the ranking with the correct-versus-incorrect saliency comparison, warm-started t-SNE, and migration to `LimeImageExplainer`.

## Prompt 47 · 2026-12-09T14:08:19.893Z

````text
this should be also in the readme In your root directory, create `README.md` and add your task, models(s), and dataset(s) details. Additionally, clarify your repository structure; make it clear where the code for each phase and each pair is located.

In your root directory, create a directory `ai-interactions/` to document your interactions with GenAI. You are free to organize your records and use whichever format you prefer (e.g., .txt, .md, .json, .csv). Record the important interactions that influenced your analysis or provide evidence of the strengths and limitations of GenAI assistance.  Separate Phase I from Phase II records.

In your root directory, create `ai_reflection_midpoint.md` and include a reflection on your Phase I experience with GenAI. Include the AI-aided pair's first and last names and student IDs at the beginning of the report for each phase, make it clear which students were AI-aided in each phase.
````

The assistant documented the four phase/pair code locations in the root README, reused the Phase I pair’s midpoint reflection and interaction records from `HeuVik2`, and indexed the records separately by phase.

## Prompt 48 · 2026-12-09T14:14:17.203Z

````text
did you get the mid point reflection from another branch?
````

The assistant confirmed that it copied the reflection from `origin/HeuVik2` without merging the branch and only clarified the heading.

## Prompt 49 · 2026-12-09T14:34:14.747Z

````text
make the ViT Tsne animation into a gif or some sort of graphic where i can influence the steps that i can copy into powerpoint. the second one is prefered
````

The assistant exported the five saved ViT t-SNE stages to `imgs/vit_tsne_steps.pptx`, with clickable stage tabs and manual slide navigation.

## Prompt 50 · 2026-12-09T14:36:42.223Z

````text
ok now make it also into a video
````

The assistant exported the same five ViT t-SNE stages to `imgs/vit_tsne_animation.mp4`, with pauses at each stage and interpolated transitions. The click-through PowerPoint deck was left unchanged.

## Prompt 51 · 2026-12-09T14:40:16.203Z

````text
make it more simplistic, like delete the poistions between are interpolated
````

The assistant removed the on-screen interpolation note, shortened the subtitle, and saved the simplified video as `imgs/vit_tsne_animation_simple.mp4`.

## Prompt 52 · 2026-12-09T14:41:45.237Z

````text
also skip ther intermediate acption block 3 -_ block 6, just write the next block
````

The assistant exported `imgs/vit_tsne_animation_next_block.mp4`. During each transition, the caption and highlighted tab show only the upcoming stage.

## Prompt 53 · 2026-12-09T16:06:26.760Z

````text
know seperate the groups, group 1 just worked in teh visualizations folder, make a folder group1 where you move anything into it, and grou2 worked with the folder Phase 1 and phase 2 was the file exploratory_analysis.ipynb, pixel_pca file can be deleted, groupe 1 was first human only the nai aided nad group 2 was vice versa, updated the README to mention this and where the code can be found
````

The assistant moved the notebooks into group folders, updated the README with each group's role in each phase, and verified setup from the new paths.
