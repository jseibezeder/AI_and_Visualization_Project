AI-aided pair: Viktor Szolga (K12219271) and Tobias Halmdienst (k12215223).

# Deciding which investigations and visualizations to retain

Source: ChatGPT conversation `6af1ccaa-07b0-83ed-b7bb-21aa762c9a5b`, Review HeuVik2 Findings.

Selected Phase I exchanges on this topic, in conversation-tree order. Replies are taken from the native conversation export, not reconstructed assistant summaries.

User and assistant text is reproduced from the source records. Historical results reflect the stage at which each message was written.

---

## 1. User | 2026-11-09T13:38:24.828Z

Message ID: `bbb210c7-6e2d-4931-8e79-61f781f238ce`

check the HeuVik2 branch and go through it with me, what have we learned what remains under investigated, what is not a helpful visualization/investigation 

---

## 2. Assistant | 2026-11-09T13:38:31.405Z

Message ID: `58b6ed22-7367-4291-ab5c-d2887f778bbb`

I’ll inspect the current `HeuVik2` branch, including the notebooks, experiments, and saved results. Then I’ll separate actual findings from inconclusive plots, identify redundant analyses, and prioritize what’s still worth investigating. We can work through the notebooks interactively after that.

---

## 3. Assistant | 2026-11-09T13:39:38.845Z

Message ID: `a708a5b4-1f0c-488c-991d-357a92895a86`

The branch contains three main analysis pieces: confidence/error analysis, transformation stability, and an interactive transformation explorer. One early result is striking: the saved perturbation results show much greater sensitivity to brightness and color scaling in the ResNets than in the ViT. I’m checking the notebook code and baselines before treating that as a reliable model comparison.

---

## 4. Assistant | 2026-11-09T13:48:01.856Z

Message ID: `69a3d80d-99a6-4b0e-9ab3-b1889869e1e8`

# HeuVik2 — Critical review of our experiments

