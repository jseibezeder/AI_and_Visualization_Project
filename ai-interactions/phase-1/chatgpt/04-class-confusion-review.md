AI-aided pair: Viktor Szolga (K12219271) and Tobias Halmdienst (k12215223).

# Reviewing the immature-granulocyte and neutrophil investigation

Source: ChatGPT conversation `6af25656-3c40-83eb-9608-3ac64384c9ac`, Clarify Branch Review.

Selected Phase I exchanges on this topic, in conversation-tree order. Replies are taken from the native conversation export, not reconstructed assistant summaries.

User and assistant text is reproduced from the source records. Historical results reflect the stage at which each message was written.

---

## 1. User | 2026-11-10T00:15:26.118Z

Message ID: `baa15863-20a7-4e7b-bc4b-94b114da762d`

recheck the new analysis of why immature granulocytes and neutrophils are confused.

---

## 2. Assistant | 2026-11-10T00:15:33.759Z

Message ID: `5c604270-1881-45cb-b9f5-b08a14df96b4`

I’ll check the latest `HeuVik2` changes and focus on the new immature-granulocyte versus neutrophil analysis: what it actually tests, what the results show, and whether its conclusions are supported.

---

## 3. Assistant | 2026-11-10T00:17:45.184Z

Message ID: `d637419b-3f12-4934-be1c-df335deebf4a`

I rechecked the new IG ↔ neutrophil investigation in [`confidence_analysis.ipynb`](https://github.com/jseibezeder/AI_and_Visualization_Project/blob/HeuVik2/confidence_analysis.ipynb), including the code, saved figures and numerical results from commit `c4b1f10`.

<badge color="success">Worth keeping · no major methodological blocker found</badge>

**My verdict:** This is a meaningful improvement. It connects the earlier confusion analysis to specific image characteristics and tests competing explanations rather than simply producing another confusion matrix.

## What the new investigation establishes

<box gap={3}>
  <row align="center" justify="between">
    **Matched high-confidence error/control pairs**
    <text color="secondary" size="xs">Same true class and similar confidence</text>
  </row>
  <grid columns={3} gap={2}>
    {#each [{name:"ResNet18",n:"19/20"},{name:"ResNet50",n:"21/21"},{name:"ViT",n:"13/14"}] as a}
      <grid-item>
        <box background="surface-secondary" padding={3} radius="lg" gap={1} align="center">
          <title size="xl" color="default" tabularNums>{a.n}</title>
          <text color="secondary" size="xs">{a.name}</text>
        </box>
      </grid-item>
    {/each}
  </grid>
</box>

The findings are:

| Investigation | What it shows |
|---|---|
| Appearance | IG → neutrophil errors tend to be brighter, less saturated and have less gradient energy near image boundaries than matched correct images |
| Directionality | The reverse neutrophil → IG mistakes don't show the same consistent appearance pattern |
| Occlusion | No convincing evidence of additional center-specific dependence in the error images |
| Mild image changes | No tested intervention demonstrates reliably positive net error repair relative to the matched controls |

The appearance results are particularly interesting. For ResNet18 and ResNet50, the bootstrap intervals for brightness and saturation in the IG → neutrophil direction exclude zero. The corresponding ViT intervals are less conclusive. The boundary-gradient association is more consistent across the three models.

## What I would still improve

I found three limitations worth distinguishing.

1. **The analysis tests correlation more convincingly than explanation.** Brighter, less saturated IG images are more likely to appear among these mistakes, but that doesn't prove those characteristics caused the models to confuse them. The notebook appropriately acknowledges this.

2. **It identifies saturation differences without testing a focused saturation intervention.** The five new tests involve brightness, blur and translation. A small saturation experiment specifically on the matched IG ↔ neutrophil pairs would connect the appearance finding to the earlier color-sensitivity work. That's the one additional experiment I'd consider, but it isn't essential for Phase I.

3. **The cohorts are small and selected after inspecting the errors.** There are only 6 IG → neutrophil pairs for ViT, for example. The bootstrap intervals condition on those selected pairs, and multiple comparisons aren't corrected. The notebook discloses these limitations, which is good.

The biological context is also appropriate: the original dataset combines three immature granulocyte subtypes and contains substantially higher-resolution source images. <Cite refs={["turn210185search0","turn210185search2"]}/> However, the current analysis cannot establish that resolution loss is responsible for the mistakes.

## Submission decision

**I would keep the complete new investigation, including the inconclusive occlusion and failed-repair findings.** Those negative results help rule out overly simple explanations and make the analysis more credible.

I'd make one editorial improvement: change the section's emphasis from *“why these classes are confused”* to *“which observable properties distinguish their misclassifications.”* That matches the evidence more precisely.

With that wording adjustment, I consider this new section **ready for Phase I**. I wouldn't require further experiments before submission.
