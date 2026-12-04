AI-aided pair: Viktor Szolga (K12219271) and Tobias Halmdienst (k12215223).

# Black-box brainstorming, experimental plan and interpretation

Source: ChatGPT conversation `6aeb1e63-e8c8-83ed-9d2c-26109dd781d4`, Explore Model Behavior.

Selected Phase I exchanges on this topic, in conversation-tree order. Replies are taken from the native conversation export, not reconstructed assistant summaries.

User and assistant text is reproduced from the source records. Historical results reflect the stage at which each message was written.

---

## 1. User | 2026-11-04T12:02:21.752Z

Message ID: `5267f942-9db0-4aa6-9370-f1c7ce9cb74e`

we have the task to investigate a models behavior on the blood mnist bloodcells dataset. we are not allowed to look into the model just to use input and output. the models are a resnet and a vit. what are methods to visualize/explore model behavior. we should not just report performance metric etc. we are allowed to look at training validation and test data (though i do not know whether we have access to the split used by the authors that trained the model we use)

---

## 2. Assistant | 2026-11-04T12:02:50.861Z

Message ID: `b3ee2dfd-6def-4255-9bb8-695348ba8a2f`

I’ll focus on methods that are genuinely black-box: changing inputs, observing the ResNet and ViT outputs, and comparing their behavior. I’ll also distinguish visualizations that explain individual predictions from experiments that reveal systematic differences between the two models.

---

## 3. Assistant | 2026-11-04T12:03:21.060Z

Message ID: `82734c1e-c9d6-4472-a186-d36256e8c3b4`

For this task, I would approach the ResNet and Vision Transformer (ViT) as **two black-box systems whose decision-making behavior you can investigate experimentally**.

The goal shouldn't just be to determine which model is more accurate, but to answer questions such as:

- **What visual information influences each model's predictions?**
- **How stable are their predictions when an image changes slightly?**
- **When do ResNet and ViT disagree, and what distinguishes those images?**
- **Do they rely on biologically meaningful features or potentially irrelevant cues?**
- **Are there systematic differences in how they classify different types of blood cells?**

The most interesting part is that you have two different architectures. You can design experiments that reveal their behavioral differences without ever inspecting their weights, gradients, attention maps, or internal representations.

## 1. What makes BloodMNIST interesting?

The official <Entity category="dataset" value="BloodMNIST" disambig="MedMNIST blood cell classification dataset"/> dataset contains 17,092 RGB images across eight blood-cell classes. The standard version is just 28 × 28 pixels, and the official dataset provides training, validation, and test splits. Higher-resolution MedMNIST+ versions also exist. <Cite refs={["turn962679search0","turn962679search2"]}/>

This low resolution is important: a one-pixel shift, blur, or small color change can significantly affect the information available to a model.

I would organize your investigation around the following methods.

## 2. Black-box investigation methods

| Method | Visualization | What you can discover |
|---|---|---|
| **1. Model disagreement analysis** | Galleries of images where ResNet and ViT predict different classes | Which visual cases the models interpret differently |
| **2. Perturbation experiments** | Prediction grids and robustness curves | Sensitivity to rotation, noise, blur, brightness, and color |
| **3. Occlusion sensitivity** | Heatmaps over blood-cell images | Which image regions influence predictions |
| **4. Counterfactual analysis** | Before/after images where predictions switch | What small changes alter decisions |
| **5. Confidence exploration** | Confidence distributions and uncertainty galleries | Whether models are confident about ambiguous or incorrect predictions |
| **6. Class-specific behavioral analysis** | Class-pair galleries and transition matrices | Systematic confusion between particular blood-cell types |
| **7. Background and color dependence** | Original, background-modified, and color-modified images | Whether models exploit staining or background features |
| **8. Decision consistency maps** | Grids showing predictions across controlled input transformations | How stable the local decision region is around an image |

These are all achievable using model input and output alone, although some work better if the models return probabilities rather than only class labels.

## 3. The experiments I would prioritize

### A. Disagreement atlas: where do the models think differently?

This would be my starting point because it directly compares the two models.

Run both models on the same images, collect their predictions, and organize the images into four categories:

<grid columns={2} gap={2}>
  {#each [{t:"Both correct",d:"Look for typical, easy examples"},{t:"Only ResNet correct",d:"What visual characteristics favor ResNet?"},{t:"Only ViT correct",d:"What visual characteristics favor ViT?"},{t:"Both incorrect",d:"Find difficult or ambiguous cases"}] as item,i}
    <grid-item>
      <box border radius="lg" padding={3} gap={1}>
        <row align="center" gap={2}>
          <icon name={i===0?"check-check":i===3?"x-circle":"split"} color={i===0?"success":i===3?"danger":"secondary"}/>
          **{item.t}**
        </row>
        <text color="secondary" size="sm">{item.d}</text>
      </box>
    </grid-item>
  {/each}
</grid>

Create an image gallery for each category, displaying the true class, both predictions, and their confidence scores if available.

Then investigate whether disagreements have something in common: unusual staining, off-center cells, multiple visible cells, particularly small nuclei, or visually similar classes.

A useful extension is to display a **pairwise disagreement matrix**, showing which classes ResNet and ViT tend to substitute for one another. This gives you more insight than merely comparing their overall accuracies.

### B. Perturbation experiments: how sensitive are predictions?

Start with one original image and generate controlled variations.

<box border radius="lg" padding={3} gap={2}>
  <text weight="medium" size="sm">Example experiment layout</text>
  <grid columns={4} gap={2}>
    {#each ["Original","Rotated +10°","Blurred","Brighter","Shifted 2 px","Lower saturation","Gaussian noise","Horizontal flip"] as name}
      <grid-item>
        <box background="surface-secondary" radius="md" padding={2} align="center" justify="center" minHeight="55px">
          <icon name="image" color="tertiary" size="lg"/>
        </box>
        <caption textAlign="center">{name}</caption>
      </grid-item>
    {/each}
  </grid>
  <caption>Conceptual layout: replace the placeholders with transformed versions of one BloodMNIST sample, and show both models' outputs below each image.</caption>
</box>

Rather than checking one transformation, vary its strength continuously. For example, gradually rotate a cell from −30° to +30° and plot both models' confidence in the original class.

This creates a **prediction stability curve** and can reveal whether one model changes its prediction abruptly while the other remains stable.

<text weight="medium" size="sm">Illustrative stability curves — hypothetical data, not model results</text>
<Chart content={{"chartType":"line","meta":{"footer":"An example of the visualization to create, using fabricated values."},"xKey":"angle","series":[{"dataKey":"resnet","label":"ResNet"},{"dataKey":"vit","label":"ViT"}],"yAxisMin":0,"yAxisMax":1,"data":[{"angle":"−30°","resnet":0.58,"vit":0.31},{"angle":"−20°","resnet":0.78,"vit":0.49},{"angle":"−10°","resnet":0.9,"vit":0.82},{"angle":"0°","resnet":0.96,"vit":0.95},{"angle":"+10°","resnet":0.93,"vit":0.87},{"angle":"+20°","resnet":0.8,"vit":0.58},{"angle":"+30°","resnet":0.64,"vit":0.35}]}}/>

For BloodMNIST, I would particularly investigate rotation, shifts, blur, contrast, stain-color variation, and noise. The interesting question isn't just which model is more robust overall, but **whether their sensitivities are class-dependent**.

You must distinguish transformations that plausibly preserve the cell's class from transformations that alter diagnostically useful information. Strong cropping or color changes might not preserve the original classification task.

### C. Occlusion sensitivity: what image regions matter?

You cannot use Grad-CAM without internal model access, but you can create similar-looking importance maps using black-box methods.

One straightforward method is sliding-window occlusion:

1. Take an image and record its original class score.
2. Cover a small image region with a neutral or blurred patch.
3. Query the model again.
4. Measure how much the class score changes.
5. Repeat across the entire image.

The result is a heatmap indicating which covered regions most affected the output.

For a blood cell, you can compare whether the two models are most sensitive to the nucleus, cytoplasm, cell boundary, or background.

There are also established model-agnostic methods:

- <Link url="https://arxiv.org/abs/1806.07421" title="RISE"/> constructs importance maps using randomly masked inputs and model probabilities.
- <Link url="https://arxiv.org/abs/1602.04938" title="LIME"/> perturbs image regions and fits a simpler local model to approximate the classifier's behavior.

Both are compatible with black-box access. <Cite refs={["turn962679academia37","turn499882search0"]}/>

I would compare occlusion maps side by side for the same image, particularly where the models disagree.

However, an importance map is evidence of **sensitivity to an intervention**, not proof that the model understands a biological structure. Artificial masks can also create out-of-distribution images. For 28 × 28 inputs, experiment with small, appropriately scaled masks rather than large ones.

### D. Background versus cell dependence

This is especially interesting for microscopy images.

You could create segmented versions of selected images and perform controlled interventions: modify the surrounding background while retaining the central cell, or modify only the cell region.

The resulting visualization could show:

| Image variant | ResNet output | ViT output |
|---|---|---|
| Original | Prediction + score | Prediction + score |
| Background recolored | Prediction + score | Prediction + score |
| Cell color altered | Prediction + score | Prediction + score |
| Background blurred | Prediction + score | Prediction + score |
| Cell region occluded | Prediction + score | Prediction + score |

You might discover, for example, that one model is highly sensitive to background staining while the other depends more strongly on the cell region. This is a hypothesis to test, not something we can infer merely from the architectures.

## 4. More advanced behavioral exploration

**Counterfactual examples** investigate the smallest controlled change that causes a prediction to switch. For example, how far must a cell be shifted, or how much must its contrast change, before ResNet calls it a different class? Does ViT cross that boundary earlier? You can visualize the original, altered image, their difference, and both predictions. Prefer realistic changes; a minimal pixel perturbation may not have a meaningful biological interpretation.

**Confidence versus visual ambiguity** is another good avenue if you get class probabilities. Collect high-confidence disagreements, low-confidence correct predictions, and high-confidence mistakes. Plot representative image galleries rather than just confidence histograms. This can reveal whether the models' uncertainty corresponds to cases that look visually ambiguous to humans.

**Nearest-neighbor consistency** can also be useful. Find visually similar images using external image features such as color histograms, pixel distance, or handcrafted morphological measurements. Then compare predictions across similar image groups. This does not require hidden model embeddings. You can discover cases where two nearly identical-looking cells receive different predictions.

## 5. What about the training, validation, and test splits?

This matters for interpreting results.

MedMNIST publishes an official split, with 11,959 training images, 1,712 validation images, and 3,421 test images for BloodMNIST. Its NPZ files include the images and labels for all three. <Cite refs={["turn962679search0","turn962679search1"]}/>

But that doesn't establish which data were used to train your particular ResNet and ViT.

I would use the accessible dataset for exploratory, input-output experiments, while explicitly recording that the training membership of the supplied models may be unknown. If you can verify their training provenance, you can make stronger generalization claims. Otherwise, avoid describing any official split as demonstrably unseen by the models.

Also ensure that both models receive the same underlying images, with their respective required preprocessing pipelines, and that their output class indices match. Otherwise, apparent architectural differences might actually come from preprocessing.

## 6. A practical scope for your project

I would build the project around three central figures:

<box gap={3}>
  <row align="start" gap={3}>
    <box background="surface-secondary" radius="lg" padding={3}>
      <icon name="images" size="xl"/>
    </box>
    <box flex="1" gap={1}>
      **Figure 1 — ResNet versus ViT disagreement atlas**

      Representative images organized by correct/incorrect predictions, annotated with true class and model outputs. Focus on visual patterns in their disagreements.
    </box>
  </row>
  <divider color="subtle"/>
  <row align="start" gap={3}>
    <box background="surface-secondary" radius="lg" padding={3}>
      <icon name="chart-line" size="xl"/>
    </box>
    <box flex="1" gap={1}>
      **Figure 2 — Perturbation robustness fingerprints**

      Curves for each model under multiple transformations, accompanied by image sequences showing where predictions change. Compare by blood-cell class.
    </box>
  </row>
  <divider color="subtle"/>
  <row align="start" gap={3}>
    <box background="surface-secondary" radius="lg" padding={3}>
      <icon name="scan-eye" size="xl"/>
    </box>
    <box flex="1" gap={1}>
      **Figure 3 — Black-box sensitivity maps**

      Original images beside ResNet and ViT occlusion maps. Examine whether sensitivity concentrates on the cell or surrounding regions, especially for disagreements.
    </box>
  </row>
</box>

These three figures would complement one another: the disagreement atlas identifies interesting cases, perturbation experiments show how stable those decisions are, and occlusion maps help investigate what parts of the input influence them.

You could then add counterfactual examples for a handful of especially revealing cases.

## 7. One important technical question

{@body const [outputs,setOutputs] = DIL.useState("unknown")}
<box border radius="xl" padding={3} gap={3}>
  **What exactly can you obtain from each model when you query it?**

  <radio-group direction="col" value={outputs} onChange={setOutputs}>
    <radio value="labels">Only the predicted class label</radio>
    <radio value="probabilities">All eight class probabilities (or logits)</radio>
    <radio value="unknown">I don't know yet</radio>
  </radio-group>
  <button block onClick={()=>GenUI.issueNewTurn(outputs==="labels"?"We can only query each model for its predicted class label. Adapt the investigation methods and propose a concrete experimental plan.":outputs==="probabilities"?"We have access to all eight class probabilities or logits. Develop a concrete black-box experimental plan for comparing ResNet and ViT on BloodMNIST.":"We don't yet know whether the models return class probabilities or just labels. Show how to design an investigation that supports both possibilities.")}>Continue with an experimental plan <icon name="arrow-right" inline/></button>
</box>

This determines how far you can go with sensitivity maps, confidence analysis, and decision-boundary exploration. Even with only predicted labels, disagreement analysis and perturbation-based stability studies remain feasible.

**My preferred research question would be:** *How do ResNet and ViT differ in their sensitivity to morphological features, staining, background information, and spatial transformations when classifying BloodMNIST images?*

That gives your investigation a coherent scientific direction, rather than turning it into a collection of unrelated plots.

---

## 4. User | 2026-11-05T14:54:03.402Z

Message ID: `77383cf2-1588-402d-8ce3-31f409bcb6fd`

We have access to all eight class probabilities or logits. Develop a concrete black-box experimental plan for comparing ResNet and ViT on BloodMNIST.

---

## 5. Assistant | 2026-11-05T14:54:13.863Z

Message ID: `68863672-ef8e-4b9d-8ceb-be6a812b1a7a`

I’ll turn this into a reproducible study protocol: which images to query, which transformations to apply, which black-box visualizations to produce, and how to compare ResNet and ViT fairly. I’ll also account for the possibility that the supplied models were trained on an unknown split.

---

## 6. Assistant | 2026-11-05T14:55:09.367Z

Message ID: `f2d3e314-9a28-4a6e-8e62-f593258f3d8a`

I would structure this as a **controlled experimental investigation of ResNet and ViT behavior**, rather than a conventional model-evaluation project.

Because you have access to all eight output probabilities, you can do considerably more than examine correct and incorrect predictions. You can experimentally probe how each model's decision changes, identify regions that influence its predictions, and investigate whether the architectures exhibit systematically different sensitivities.

# Proposed study: Black-box behavioral analysis of ResNet and ViT on BloodMNIST

## 1. Research questions

I recommend four primary research questions, each with a corresponding experiment.

| Research question | Experiment | Main visualization |
|---|---|---|
| **RQ1:** Under which circumstances do ResNet and ViT disagree? | Disagreement analysis | Image galleries and class-pair heatmaps |
| **RQ2:** How do the models respond to controlled visual changes? | Perturbation analysis | Robustness curves and prediction transition grids |
| **RQ3:** Which regions of the image influence their predictions? | Occlusion sensitivity | Spatial importance heatmaps |
| **RQ4:** Do the models rely on different types of visual information? | Color, background and spatial interventions | Side-by-side counterfactual comparisons |

These questions form a coherent investigation: first identify interesting behavior, then examine its stability and possible causes.

## 2. Dataset and experimental setup

The official BloodMNIST dataset provides the following split. <Cite refs={["turn124450search0","turn200045search0"]}/>

<grid columns={3} gap={2}>
  <box border radius="lg" padding={3} gap={1}>
    <text color="secondary" size="xs">Training</text>
    <title size="xl" color="default" tabularNums>11,959</title>
  </box>
  <box border radius="lg" padding={3} gap={1}>
    <text color="secondary" size="xs">Validation</text>
    <title size="xl" color="default" tabularNums>1,712</title>
  </box>
  <box border radius="lg" padding={3} gap={1}>
    <text color="secondary" size="xs">Test</text>
    <title size="xl" color="default" tabularNums>3,421</title>
  </box>
</grid>

The eight classes are basophil, eosinophil, erythroblast, immature granulocytes, lymphocyte, monocyte, neutrophil and platelet.

I propose using three datasets for different purposes.

| Dataset | Size | Purpose |
|---|---:|---|
| Baseline dataset | All 3,421 official test images | Characterize model predictions and disagreements |
| Perturbation dataset | 320 images, 40 per class | Controlled transformation experiments |
| Explanation dataset | 48 images, approximately 6 per class | Detailed occlusion and counterfactual analysis |

The 320-image subset should be selected with a fixed random seed, independently of model predictions. The 48-image explanation set can be deliberately chosen to represent different behaviors, but the selection criteria must be documented.

If the models' original training split is unknown, the official test set is still useful for investigating black-box behavior, but it cannot automatically be regarded as unseen data. I would explicitly state this limitation.

### Before running any experiments

Verify that:

- Both models use the same class-label mapping.
- Each model receives the intended input resolution and preprocessing.
- Transformations are applied to the original RGB image before model-specific preprocessing.
- The models run deterministically in evaluation mode, or any output variability is recorded.
- Logits are converted into class probabilities using softmax.

These controls are important. Otherwise, apparent ResNet–ViT differences could result from incompatible preprocessing.

---

# Experiment 1 — Model disagreement atlas

<badge color="success">Highest priority</badge>

**Objective:** Discover which images produce different decisions and investigate whether those disagreements have common visual characteristics.

## Procedure

Run both models on all 3,421 official test images. For each image, store the full eight-class probability vector from both models.

Divide the images into four groups: both correct, only ResNet correct, only ViT correct, and both incorrect.

Also identify images where both models predict the same class but have substantially different probability distributions.

### Visualization 1A: Disagreement galleries

<box border radius="lg" padding={3} gap={2}>
  <text weight="medium" size="sm">Proposed gallery structure</text>
  <grid columns={2} gap={3}>
    {#each [{name:"ResNet correct / ViT wrong",color:"default"},{name:"ViT correct / ResNet wrong",color:"default"},{name:"Both wrong",color:"default"},{name:"Same label / different uncertainty",color:"default"}] as item}
      <grid-item>
        <box background="surface-secondary" radius="md" padding={3} gap={2}>
          <text size="xs" weight="medium">{item.name}</text>
          <row justify="center" gap={2}>
            {#each [0,1,2] as j}
              <box background="surface-tertiary" radius="sm" width="58px" height="58px" align="center" justify="center">
                <icon name="image" color="tertiary" size="lg"/>
              </box>
            {/each}
          </row>
          <caption>Each image shows true label, both predictions and probabilities.</caption>
        </box>
      </grid-item>
    {/each}
  </grid>
  <caption>Illustrative layout; actual BloodMNIST images and predictions would replace the placeholders.</caption>
</box>

For each gallery, show representative examples selected using predefined criteria rather than just visually striking cases.

### Visualization 1B: Disagreement matrix

Create an 8 × 8 heatmap:

- Rows: ResNet prediction.
- Columns: ViT prediction.
- Cell value: number or proportion of images with that prediction pair.

The off-diagonal cells reveal systematic disagreements, such as one model choosing immature granulocyte while the other chooses neutrophil.

These pairs provide candidates for more detailed experiments.

### Visualization 1C: Probability comparison

For the same images, visualize the full probability distributions as adjacent horizontal bar charts.

This distinguishes:

- Models that confidently disagree.
- Models that disagree only marginally.
- Models that produce the same class but assign very different probabilities to alternatives.

**Expected insight:** You can establish whether disagreement is concentrated in particular classes, visually atypical cells, or uncertain cases.

---

# Experiment 2 — Controlled perturbation analysis

<badge color="success">Highest priority</badge>

This is potentially the strongest experiment for a black-box comparison.

**Objective:** Determine how stable each model's decision is when the same image undergoes controlled changes.

## Transformations

Use the 320-image balanced subset.

| Transformation | Proposed parameter values | What it investigates |
|---|---|---|
| Rotation | −20°, −10°, −5°, +5°, +10°, +20° | Orientation sensitivity |
| Horizontal translation | −3, −2, −1, +1, +2, +3 pixels | Position sensitivity |
| Brightness | ×0.8, ×0.9, ×1.1, ×1.2 | Illumination sensitivity |
| Gaussian blur | σ = 0.3, 0.6, 1.0, 1.5 pixels | Fine-detail sensitivity |
| Gaussian noise | σ = 0.01, 0.025, 0.05, 0.1 on [0,1] RGB | Noise sensitivity |
| Color channel scaling | ±10% for selected RGB channels | Color and staining dependence |

These are starting parameter values for 28 × 28 images, not guaranteed label-preserving interventions. Conduct a small visual pilot first and adjust levels that destroy the cell's recognizable morphology.

Use the same transformed images for both models. For stochastic transformations, generate three fixed random realizations per image and severity level.

## Visualization 2A: Prediction stability curves

For each original image \(x\), define its baseline predicted class for model \(m\):

\[
c_m(x)=\arg\max_k p_m(k\mid x).
\]

For a transformation \(T_s\) of severity \(s\), examine:

\[
p_m(c_m(x)\mid T_s(x)).
\]

This measures how much probability the model continues to assign to its original decision.

Alongside this, plot the fraction of images whose predicted label changes:

\[
F_m(s)=\frac{1}{N}\sum_{i=1}^{N}
\mathbb{1}\left[
c_m(T_s(x_i))\ne c_m(x_i)
\right].
\]

<Chart content={{"chartType":"line","meta":{"footer":"Hypothetical results illustrating the proposed plot."},"xKey":"rotation","series":[{"dataKey":"resnet","label":"ResNet flip rate","valueSuffix":"%"},{"dataKey":"vit","label":"ViT flip rate","valueSuffix":"%"}],"yAxisMin":0,"yAxisMax":100,"data":[{"rotation":"0°","resnet":0,"vit":0},{"rotation":"5°","resnet":6,"vit":10},{"rotation":"10°","resnet":13,"vit":22},{"rotation":"15°","resnet":23,"vit":38},{"rotation":"20°","resnet":35,"vit":53}]}}/>

The graph might reveal that one architecture is more sensitive to rotations, although the actual direction and magnitude of any difference must be measured.

An important distinction: **prediction stability is not the same as correctness**. A model that remains consistently wrong is stable but not necessarily better.

I would therefore also measure correct-label retention on examples both models initially classify correctly.

## Visualization 2B: Behavioral fingerprints

Create a heatmap with one row per class and one column per transformation. Show the change in prediction stability for each model, or directly show ViT minus ResNet.

This helps answer more precise questions, such as whether one model is especially sensitive to blur for particular blood-cell classes.

## Visualization 2C: Prediction transition grids

For selected examples, arrange the original image and a sequence of modified images side by side. Under each, display the predicted label and its probability.

This is a particularly clear way to communicate abrupt decision changes without relying on numerical summaries.

---

# Experiment 3 — Spatial importance through occlusion

**Objective:** Investigate which image regions affect each model's decision.

This is compatible with the black-box constraint because it requires only input modifications and output probabilities.

## Procedure

For 28 × 28 images:

1. Record the original probability vector.
2. Cover a 4 × 4-pixel region with a locally blurred version of the image.
3. Query both models.
4. Measure the change in probability assigned to the original predicted class.
5. Move the occlusion window by two pixels and repeat.

This produces a 13 × 13 grid of occlusion positions, or 169 queries per image per model.

With 48 images and two models, the experiment requires approximately 16,224 model evaluations.

For image \(x\) and occluded version \(x^{(r)}\), define:

\[
I_m(r)=p_m(c\mid x)-p_m(c\mid x^{(r)}),
\]

where \(c\) is a fixed target class, typically the original predicted class.

Positive values indicate that covering the region reduces the score for that class. Negative values mean covering the region increases the score.

### Visualization 3: Side-by-side sensitivity maps

<box border radius="lg" padding={3} gap={2}>
  <grid columns={3} gap={2}>
    {#each ["Original image","ResNet occlusion map","ViT occlusion map"] as item}
      <grid-item>
        <box background="surface-secondary" aspectRatio="1" radius="md" justify="center" align="center">
          <icon name="scan" size="2xl" color="tertiary"/>
        </box>
        <caption textAlign="center">{item}</caption>
      </grid-item>
    {/each}
  </grid>
  <caption>Use matching color scales when comparing the two sensitivity maps. Actual image content would replace these placeholders.</caption>
</box>

To make the comparison scientifically stronger, I would calculate separate maps for the true class and, on disagreement examples, for each model's preferred class.

That prevents a misleading comparison in which the two models' maps explain different class predictions.

An optional extension is <Entity category="scientific_concept" value="RISE" disambig="Randomized Input Sampling for Explanation of Black-box Models"/>, a published black-box explanation technique that estimates pixel importance by querying randomly masked images. <Cite refs={["turn200045academia43"]}/>

**Important limitation:** Occlusion maps reveal sensitivity to artificial interventions. They do not directly prove that the model recognizes a nucleus, cytoplasm, or other biological feature. Different occlusion methods can also produce different maps.

---

# Experiment 4 — Color and background dependence

**Objective:** Test whether ResNet and ViT react differently to changes in color information or surrounding image regions.

This experiment should use the same 48-image explanation set.

I would separate it into two parts.

### 4A. Color dependence

Compare the original image against:

- Grayscale conversion.
- Reduced saturation.
- Increased saturation.
- Small red/blue channel changes.
- Controlled brightness changes.

Create a matrix in which each row is an image and each column is a transformation. Display the change in predicted class or probability for each model.

A particularly useful outcome would be to find images where one model changes class after a mild stain-color modification, while the other does not.

However, grayscale conversion and strong saturation changes may remove diagnostically relevant information. They should be interpreted as feature-ablation tests, not necessarily realistic alternative microscope images.

### 4B. Cell versus background

For a manually checked subset, create approximate masks separating the central cell from the surrounding region.

Compare the models on the original image, an image with its background modified, and an image with the cell region modified.

The interpretation must account for the area and intensity of the change. Modifying a small background area and replacing an entire cell are not comparable interventions.

To reduce this issue, use matched modifications where possible and include controls with similar altered pixel areas.

This allows you to investigate whether the models are more responsive to cell-centered content or peripheral/background information.

---

# Experiment 5 — Counterfactual decision boundaries

This is the optional experiment I would add if you have time.

Choose images that show particularly interesting behavior in Experiments 1–4.

For each image, search for the smallest change along a specified transformation axis that causes a class switch.

For example:

- What is the smallest translation causing ResNet's prediction to change?
- Does the ViT require a smaller or larger translation?
- At what rotation does the predicted class switch?
- Does the prediction switch back after further rotation?

Use a coarse-to-fine grid search, rather than assuming a single monotonic decision boundary.

A useful visualization consists of the original image, the minimally changed image causing a switch, and the two models' prediction probabilities.

This is a powerful qualitative result because it shows exactly how a model's behavior changes under a controlled intervention.

The counterfactual remains specific to the transformation family used. The smallest rotation causing a switch is not necessarily the smallest possible perturbation in any mathematical sense.

---

## 3. Quantitative analysis supporting the visualizations

Although your assignment should not simply report performance metrics, you still need numerical evidence to support behavioral conclusions.

I would use the following measurements.

| Measurement | Interpretation |
|---|---|
| Prediction flip rate | How often transformations change a model's original decision |
| Probability change | How strongly an intervention changes support for a class |
| Jensen–Shannon divergence | How much the full eight-class output distribution changes |
| Class-transition frequency | Which class substitutions particular transformations induce |
| Perturbation threshold | Smallest tested transformation that causes a prediction switch |
| Spatial sensitivity concentration | How localized the effects of occlusion are |

For two output distributions \(p\) and \(q\), the Jensen–Shannon divergence is useful because it examines all eight probabilities rather than only the winning class:

\[
JS(p,q)=\frac12 KL(p\|m)+\frac12 KL(q\|m),
\qquad m=\frac12(p+q).
\]

For example, a transformation might barely change the predicted class, but substantially redistribute probability among the seven alternatives. A label-only robustness analysis would miss that.

Because model confidence can be differently calibrated, I would not interpret a higher probability as automatically indicating a better model. Class changes and within-model probability shifts are generally more defensible primary measures.

For statistical comparisons, use **paired analysis**: compare the two models on exactly the same original images and transformations. Estimate uncertainty with bootstrap confidence intervals resampling original images, not individual augmented images. Report class-specific results as well as aggregate results.

## 4. Suggested execution order

<box gap={3}>
  <row align="start" gap={3}>
    <box background="surface-secondary" radius="full" size="40px" align="center" justify="center">
      <icon name="check-circle" size="lg"/>
    </box>
    <box flex="1" gap={1}>
      **Stage 1 — Establish reliable inputs and outputs**

      Verify class ordering, preprocessing and output probabilities. Query the complete official test set. Save one row per image containing true class, both predictions and all 16 probabilities.
    </box>
  </row>
  <divider color="subtle"/>
  <row align="start" gap={3}>
    <box background="surface-secondary" radius="full" size="40px" align="center" justify="center">
      <icon name="images" size="lg"/>
    </box>
    <box flex="1" gap={1}>
      **Stage 2 — Find and categorize interesting cases**

      Generate disagreement galleries, class-pair matrices and probability comparisons. Select examples for deeper investigation according to documented criteria.
    </box>
  </row>
  <divider color="subtle"/>
  <row align="start" gap={3}>
    <box background="surface-secondary" radius="full" size="40px" align="center" justify="center">
      <icon name="sliders-horizontal" size="lg"/>
    </box>
    <box flex="1" gap={1}>
      **Stage 3 — Probe model behavior systematically**

      Run the controlled transformations on the fixed 320-image subset. Produce paired stability curves, probability-change plots and behavioral fingerprints.
    </box>
  </row>
  <divider color="subtle"/>
  <row align="start" gap={3}>
    <box background="surface-secondary" radius="full" size="40px" align="center" justify="center">
      <icon name="scan-eye" size="lg"/>
    </box>
    <box flex="1" gap={1}>
      **Stage 4 — Investigate possible explanations**

      Run occlusion and color/background interventions on the targeted subset. Add counterfactual examples where they clarify particularly interesting behavioral differences.
    </box>
  </row>
</box>

A useful implementation is to build a single model-query wrapper and store every request and response. At minimum, preserve image ID, dataset split, original class, transformation type and parameters, random seed, model name, and the complete output probability vector. This makes the plots reproducible and allows you to generate new visualizations without querying the models again.

## 5. What the finished report could contain

I would organize the report around six figures:

1. **Disagreement atlas:** representative images grouped by model behavior.
2. **Class disagreement matrix:** systematic differences in class assignments.
3. **Perturbation fingerprints:** transformation sensitivity broken down by class.
4. **Prediction transition grids:** individual examples of changing decisions.
5. **Occlusion maps:** side-by-side spatial sensitivity for selected images.
6. **Counterfactual comparisons:** examples of small changes causing different class decisions.

Each figure should answer a concrete question. For example, instead of writing that ResNet has a 12% flip rate and ViT has a 9% flip rate under a particular transformation, explain which cell classes contribute to the difference, whether flips occur at mild or severe perturbations, and what the transition examples look like.

## 6. What would count as a meaningful conclusion?

Here are examples of the kinds of claims your experiments could support:

- *The models agree on most standard images but disagree disproportionately within a particular pair of cell classes.*
- *One model exhibits larger changes in its output distribution under small translations, despite often retaining its original predicted class.*
- *For a specific subset of images, occluding central regions changes the class probability more strongly for one model than for the other.*
- *Color transformations produce greater changes than geometric transformations for certain cell types.*
- *An architecture can be more stable overall yet less stable for specific classes or transformations.*

Conversely, you should avoid claiming that ViT uses global context or ResNet uses local texture simply because of their architectural names. These can serve as hypotheses, but your observations must support the actual conclusions.

## My recommended scope

If your group has limited time, I would make **Experiments 1, 2 and 3 mandatory**, perform a smaller color/background study, and treat counterfactual analysis as an optional extension.

That provides a strong progression:

**Where do the models disagree? → How do their decisions change? → Which parts of the input influence those decisions?**

It also keeps the project firmly within the black-box restriction: no weights, intermediate features, gradients or attention matrices are required.

The one remaining detail I would verify before implementation is the actual input resolution accepted by your supplied models. BloodMNIST comes in 28, 64, 128 and 224-pixel versions, and ViTs in particular may involve substantial image resizing. That affects the appropriate perturbation scales and the interpretation of spatial sensitivity maps. <Cite refs={["turn200045search0","turn124450view1"]}/>

---

## 7. User | 2026-11-08T15:03:30.172Z

Message ID: `1494ff90-ae48-46cd-b772-0aecacbfa544`

analyze the resutls

---

## 8. Assistant | 2026-11-08T15:03:37.481Z

Message ID: `7d22d8fa-0ba5-4cfe-a618-88a2734bde4b`

I’ll inspect the notebook’s saved outputs and experimental code, then assess what the ResNet–ViT comparisons actually show, how reliable the conclusions are, and whether any methodological issues affect the results.

---

## 9. Assistant | 2026-11-08T15:04:26.271Z

Message ID: `20ac29c8-72cb-4270-9c00-ab14cdb1b976`

# BloodMNIST — Analysis of Experiments 1–5

The notebook contains a substantial black-box comparison of ResNet and ViT. The central finding is that **the tested ViT is generally more stable under controlled input changes and makes fewer classification errors than the tested ResNet**. However, the results also contain important exceptions and methodological limitations.

## 1. Overall model comparison

<box gap={2}>
  <grid columns={2} gap={3}>
    <box border radius="lg" padding={3} gap={1}>
      <text color="secondary" weight="medium" size="xs">ResNet · test accuracy</text>
      <title size="2xl" color="default" tabularNums>95.79%</title>
      <caption>144 incorrect predictions</caption>
    </box>
    <box border radius="lg" padding={3} gap={1}>
      <text color="secondary" weight="medium" size="xs">ViT · test accuracy</text>
      <title size="2xl" color="default" tabularNums>96.99%</title>
      <caption>103 incorrect predictions</caption>
    </box>
  </grid>
  <text color="secondary" size="xs">3,421 images in the official BloodMNIST test split; these are the notebook's recorded checkpoint results.</text>
</box>

ViT has a **1.20-percentage-point advantage**, but the disagreement structure is more informative.

<Chart content={{"chartType":"bar","meta":{"footer":"Counts from Experiment 1; categories are mutually exclusive."},"xKey":"outcome","series":[{"dataKey":"images","label":"Images"}],"yAxisMin":0,"data":[{"outcome":"Both correct","images":3224},{"outcome":"Only ViT correct","images":94},{"outcome":"Only ResNet correct","images":53},{"outcome":"Both wrong","images":50}]}}/>

Two important observations follow:

- ViT correctly classifies 94 images that ResNet gets wrong, whereas ResNet correctly classifies 53 images that ViT gets wrong. **Neither model completely dominates the other.**
- Both models misclassify the same 50 images. These shared failures deserve particular attention because two different architectures are reaching incorrect decisions on the same inputs.

This is a stronger starting point for your investigation than simply reporting their accuracy difference.

## 2. Experiment 2 — Perturbations reveal the largest behavioral differences

This is arguably the strongest part of the study because it probes how the models react to controlled changes instead of merely measuring their original predictions.

The balanced experiment contains 320 images.

| Intervention | Result | Interpretation |
|---|---|---|
| Brightness reduction to 80% | ResNet has 228 correct-to-wrong changes, versus only 1 wrong-to-correct change | A particularly severe vulnerability for ResNet |
| Red-channel scaling | ResNet suffers large probability decreases and frequent class switches | Strong dependence on the tested RGB appearance changes |
| Translation and rotation | ViT generally preserves predictions better | Greater geometric stability within the tested range |
| Gaussian noise | ResNet's response deteriorates substantially faster | Stronger sensitivity to injected pixel noise |
| Strong Gaussian blur (σ = 1.5) | ViT has 157 correct-to-wrong changes; ResNet has 143 | An important exception: ViT is not better under every transformation |

The blur result is particularly valuable for the report. It prevents the conclusion from becoming simply "ViT is more robust."

**The more defensible interpretation is that the two models have different robustness profiles.** ViT is especially stable under several appearance and geometric transformations, but severe blur exposes a vulnerability in both models and can affect ViT more strongly.

### A striking individual example: image #194

<box border radius="lg" padding={3} gap={2}>
  <text weight="medium">True class: Neutrophil</text>
  <grid columns={2} gap={3}>
    <grid-item>
      <AsyncImage query="BloodMNIST dataset neutrophil stained cell microscopy 28x28 example" aspectRatio="1" maxWidth="180px"/>
      <caption>Illustrative neutrophil reference, not notebook sample #194</caption>
    </grid-item>
    <grid-item>
      <box background="surface-secondary" radius="md" padding={3} gap={1}>
        <text weight="medium" size="sm">Notebook's measured intervention</text>
        Red channel × 0.95
        <divider color="subtle"/>
        <text size="sm">ResNet: Neutrophil → Monocyte</text>
        <text size="sm">ViT: Neutrophil → Neutrophil</text>
      </box>
    </grid-item>
  </grid>
  <table>
    <table-row><table-cell>**Probability of neutrophil**</table-cell><table-cell align="end">Original</table-cell><table-cell align="end">Modified</table-cell></table-row>
    <table-row><table-cell>ResNet</table-cell><table-cell align="end">99.93%</table-cell><table-cell align="end">0.02%</table-cell></table-row>
    <table-row><table-cell>ViT</table-cell><table-cell align="end">99.97%</table-cell><table-cell align="end">≈99.96%</table-cell></table-row>
  </table>
</box>

This is a dramatic response to a relatively mild channel intervention. It is evidence of substantial local sensitivity in the ResNet checkpoint, not proof that the model is generally using an invalid color shortcut.

## 3. Experiment 4A — The controlled color comparison is particularly convincing

The 48-image explanation set is deliberately enriched for disagreements, so its overall error rates cannot be treated as representative of the complete dataset.

But the notebook includes a better control: **30 images that both models initially classify correctly**.

<grid columns={2} gap={3}>
  <box border radius="lg" padding={3} gap={1}>
    <text color="secondary" size="xs">ResNet · mild color interventions</text>
    <title size="xl" tabularNums>35 / 300</title>
    <text color="secondary" size="sm">11.7% class switches</text>
    <box background="surface-tertiary" height="7px" radius="full" clip>
      <box background="warning-solid" height="100%" width="11.67%" radius="full"/>
    </box>
  </box>
  <box border radius="lg" padding={3} gap={1}>
    <text color="secondary" size="xs">ViT · mild color interventions</text>
    <title size="xl" tabularNums>0 / 300</title>
    <text color="secondary" size="sm">0% class switches</text>
    <box background="surface-tertiary" height="7px" radius="full"/>
  </box>
</grid>

The 300 observations are 10 interventions applied to each of 30 images, not 300 independent images. Nevertheless, this is compelling descriptive evidence that the tested ResNet has greater sensitivity to those color changes even when its initial correctness is controlled.

The stronger interventions also distinguish the models:

- Grayscale: ResNet changes labels on 43/48 images; ViT on 22/48.
- Saturation × 0.5: ResNet changes labels on 37/48; ViT on 7/48.

These results support a conclusion of greater color sensitivity, but not that color is irrelevant to blood-cell classification.

## 4. Experiment 3 — Occlusion maps: meaningful, but harder to interpret

The occlusion experiment uses 48 selected images and targets the same true class for both models, which makes the comparison more meaningful.

The notebook reports the following mean absolute changes in true-class probability under occlusion:

| Initial classification | Images | ResNet | ViT |
|---|---:|---:|---:|
| Both initially correct | 30 | 0.0090 | 0.0069 |
| At least one initially incorrect | 18 | 0.0591 | 0.0629 |

The initial correctness of the image has a much larger association with the occlusion response than the difference between the two models.

There are two possible reasons. Difficult images may genuinely be more sensitive to the removal of visual information. But probabilities close to 0 or 1 can also make some changes appear small, particularly when examining probability differences.

The spatial rank correlation between the models' maps is relatively low:

- Initially both correct: mean Spearman correlation ≈ 0.11.
- At least one wrong: mean ≈ 0.25.

This suggests that the two models often respond differently to occlusion locations. However, maps with almost no variation make spatial correlations difficult to interpret.

**My assessment:** The occlusion experiment supports the existence of different spatial sensitivity patterns, but the current results do not establish that ResNet focuses on nuclei while ViT focuses on entire cells, or vice versa.

If you have logits, I would also generate occlusion maps using changes in the true-class logit margin. This would reduce dependence on saturated softmax probabilities.

## 5. Experiment 4B — Central versus peripheral information

This experiment is promising because it attempts to control the magnitude of the intervention.

The notebook checks that central and peripheral interventions have equal pixel budgets and equal aggregate RGB change within the corresponding matched comparisons.

For the stronger matched intervention (±16/255 RGB), the findings are:

| Region | ResNet mean absolute response | ViT mean absolute response |
|---|---:|---:|
| Central | 0.1714 | 0.0794 |
| Peripheral | 0.0439 | 0.0351 |

Both models exhibit larger average responses when central pixels are modified.

However, **this is not as strong as it first appears**.

Only 16 images were investigated. In ViT's central-region response, three images account for approximately 78% of the total absolute response. Its median central response is just 0.0006, compared with a mean of 0.0794.

This indicates considerable heterogeneity: some images are highly sensitive, while many barely change.

Additionally, the central/peripheral masks are approximate geometric regions reviewed by a coding assistant, not expert biological segmentations. Peripheral regions can contain other cells.

I would phrase the finding as:

> Under matched pixel-change interventions, both models showed greater average sensitivity in approximate central-cell regions than in peripheral regions. However, the response was highly image-dependent, particularly for ViT, and does not establish reliance on specific anatomical structures.

That is a defensible, interesting result.

## 6. Experiment 5 — Counterfactuals show genuinely interesting behavior

This experiment is particularly valuable for demonstrating that a model's decision boundary is not necessarily a smooth, one-directional threshold.

The notebook contains eight deliberately selected examples, with 137 observed class transitions and 57 returns to the original predicted class along the explored transformation paths.

### Example #2878: ResNet repeatedly switches its prediction

The true class is monocyte.

| Rotation | ResNet prediction | ViT prediction |
|---|---|---|
| 0° | Monocyte | Monocyte |
| +5.000° | Monocyte | Monocyte |
| +5.025° | Immature granulocytes | Monocyte |
| +5.050° | Monocyte | Monocyte |
| +5.075° | Immature granulocytes | Monocyte |

This is an especially compelling visualization because the ResNet prediction changes repeatedly over a very narrow interval.

The notebook also reports that repeated evaluations of tested transition endpoints reproduced their predictions, reducing concern that these particular switches were caused by nondeterministic inference.

But there is an important nuance: the rotated images are generated using interpolation and integer pixel rounding. At approximately 5°, the transformation has already changed more than 770 of the 784 pixel positions relative to the original image.

Consequently, the 0.025° difference between neighboring rotations is small, but those images are not nearly identical to the unrotated original in pixel space.

The finding is best described as **non-monotonic decision behavior under a particular rasterized rotation procedure**.

### Example #809: An exception favoring ResNet

This image illustrates why it would be wrong to conclude that ViT is always more robust.

For horizontal translation, ViT changes its prediction at −0.1 pixels, while ResNet's nearest observed switch is at −0.85 pixels.

Crucially, ResNet's original prediction was incorrect, and its later switch corrected the classification. ViT was initially correct.

This demonstrates two things: ViT can have a closer observed decision switch, and changing a model's prediction can actually improve correctness.

I would absolutely keep both #2878 and #809 in your presentation. Together, they provide a nuanced picture that an average robustness curve cannot convey.

## 7. Confidence analysis — an important additional discovery

The notebook also reveals that both models sometimes make extremely confident errors.

| Metric | ResNet | ViT |
|---|---:|---:|
| Incorrect test predictions | 144 | 103 |
| Incorrect predictions with confidence ≥99% | 47 | 20 |
| Mean confidence on incorrect predictions | 87.35% | 82.57% |
| 10-bin expected calibration error | 0.0302 | 0.0167 |

An additional result is particularly interesting: **80 test images receive the same top-class prediction from both models but have Jensen–Shannon divergence of at least 0.1 bits between their full probability distributions.**

For example, image #1516 is classified correctly as eosinophil by both models, but ResNet assigns approximately 99.93% confidence while ViT assigns only 43.69%.

This shows that *prediction agreement does not necessarily mean behavioral agreement*. The models can give the same answer while having very different distributions over alternatives.

The notebook's calibration analysis favors ViT, but the expected calibration error is only a descriptive diagnostic using ten bins. Neither model's raw confidence should be interpreted as a reliable clinical probability without additional validation.

---

## 8. The most important limitations

The notebook already acknowledges several limitations. I would prioritize them in the report as follows.

| Priority | Issue | Why it matters |
|---|---|---|
| High | **Different preprocessing and resolutions** | ResNet receives 28 × 28 images; ViT receives upscaled 224 × 224 images. Architecture and preprocessing effects are confounded. |
| High | **Unknown training provenance** | The official test split may not be guaranteed unseen by the supplied models. |
| High | **Selected explanation images** | E3/E4 contain 48 disagreement-enriched images; E4B only 16; E5 only 8. Results are not representative population estimates. |
| Medium | **Transformation realism** | Some transformations remove biologically relevant information or introduce interpolation artifacts. |
| Medium | **Probability saturation** | Near-zero changes in probability do not necessarily imply little model sensitivity. |
| Medium | **Repeated observations** | Multiple transformations of one original image are correlated and must not be treated as independent samples. |

The resolution issue is especially important. The notebook's earlier ResNet prediction exports include a ResNet18 variant trained for 224 × 224 input that achieves 96.61% test accuracy, rather than the selected 28 × 28 ResNet's 95.79%.

This doesn't invalidate the experiments, but it illustrates how much the checkpoint configuration matters. The 224 × 224 ViT input is upscaled from low-resolution source images; upscaling does not recover genuinely new biological detail.

The correct claim is therefore about **these two supplied checkpoints**, not a universal distinction between convolutional networks and transformers.

## 9. What I would improve before submitting

The experiments already cover enough distinct black-box behaviors. I would prioritize strengthening the interpretation instead of adding more experimental families.

<box gap={3}>
  <row align="start" gap={3}>
    <box background="surface-secondary" radius="lg" size="42px" align="center" justify="center">
      <icon name="chart-no-axes-column" size="lg"/>
    </box>
    <box flex="1" gap={1}>
      **First: strengthen the stability analysis with uncertainty estimates.**

      For the 320-image experiment, calculate paired ViT-minus-ResNet differences and bootstrap confidence intervals by resampling original images. Also show how many distinct images experience at least one flip, especially for the 35-versus-zero mild-color result. This establishes whether a few particularly sensitive cells drive the observations.
    </box>
  </row>
  <divider color="subtle"/>
  <row align="start" gap={3}>
    <box background="surface-secondary" radius="lg" size="42px" align="center" justify="center">
      <icon name="scan-eye" size="lg"/>
    </box>
    <box flex="1" gap={1}>
      **Second: improve the interpretation of spatial maps.**

      Add logit-margin sensitivity if possible, retain the shared true-class target and show original probabilities next to the maps. Present both initially-correct cases and disagreement cases rather than only the most dramatic heatmaps.
    </box>
  </row>
  <divider color="subtle"/>
  <row align="start" gap={3}>
    <box background="surface-secondary" radius="lg" size="42px" align="center" justify="center">
      <icon name="images" size="lg"/>
    </box>
    <box flex="1" gap={1}>
      **Third: make the conclusions image-centered.**

      Focus on #194 for color sensitivity, #2878 for non-monotonic decisions, #809 for an exception to ViT superiority, and a few shared high-confidence mistakes. These are more explanatory than presenting every saved plot.
    </box>
  </row>
</box>

## 10. Overall scientific assessment

<box gap={2}>
  <row align="center" justify="between">
    **Research question coverage**
    <badge color="success">Strong</badge>
  </row>
  <text color="secondary" size="sm">The five experiments explore disagreement, robustness, spatial sensitivity, color dependence and decision changes without inspecting model internals.</text>
  <divider color="subtle"/>
  <row align="center" justify="between">
    **Evidence for checkpoint differences**
    <badge color="success">Strong</badge>
  </row>
  <text color="secondary" size="sm">The perturbation and controlled mild-color experiments reveal pronounced differences on identical input images.</text>
  <divider color="subtle"/>
  <row align="center" justify="between">
    **Evidence for anatomical feature reliance**
    <badge>Limited</badge>
  </row>
  <text color="secondary" size="sm">Occlusion and approximate regional interventions show sensitivity, but not which biological structures the models recognize.</text>
  <divider color="subtle"/>
  <row align="center" justify="between">
    **Generalization to CNNs versus ViTs**
    <badge>Not established</badge>
  </row>
  <text color="secondary" size="sm">The models differ in checkpoint provenance, preprocessing and input resolution, so architecture alone cannot explain the results.</text>
</box>

### Suggested central conclusion for the report

The tested ViT generally preserves its predictions under controlled color, brightness, noise and geometric transformations more consistently than the tested ResNet. The difference persists when examining images both models initially classify correctly, demonstrating that it cannot be explained solely by the ResNet's higher baseline error rate. However, severe blur, individual counterfactual examples and spatial sensitivity analyses reveal that neither model is uniformly robust. The findings therefore characterize distinct, image-dependent behavioral profiles rather than establishing general architectural superiority.

**My assessment:** The most scientifically valuable result isn't the ViT's 1.2-point accuracy advantage. It's that the ResNet can move from an almost certain correct prediction to an almost certain different class under a mild color intervention, while ViT remains stable — yet the ViT has its own vulnerabilities. Combined with the non-monotonic counterfactuals, that provides a genuine behavioral investigation rather than another classification benchmark.

*Review scope: I inspected the notebook's code, stored tables and rendered figures. I did not rerun the underlying model inference because the notebook references external result files that were not included in this upload.*

---

## 10. User | 2026-11-08T15:12:02.940Z

Message ID: `d22d4a6a-f6cf-49d3-9d1f-142183d3eaf8`

Evidence for anatomical feature reliance
Limited

Occlusion and approximate regional interventions show sensitivity, but not which biological structures the models recognize.

Generalization to CNNs versus ViTs
Not established

The models differ in checkpoint provenance, preprocessing and input resolution, so architecture alone cannot explain the results.

can you suggest experiments for this as well

---

## 11. Assistant | 2026-11-08T15:12:20.121Z

Message ID: `2b51bfc7-5fd6-48fd-806b-8733c3a8ba86`

I’ll design follow-up experiments that address those two limitations directly: biologically meaningful feature interventions, and a controlled comparison that separates architecture from resolution and training differences. I’ll keep the proposals compatible with your black-box access.

---

## 12. Assistant | 2026-11-08T15:13:34.222Z

Message ID: `77dd3566-29bd-49bc-b02b-8cf5c3b75561`

Yes. I would add **two new experimental groups (Experiments 6 and 7)** to your BloodMNIST investigation. They directly address the two limitations identified in your current results.

The important distinction is that we can substantially strengthen the evidence for anatomical feature reliance using black-box experiments. Establishing that the differences are *caused by architecture*, rather than training or preprocessing, is harder and requires additional controls.

## Experiment 6 — Does the model use biologically meaningful features?

Your existing Experiment 4B compares approximate central and peripheral regions. It shows that central changes often affect predictions more, but cannot tell us whether the models rely on nuclei, cytoplasm, granules or cell boundaries.

I would extend this into a **morphology-aware intervention experiment**.

### 6A. Anatomical region ablation

Instead of dividing the image into center and periphery, identify meaningful cell structures:

<box gap={2}>
  <row align="start" gap={3}>
    <AsyncImage query="microscope stained peripheral blood smear neutrophil segmented purple nucleus pink cytoplasm close up" aspectRatio="1:1" maxWidth="150px"/>
    <box flex="1" gap={1}>
      **Nucleus**

      Test whether obscuring nuclear shape, lobes or chromatin affects classification. Nuclear morphology is particularly important for differentiating several leukocyte types.
    </box>
  </row>
  <divider color="subtle"/>
  <row align="start" gap={3}>
    <AsyncImage query="eosinophil blood smear cell large orange red cytoplasmic granules microscope" aspectRatio="1:1" maxWidth="150px"/>
    <box flex="1" gap={1}>
      **Cytoplasm and granules**

      Investigate sensitivity to cytoplasmic appearance and granulation. These features are highly relevant for identifying certain blood-cell types.
    </box>
  </row>
  <divider color="subtle"/>
  <row align="start" gap={3}>
    <AsyncImage query="lymphocyte stained peripheral blood smear microscope round purple nucleus blue cytoplasm isolated cell" aspectRatio="1:1" maxWidth="150px"/>
    <box flex="1" gap={1}>
      **Cell boundary and surrounding background**

      Test whether the models respond to cell shape and outline or to information outside the primary cell.
    </box>
  </row>
</box>

These categories are grounded in established blood-cell morphology, though they are not equally applicable to all eight classes. For example, platelets have no nucleus, and some granules obscure nuclear structure. <Cite refs={["turn440760search3","turn440760search37"]}/>

### How I would implement it

1. Select approximately 80–160 images, balanced across the eight classes.
2. Produce masks for the nucleus, cytoplasm, visible granules where distinguishable, cell boundary and background.
3. Validate the masks manually; do not rely solely on automatically generated ellipses.
4. Modify one structure at a time, using local blurring or texture replacement.
5. Query both models and record changes in all eight probabilities.

**Important improvement:** MedMNIST+ contains higher-resolution versions corresponding to the same sample indices. The original BloodMNIST images are derived from much larger source crops. This gives you an opportunity to annotate at 224 × 224 and transform the intervention consistently for each model. It does not recover details in the original 28 × 28 inputs, but it can support more precise mask annotation and a separate higher-resolution investigation. <Cite refs={["turn440760search1","turn440760search2"]}/>

### Make the interventions comparable

Simply removing the entire nucleus and comparing that to removing the background would be unfair because the areas and resulting changes differ.

Instead, use equal-area interventions inside each anatomical region, with matched perturbation magnitude and multiple randomly sampled positions.

I would measure changes in the true-class logit margin:

\[
M(x)=z_y(x)-\max_{k\ne y}z_k(x)
\]

\[
\Delta M_R=M(x)-M(T_R(x))
\]

where \(T_R\) modifies a specified anatomical region.

A positive \(\Delta M_R\) means the intervention reduced the model's preference for the true class relative to its strongest competitor.

### Main visualization

<box border radius="lg" padding={3} gap={2}>
  **Anatomical sensitivity comparison**

  <Chart content={{"chartType":"bar","meta":{"footer":"Hypothetical values illustrating the proposed visualization, not measured results."},"xKey":"region","series":[{"dataKey":"resnet","label":"ResNet"},{"dataKey":"vit","label":"ViT"}],"yAxisMin":0,"data":[{"region":"Nucleus","resnet":0.42,"vit":0.65},{"region":"Cytoplasm","resnet":0.55,"vit":0.31},{"region":"Granules","resnet":0.63,"vit":0.4},{"region":"Background","resnet":0.13,"vit":0.08}]}}/>
  <caption>Show the mean change in true-class logit margin for size-matched interventions, with confidence intervals and class-specific breakdowns. The chart above illustrates the intended format only.</caption>
</box>

A useful additional visualization is a gallery showing the original image, its biological masks, the modified image and both models' output distributions.

**What this could establish:** Whether the models are causally sensitive to interventions targeting recognizable cell structures, rather than merely different image coordinates.

It still would not establish that a model internally represents or understands those structures.

### 6B. Morphology versus color: a controlled factorial experiment

This would help test the explanation suggested by your earlier experiments: ResNet appears unusually sensitive to staining and color changes, while ViT is often more stable.

Create four conditions for each image:

<grid columns={2} gap={2}>
  {#each [{t:"Original",d:"Original shape and original colors"},{t:"Color changed",d:"Original morphology with altered colors"},{t:"Morphology changed",d:"Modified or partially obscured structure, with colors approximately preserved"},{t:"Both changed",d:"Apply both interventions together"}] as item}
    <grid-item>
      <box border radius="lg" padding={3} gap={1}>
        **{item.t}**
        <text color="secondary" size="sm">{item.d}</text>
      </box>
    </grid-item>
  {/each}
</grid>

The morphology intervention could locally blur nuclear boundaries or granules, while the color intervention could apply a controlled, mild stain-like shift. Keep intervention intensity calibrated and inspect whether the resulting images remain plausible.

Then investigate:

- Does ResNet respond more strongly to color than to morphology?
- Does ViT respond more strongly to structural changes?
- Do the two interventions interact, so their combination has a greater effect than either alone?
- Are the answers different for eosinophils, neutrophils and lymphocytes?

A two-factor experiment is especially useful because it can distinguish separate sensitivities from interactions.

I would also include equal-strength random perturbations in non-anatomical regions as negative controls.

### 6C. Explain the actual disagreements with measurable morphology

A complementary observational experiment would quantify visible features independently of either model:

| Feature | Potential observation |
|---|---|
| Nucleus-to-cell area ratio | Does disagreement increase for cells with particular ratios? |
| Nuclear lobulation | Are immature granulocytes and neutrophils confused more often at certain degrees of lobulation? |
| Granule appearance | Do staining differences change the models' output distributions? |
| Cell circularity | Are less regular cell shapes associated with disagreements? |
| Cell position | Do off-center cells exhibit greater spatial sensitivity? |

You could annotate these features on the higher-resolution images, then plot disagreement frequency or model sensitivity against the independently measured features.

This would reveal whether the models' behavioral differences correlate with recognizable biological characteristics.

It would still be observational evidence. The interventions in 6A and 6B provide the stronger tests of whether changing those characteristics affects model output.

---

## Experiment 7 — Separate architectural effects from resolution and preprocessing

This is the more difficult limitation.

Your notebook currently compares:

- ResNet receiving 28 × 28 images.
- ViT receiving 224 × 224 images produced by resizing the low-resolution input.

It also contains prediction exports for 12 ResNet variants, including larger-input models. That's a useful starting point.

But simply giving two models identically sized images does not isolate architecture. Their training data, initialization, optimization and augmentations may still differ.

I would approach this in three stages.

### 7A. Matched information-content experiment

<badge>Best next step with your existing models</badge>

Keep the supplied model weights fixed. Change only the image input pipeline.

Use corresponding 28 × 28 and 224 × 224 BloodMNIST+ images. The higher-resolution version retains information from the original source that is lost when the image is first reduced to 28 × 28. <Cite refs={["turn440760search1"]}/>

For the models that accept 224 × 224 inputs, compare:

<box border radius="lg" padding={3} gap={3}>
  <text weight="medium">Same blood cell, two different information paths</text>
  <grid columns={2} gap={3}>
    <grid-item>
      <box border radius="md" padding={3} gap={2} align="center">
        <badge>Low-information input</badge>
        <box background="surface-secondary" radius="sm" width="70px" height="70px" align="center" justify="center">
          <text weight="medium" size="sm">28 × 28</text>
        </box>
        <icon name="arrow-down" color="secondary"/>
        <text size="xs" textAlign="center">Upscale to 224 × 224</text>
        <box background="surface-secondary" width="100%" padding={2} radius="sm" align="center">
          **224 × 224 input**
        </box>
      </box>
    </grid-item>
    <grid-item>
      <box border radius="md" padding={3} gap={2} align="center">
        <badge>Higher-information input</badge>
        <box background="surface-secondary" radius="sm" width="70px" height="70px" align="center" justify="center">
          <text weight="medium" size="sm">224 × 224</text>
        </box>
        <icon name="arrow-down" color="secondary"/>
        <text size="xs" textAlign="center">Keep native resolution</text>
        <box background="surface-secondary" width="100%" padding={2} radius="sm" align="center">
          **224 × 224 input**
        </box>
      </box>
    </grid-item>
  </grid>
  <caption>Both inputs have the same pixel dimensions at inference, but one contains information lost during downsampling.</caption>
</box>

The ideal evaluation matrix would be:

| Input condition | ResNet 28 | ResNet 224 variant | ViT 224 |
|---|---|---|---|
| Standard 28 × 28 image | Native input | Upscaled to 224 | Upscaled to 224 |
| Native 224 × 224 image | Downscaled to 28 | Native 224 | Native 224 |

This requires inference access to the larger ResNet variants; saved prediction CSVs alone cannot supply the missing model outputs.

For every condition, measure prediction changes, accuracy, color sensitivity, and robustness to blur or translation.

**What this tells us:**

- Comparing input conditions *within the same model* tests dependence on available image detail and preprocessing.
- Comparing ResNet-224 and ViT-224 on the same inputs removes the nominal input-size mismatch.
- Comparing ResNet-28 and ResNet-224 investigates variation within the convolutional family.

Be careful with interpretation: high-resolution inputs may be out of distribution for models trained on upscaled low-resolution images. An accuracy decline could result from this distribution shift rather than from a model's inability to exploit high-resolution detail.

### 7B. Is the ResNet–ViT difference bigger than variation among ResNets?

Your existing 12 ResNet prediction exports make this an attractive follow-up, provided the underlying checkpoints can still be queried.

For a fixed experiment, such as mild red-channel perturbation, compare multiple ResNet checkpoints to the ViT.

You would investigate whether sensitivity varies substantially between ResNet runs or configurations.

For example, if one ResNet changes its prediction on 12% of perturbed images and another on 1%, while ViT changes on 0%, your earlier result would no longer support a broad statement that ResNets are necessarily color-sensitive.

Conversely, if several independently trained ResNets consistently show higher sensitivity than several ViTs under matched conditions, the architectural interpretation becomes much stronger.

The most informative visualization would be a distribution plot with one value per checkpoint and transformation.

Crucially, your existing 12 ResNet variants appear to include different architectures, resolutions and runs. They should not be treated as 12 independent, otherwise-identical ResNet training seeds.

### 7C. Fully controlled architecture comparison

This would be the strongest possible experiment, but it may be outside the permitted assignment scope.

To isolate architecture more convincingly, you would need multiple independently trained ResNet and ViT checkpoints with a controlled protocol:

| Factor | Required control |
|---|---|
| Training samples | Identical |
| Validation and test split | Identical |
| Input source resolution | Identical |
| Data augmentation | Matched |
| Training budget and tuning | Comparably controlled |
| Random seeds | Multiple per architecture |
| Pretraining | Consistent policy |
| Model capacity | Reported and reasonably comparable |

Then repeat selected black-box perturbation experiments across all checkpoints.

You would analyze the difference between architectures in relation to variation among checkpoints within each architecture.

This is not necessarily a recommendation to retrain models. If your assignment restricts you to the supplied checkpoints, **a fully controlled architectural conclusion may simply be unattainable**. That is a legitimate limitation, and you should report it instead of manufacturing a stronger claim.

## 8. Which experiments should you actually add?

I would not implement every possible extension. Your existing notebook already contains substantial evidence. These are the additions I'd prioritize:

| Priority | Experiment | Suggested scale | Scientific value |
|---|---|---|---|
| 1 | **6A: Anatomy-aware masking** | 80 images, 10 per class | Directly addresses the main weakness of your spatial explanations |
| 2 | **7A: Matched information and resolution** | Full test set where inference access permits | Helps separate input-resolution effects from checkpoint behavior |
| 3 | **6B: Color × morphology** | 80 images | Investigates why ResNet is unusually color-sensitive |
| 4 | **7B: ResNet checkpoint variation** | Available checkpoints | Tests whether the observed behavior is specific to one ResNet |
| Optional | 6C: Morphological measurements | 100–200 annotated images | Connects model behavior to visible biological characteristics |
| Conditional | 7C: Matched training runs | Multiple checkpoints per family | Strongest test of architectural explanations, only if allowed |

### Experimental safeguards

Three controls are especially important:

1. **Avoid unrealistic modifications.** Replacing a nucleus with a uniform color may create an artificial image that neither model encountered during training. Compare multiple replacement methods and include area-matched random-region controls. Perturbation-based explanations can depend substantially on mask generation and segmentation. <Cite refs={["turn440760search0"]}/>

2. **Compare paired image-level effects.** Both models should receive transformations derived from the same original image. Report image-level distributions, medians and bootstrap confidence intervals, not just means. Resample original cells rather than treating their many transformed versions as independent.

3. **Separate behavior from explanation.** A model changing its prediction when a nucleus is obscured demonstrates sensitivity to that intervention. It does not prove the model represents the nucleus as an anatomical concept.

## 9. The figures I'd want in the final report

<box gap={3}>
  <row align="start" gap={3}>
    <box background="surface-secondary" padding={3} radius="lg">
      <icon name="scan-eye" size="xl"/>
    </box>
    <box flex="1" gap={1}>
      **Figure 1 — Anatomical intervention atlas**

      Original image, annotated structures, manipulated regions, and ResNet/ViT probability changes.
    </box>
  </row>
  <divider color="subtle"/>
  <row align="start" gap={3}>
    <box background="surface-secondary" padding={3} radius="lg">
      <icon name="chart-no-axes-column" size="xl"/>
    </box>
    <box flex="1" gap={1}>
      **Figure 2 — Morphology-versus-color sensitivity**

      Compare the effect of manipulating nucleus, cytoplasm, color and their combinations, with class-specific results.
    </box>
  </row>
  <divider color="subtle"/>
  <row align="start" gap={3}>
    <box background="surface-secondary" padding={3} radius="lg">
      <icon name="layers" size="xl"/>
    </box>
    <box flex="1" gap={1}>
      **Figure 3 — Resolution-controlled behavioral comparison**

      Paired results for the same cells under native high-resolution and downsampled/upsampled input pipelines.
    </box>
  </row>
  <divider color="subtle"/>
  <row align="start" gap={3}>
    <box background="surface-secondary" padding={3} radius="lg">
      <icon name="git-compare" size="xl"/>
    </box>
    <box flex="1" gap={1}>
      **Figure 4 — Within-family versus between-family variability**

      ResNet checkpoint results plotted alongside ViT results for the same perturbation conditions.
    </box>
  </row>
</box>

### What these would improve

| Previous limitation | What the new experiments could justify |
|---|---|
| Anatomical feature reliance: **limited** | Evidence of sensitivity to specifically annotated cell structures, supported by matched controls |
| Architecture generalization: **not established** | A better-controlled comparison of the supplied checkpoints, potentially separating some effects of input resolution and training variation |

Even with all these additions, the second claim cannot become a general architectural conclusion without appropriately matched, independently trained models.

**My strongest recommendation is Experiment 6A.** It is the most natural continuation of your existing central-versus-peripheral analysis, it remains completely black-box, and it could give you a much more biologically interpretable result than another robustness curve. I would follow it with 7A, using the existing higher-resolution ResNet variant if you have access to its inference interface.