I checked the current [HeuVik2 branch](https://github.com/jseibezeder/AI_and_Visualization_Project/tree/HeuVik2), including the confidence analysis, stability analysis, interactive explorer, and saved notebook results.

**My overall assessment:** We have collected a lot of evidence about how the models behave, but some experiments are much more informative than others. The biggest opportunity now is not adding more visualizations. It's turning the results into a few well-supported explanations of *how and why the models behave differently*.

## 1. What have we established?

Our three checkpoints have similar baseline accuracy, but their behavior under perturbations is very different.

<box border radius="lg" padding={3} gap={2}>
  <text color="secondary" weight="medium" size="xs">ORIGINAL BLOODMNIST TEST SET · 3,421 IMAGES</text>
  <grid columns={3} gap={2}>
    {#each [{name:"ResNet18",v:"96.61%"},{name:"ResNet50",v:"95.73%"},{name:"ViT",v:"96.99%"}] as m}
      <grid-item>
        <box gap={1}>
          <title size="xl" color="default" tabularNums>{m.v}</title>
          <caption>{m.name}</caption>
        </box>
      </grid-item>
    {/each}
  </grid>
  <divider color="subtle"/>
  <text color="secondary" size="sm">These are different pretrained checkpoints, with different image resolutions and preprocessing. They provide a meaningful behavioral comparison, but not a controlled experiment isolating CNN versus Transformer architecture.</text>
</box>

This distinction matters: the question is not simply which model performs best, but which visual changes affect its decisions, whether its confidence remains justified, and which errors the models share.

## 2. The most important findings

These are the results I think genuinely tell us something about model behavior.

| Finding | Evidence from the notebooks | Interpretation |
|---|---|---|
| **The models are overconfident** | 70 ResNet18, 79 ResNet50 and 52 ViT errors have ≥90% confidence | High confidence is not reliable evidence that a prediction is correct |
| **They share specific weaknesses** | All three misclassify 39 of the same images; 18 are high-confidence errors for all three | Certain class distinctions are difficult across checkpoints |
| **CNNs are particularly color-sensitive** | Reducing the green channel by 10% lowers ResNet18 accuracy to 38.2% | Small color changes can redirect many decisions |
| **ViT is much more tolerant of tested noise** | At noise σ=0.1: ResNet18 55.4%, ResNet50 52.0%, ViT 93.3% accuracy | Their responses to added noise differ substantially |
| **ViT is not universally robust** | At blur radius 1.5, all three models fall to approximately 52–55% accuracy | Noise tolerance does not imply tolerance to lost image detail |
| **Desaturation reveals a class attractor** | At saturation ×0.5, almost every ResNet high-confidence error and matched control becomes classified as erythroblast | A particularly interesting color-dependent prediction pattern |

The **erythroblast attractor** is especially worth pursuing. It's much more specific than saying one model is sensitive to color.

The caveat is that input preprocessing differs, particularly resizing, and some perturbations may remove diagnostically relevant information. We cannot yet identify the exact cause of these differences.

## 3. Which visualizations should we keep?

I would be quite selective here.

| Experiment or visualization | Verdict | Reason |
|---|---|---|
| Reliability diagram | <text color="success" weight="medium">Keep</text> | Establishes the overconfidence problem |
| Shared/exclusive high-confidence error galleries | <text color="success" weight="medium">Keep</text> | Shows actual samples and complementary failures |
| Per-class error rates and class substitutions | <text color="success" weight="medium">Keep</text> | Identifies which distinctions are problematic |
| Transformation stability analysis | <text color="success" weight="medium">Keep, simplify</text> | Strong comparative evidence, but four plots per transformation are excessive |
| Interactive transformation explorer | <text color="success" weight="medium">Keep</text> | Clearly distinguishes recovered errors, new errors and confident new errors |
| Saturation intervention | <text color="success" weight="medium">Keep</text> | Provides a concrete, testable behavioral hypothesis |
| Occlusion heatmaps | <text color="warning" weight="medium">Simplify</text> | Central-region dependence is unsurprising for centered cell images |
| RGB feature distributions | <text color="warning" weight="medium">Reduce</text> | Useful associations, but considerable overlap and correlated features |
| Entropy histograms | <text color="secondary" weight="medium">Optional</text> | Much of the information overlaps with confidence analysis |
| PCA-based surrogate decision regions | <text color="danger" weight="medium">Remove from main results</text> | Only 57–58% agreement with actual model predictions |
| Local PCA decision slices | <text color="danger" weight="medium">Remove from main results</text> | Only 3 of 12 maps contain admitted decision switches |

### Why the stability plots feel repetitive

Your earlier observation about the four plots was justified.

In `stability_analysis.ipynb`, we show original-class probability change, label-flip fraction, accuracy and correctness retention on an initially correct subset.

The last three often move together because almost all original predictions are correct. They are mathematically different, but many curves convey little additional information.

I would use **one primary accuracy or new-error plot**, plus original-class support where it reveals a genuinely different phenomenon. The interactive explorer already explains new errors versus recovered errors particularly well.

For the PCA work, the reliability-screened version reaches approximately 99% agreement only on about 12–13% of audited images, and only platelet-labeled regions qualify. That is an interesting demonstration of *why the visualization is unreliable*, not a useful representation of the complete model decision boundaries.

## 4. What remains under-investigated?

I see three high-value gaps.

<box gap={3}>
  <row align="start" gap={3}>
    <box background="surface-secondary" radius="lg" padding={2}>
      <icon name="images" size="lg"/>
    </box>
    <box flex="1" gap={1}>
      **A. What actually happens to individual predictions?**

      We have excellent aggregate results but relatively few representative image-level examples. I'd choose cells that flip under small changes, display the originals beside their transformations, and show how the eight class probabilities redistribute.

      This would make the findings far easier to understand than more aggregate line graphs.
    </box>
  </row>
  <divider color="subtle"/>
  <row align="start" gap={3}>
    <box background="surface-secondary" radius="lg" padding={2}>
      <icon name="scan-eye" size="lg"/>
    </box>
    <box flex="1" gap={1}>
      **B. Is the color sensitivity really about cell appearance?**

      Our brightness, channel scaling and saturation interventions modify the background as well as the cell. We have not separated background information from foreground features.

      A useful next experiment would compare approximate foreground-only and background-only changes, with visually checked masks. We should also test whether different resizing/interpolation choices influence the apparent CNN–ViT noise gap.
    </box>
  </row>
  <divider color="subtle"/>
  <row align="start" gap={3}>
    <box background="surface-secondary" radius="lg" padding={2}>
      <icon name="scale" size="lg"/>
    </box>
    <box flex="1" gap={1}>
      **C. Why are some predictions confidently wrong?**

      We found associations with brightness, blue intensity, saturation and occlusion sensitivity. But we haven't convincingly established which differences distinguish an error from a correct prediction of the same class at similar confidence.

      I'd tighten the matching, add image-level uncertainty intervals, and investigate the immature-granulocyte/neutrophil confusion more directly.
    </box>
  </row>
</box>

There's also an important experimental-design issue: we explored and selected hypotheses using the test split. That's acceptable as exploratory analysis if disclosed, but follow-up experiments should ideally be checked on the validation split rather than presented as independent test confirmation.

## 5. How I would structure the final investigation

Instead of organizing the work by every technique we've tried, I'd tell four connected stories:

<box border radius="lg" padding={3} gap={2}>
  <text weight="medium">Question → evidence → interpretation</text>
  <list marker="number" gap={2}>
    <list-item>**Where do the models disagree?** Shared errors, class substitutions and image galleries.</list-item>
    <list-item>**Can we trust their confidence?** Reliability, confidently wrong examples and disagreement.</list-item>
    <list-item>**Which visual changes destabilize them?** Simplified robustness comparisons and the interactive explorer.</list-item>
    <list-item>**What might drive the differences?** Saturation attractor, targeted matched controls and a compact occlusion comparison.</list-item>
  </list>
</box>

I would move the PCA surrogate analysis, repeated entropy summaries and much of the full-page heatmap output to an appendix or separate exploratory notebook.

The older `visualization/predictions.ipynb` also looks like an exploratory notebook rather than part of the final analysis: it labels a test-set PCA plot as training data and uses a different ResNet50 prediction file. I'd keep it out of the main narrative.

## 6. Let's work through it interactively

I suggest starting with the [stability analysis notebook](https://github.com/jseibezeder/AI_and_Visualization_Project/blob/HeuVik2/stability_analysis.ipynb), specifically the four-panel transformation graphs, because this is where we can remove considerable repetition.

**First question:** Suppose a transformation makes 10% of a model's predictions change class, but its accuracy barely changes.

What does that tell us about the model's behavior? And would you consider that model *stable* or *robust*?

That distinction is the key to deciding which of our current plots are actually worth keeping.
