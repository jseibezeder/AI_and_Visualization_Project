AI-aided pair: Viktor Szolga (K12219271) and Tobias Halmdienst (k12215223).

# Understanding the findings and training/preprocessing confounds

Source: ChatGPT conversation `6af2f7e9-b690-83eb-aa5a-3e8fb06ed737`, Review HeuVik2 Branch.

Selected Phase I exchanges on this topic, in conversation-tree order. Replies are taken from the native conversation export, not reconstructed assistant summaries.

User and assistant text is reproduced from the source records. Historical results reflect the stage at which each message was written.

---

## 1. User | 2026-11-10T10:54:58.569Z

Message ID: `0eca30c4-2d88-4a7f-a5d7-611a26e5ae47`

review the heuvik2 branch with me such that i know everything that is going on what we are doing what the findings are what the interpretation are and how we got to them

---

## 2. Assistant | 2026-11-10T10:55:07.322Z

Message ID: `a5528918-2a11-483e-b300-f591b9035339`

I’ll inspect the current `HeuVik2` branch and use the actual notebooks, outputs, and code as our reference. Then we’ll go through it section by section: what each experiment asks, how it works, what the plots show, and which conclusions are justified. I’ll stop after the first section so you can question anything before we move on.

---

## 3. Assistant | 2026-11-10T10:56:02.147Z

Message ID: `e2c66798-4ce9-44af-a1c1-505fd67f6aab`

The branch now has a clear three-part structure: baseline verification, model-behavior analysis, and robustness experiments. One important distinction already stands out: the comparison is between three **frozen model pipelines**, including their different preprocessing—not a controlled test of architecture alone.

I’m extracting the main behavior notebook’s explanations next, particularly the confidence analysis and the immature-granulocyte/neutrophil investigation.

---

## 4. Assistant | 2026-11-10T10:56:35.727Z

Message ID: `d8770d97-eae8-409b-8900-b21cc80007f9`

# HeuVik2 — Interactive scientific walkthrough

I've checked the current `HeuVik2` branch of <Link url="https://github.com/jseibezeder/AI_and_Visualization_Project/tree/HeuVik2" title="AI_and_Visualization_Project"/>.

I want us to approach this as though you're preparing to defend the project in front of your instructors. By the end, you should understand not just what the plots show, but **why each experiment was performed, how the measurements were obtained, what conclusions follow, and where we're making assumptions**.

We'll work through the analysis in order, and you can interrupt whenever something needs clarification.

## Our roadmap

<box border radius="xl" padding={3} gap={3}>
  <list marker="number" connector="solid" gap={2}>
    <list-item>
      **Experimental setup and baselines**

      Which models are we comparing? What data do we use? What makes the comparison valid?
    </list-item>
    <list-item>
      **Model disagreements**

      Where do the models disagree, and what can we learn from their different predictions?
    </list-item>
    <list-item>
      **Confidence and calibration**

      When are models confidently wrong? How do we identify systematic failure modes?
    </list-item>
    <list-item>
      **Input sensitivity and robustness**

      What happens when we rotate, blur, recolor, or otherwise manipulate an image? What does that tell us about model behavior?
    </list-item>
    <list-item>
      **Error characteristics and morphology**

      What observable properties distinguish correctly and incorrectly classified cells? What does the focused immature-granulocyte versus neutrophil investigation reveal?
    </list-item>
    <list-item>
      **Scientific interpretation and presentation**

      Which findings are strong, which are tentative, and what should we actually present?
    </list-item>
  </list>
</box>

# Part 1 — What exactly are we investigating?

## 1.1 The scientific question

Our fundamental question is:

**How do different image-classification models behave on the same blood-cell images, and how does their behavior change when the inputs are modified?**

We are using <Entity category="dataset" value="BloodMNIST" disambig="MedMNIST blood cell microscopy image classification dataset"/>, which contains eight blood-cell classes.

<AsyncImageGroup query={["BloodMNIST eight class blood cell image examples erythroblast eosinophil basophil neutrophil","BloodMNIST immature granulocytes neutrophils microscopic image comparison"]} aspectRatio="5:3" layout="carousel"/>

We are deliberately treating the models as **black boxes**.

<box border radius="lg" padding={3} gap={2}>
  <svg viewBox="0 0 340 132" width="100%" xmlns="http://www.w3.org/2000/svg">
    <rect x="4" y="32" width="75" height="68" rx="9" fill="#DDE9F5" stroke="#7697B7"/>
    <g transform="translate(24 48)">
      <circle cx="20" cy="17" r="16" fill="#E9A4AF" stroke="#BF697B" strokeWidth="2"/>
      <path d="M15 7 Q5 14 14 19 Q20 29 28 20 Q34 11 21 9 Z" fill="#7B4D88"/>
    </g>
    <path d="M81 66 H119" stroke="currentColor" strokeWidth="1.7"/>
    <path d="M112 60 L119 66 L112 72" fill="none" stroke="currentColor" strokeWidth="1.7"/>
    <rect x="121" y="24" width="91" height="84" rx="10" fill="#64748B"/>
    <text x="166" y="59" textAnchor="middle" fill="white" fontSize="13" fontWeight="600">Frozen</text>
    <text x="166" y="77" textAnchor="middle" fill="white" fontSize="13">model</text>
    <path d="M214 66 H249" stroke="currentColor" strokeWidth="1.7"/>
    <path d="M242 60 L249 66 L242 72" fill="none" stroke="currentColor" strokeWidth="1.7"/>
    {#each [0,1,2,3,4,5,6,7] as k}
      <rect key={k} x={264+k*9} y={91-[18,36,58,10,26,45,15,24][k]} width="6" height={[18,36,58,10,26,45,15,24][k]} rx="1" fill={k===2?"#0D9488":"#9DB1C4"}/>
    {/each}
    <text x="41" y="117" textAnchor="middle" fontSize="10" fill="currentColor">Image</text>
    <text x="166" y="122" textAnchor="middle" fontSize="10" fill="currentColor">No internals inspected</text>
    <text x="300" y="117" textAnchor="middle" fontSize="10" fill="currentColor">8 probabilities</text>
  </svg>
  <caption textAlign="center">The experiment observes inputs, predicted probabilities, and output labels—not model attention or internal representations.</caption>
</box>

This is important because our results tell us about *observable behavior*. They don't directly reveal which internal features the models have learned.

## 1.2 Which models are we comparing?

The current branch uses three frozen pipelines, not just two.

| Model | Input processing | TEST accuracy |
|---|---|---:|
| ResNet18 | Nearest-neighbor resize to 224×224 | 96.61% |
| ResNet50 | Native 28×28 | 95.73% |
| ViT | Bilinear resize to 224×224 | 96.99% |

<Chart content={{"chartType":"bar","meta":{"title":"Baseline TEST accuracy","description":"Frozen pipelines on the same 3,421-image TEST split"},"xKey":"model","series":[{"dataKey":"accuracy","label":"Accuracy","valueSuffix":"%"}],"yAxisMin":90,"yAxisMax":100,"data":[{"model":"ResNet18","accuracy":96.61},{"model":"ResNet50","accuracy":95.73},{"model":"ViT","accuracy":96.99}]}}/>

All three models are evaluated on the same **3,421 TEST images**. The baseline notebook validates their labels, sample indices, cached predictions, logits/probabilities, and checkpoint hashes.

An important caveat: these models have different architectures, checkpoints, training histories, and preprocessing. Therefore, a result such as "ViT is more robust to brightness" means that **this particular ViT pipeline** performs better under the tested change.

It does not prove that Vision Transformers generally handle brightness better than CNNs.

## 1.3 Why accuracy alone isn't sufficient

The models have fairly similar baseline accuracies. But consider two hypothetical classifiers:

- Model A makes its mistakes primarily on ambiguous images, with low confidence.
- Model B makes equally many mistakes but assigns 99% confidence to its wrong predictions.

Their accuracy could be identical, yet their behavior differs substantially.

That motivates our subsequent investigations into disagreement, confidence, and robustness.

Our actual high-confidence error counts, using a confidence threshold of 90%, are:

<grid columns={3} gap={2}>
  {#each [{name:"ResNet18",n:70},{name:"ResNet50",n:79},{name:"ViT",n:52}] as m}
    <grid-item>
      <box border radius="lg" padding={3} align="center" gap={1}>
        <text color="secondary" size="xs">{m.name}</text>
        <title size="2xl" color="default" tabularNums>{m.n}</title>
        <caption textAlign="center">confidently wrong predictions</caption>
      </box>
    </grid-item>
  {/each}
</grid>

And the models even share **18 images** where all three confidently predict the same incorrect class.

That observation gives us a meaningful question: are there particular images or cell types that reliably mislead multiple models?

This is much more interesting for our visualization project than simply reporting a leaderboard.

---

## Before we continue

Here is the first scientific distinction I want you to be comfortable explaining:

**Why can't we conclude from these results that ViTs are inherently better than CNNs, even though this ViT has the highest accuracy and the fewest high-confidence errors?**

{@body const [answer,setAnswer] = DIL.useState("preprocessing")}
<box border radius="xl" padding={3} gap={3}>
  <radio-group direction="col" value={answer} onChange={setAnswer}>
    <radio value="sample">Because 3,421 images are always too few to compare models.</radio>
    <radio value="preprocessing">Because checkpoints, training, and preprocessing differ, so architecture is not isolated.</radio>
    <radio value="confidence">Because confidence values from different architectures cannot be compared at all.</radio>
  </radio-group>
  <button block onClick={()=>GenUI.issueNewTurn(({sample:"I think the problem is the sample size.",preprocessing:"I think the issue is that architecture is confounded with training, checkpoints and preprocessing.",confidence:"I think the issue is comparing confidence between architectures."})[answer]+ " Let's discuss this and then continue to model disagreement.")}>Discuss my answer and continue <icon name="arrow-right" inline/></button>
</box>

Next we'll examine the actual disagreement analysis: how we compare predictions image by image, why shared versus exclusive errors matter, and what we can legitimately conclude from them.

---

## 5. User | 2026-11-10T11:02:45.294Z

Message ID: `997faed5-35a6-40e3-a5a6-5f84701c3b0a`

I think the issue is that architecture is confounded with training, checkpoints and preprocessing. Let's discuss this and then continue to model disagreement.

---

## 6. Assistant | 2026-11-10T11:02:54.174Z

Message ID: `56040630-0646-44d2-9535-edd8fc177595`

Exactly. That's the key methodological limitation of our comparison.

## Why architecture is confounded

We are comparing three complete pipelines, not three architectures under identical experimental conditions.

<box border radius="lg" padding={3} gap={2}>
  <grid columns={3} gap={2}>
    {#each [{name:"ResNet18",prep:"Nearest-neighbor resize",resolution:"224×224"},{name:"ResNet50",prep:"Native resolution",resolution:"28×28"},{name:"ViT",prep:"Bilinear resize",resolution:"224×224"}] as m}
      <grid-item>
        <box background="surface-secondary" radius="md" padding={2} gap={2} align="center">
          **{m.name}**
          <text size="xs" color="secondary" textAlign="center">{m.prep}</text>
          <text size="xs" weight="medium">{m.resolution}</text>
        </box>
      </grid-item>
    {/each}
  </grid>
  <row justify="center" align="center" gap={2}>
    <icon name="arrow-down" color="secondary"/>
    <text color="secondary" size="xs">Different frozen model weights and architectures</text>
  </row>
  <box background="surface-tertiary" radius="md" padding={3} align="center">
    **Different predictions and responses to perturbations**
  </box>
</box>

Suppose ViT performs better when an image is darkened. We have at least three possible explanations:

1. Its architecture handles the change better.
2. Its training exposed it to more brightness variation.
3. Its preprocessing changes how the perturbation reaches the model.

Our experiment does not separate these explanations.

The correct scientific statement is therefore:

> The evaluated ViT pipeline was more robust to the tested brightness reduction than the evaluated ResNet pipelines.

Not:

> Vision Transformers are inherently more robust to brightness changes.

That distinction will become particularly important when we discuss the interpolation-control experiment.

---

# Part 2 — Where do the models disagree?

<text color="secondary" size="sm">Source: <Link url="https://github.com/jseibezeder/AI_and_Visualization_Project/blob/HeuVik2/02_model_behavior.ipynb" title="02_model_behavior.ipynb"/>, Story 1, cells 2–15.</text>

Our first investigation asks three questions:

1. Do models make mistakes on the same images?
2. Are some mistakes specific to one model?
3. Are particular blood-cell classes repeatedly confused?

## 2.1 Overlap of high-confidence errors

First, let's define our measurements.

For every image and model, we have the eight predicted class probabilities. We take the class with the highest probability as the prediction.

A **high-confidence error (HC error)** occurs when:

\[
\hat y\ne y \quad\text{and}\quad \max_k p_k\geq0.9
\]

In other words, the model picks the wrong class while assigning at least 90% probability to that choice.

We collect the indices of these images separately for each model, then calculate intersections between the sets.

### What did we observe?

<box border radius="xl" padding={3} gap={2}>
  <text weight="medium">Pairwise overlap in high-confidence errors</text>
  <table>
    <table-row><table-cell>ResNet18 ∩ ResNet50</table-cell><table-cell align="end">**36** images</table-cell></table-row>
    <table-row><table-cell>ResNet18 ∩ ViT</table-cell><table-cell align="end">22 images</table-cell></table-row>
    <table-row><table-cell>ResNet50 ∩ ViT</table-cell><table-cell align="end">23 images</table-cell></table-row>
  </table>
  <caption>Intersections count images on which both models are confidently wrong, regardless of whether their wrong labels match.</caption>
</box>

But comparing overlap counts alone isn't ideal, because the models make different numbers of confident errors.

That's why the notebook also uses the **Jaccard similarity**:

\[
J(A,B)=\frac{|A\cap B|}{|A\cup B|}
\]

<grid columns={3} gap={2}>
  {#each [{a:"ResNet18",b:"ResNet50",v:31.9},{a:"ResNet18",b:"ViT",v:22},{a:"ResNet50",b:"ViT",v:21}] as x}
    <grid-item>
      <box border radius="lg" padding={2} align="center" gap={1}>
        <title size="xl" color="default">{x.v}%</title>
        <text size="2xs" textAlign="center">{x.a}</text>
        <icon name="arrow-left-right" color="tertiary" size="xs"/>
        <text size="2xs" textAlign="center">{x.b}</text>
      </box>
    </grid-item>
  {/each}
</grid>

The two CNN pipelines share proportionally more high-confidence errors than either CNN–ViT pair.

**Interpretation:** This suggests more similar failure patterns for the two CNN checkpoints in this dataset.

However, we cannot determine whether the similarity is caused by shared architectural properties, training practices, preprocessing, or properties of the affected images.

## 2.2 Shared mistakes versus exclusive mistakes

The notebook then examines the actual images instead of relying only on counts.

Across the 3,421 TEST images:

- **39 images** are misclassified by all three models, regardless of confidence.
- **18 images** are misclassified with at least 90% confidence by all three, and all three assign the same wrong class.
- **9 of those 18** are substitutions involving immature granulocytes and neutrophils.

These are interesting because agreement between models does not guarantee correctness.

At the other extreme, the notebook displays high-confidence errors unique to each model, for which the other two models predict the correct label.

That tells us the failure sets aren't identical. It also suggests potential complementarity, although we haven't demonstrated that combining the models would improve performance.

## 2.3 Which classes cause problems?

The next experiment groups the high-confidence errors by their *true class*.

This is a crucial methodological improvement: we divide each class's number of HC errors by the number of TEST images belonging to that class.

For example, the ResNet18 pipeline has:

<box background="surface-secondary" radius="lg" padding={3} gap={1}>
  <title size="xl" color="default">6.22%</title>
  **IG high-confidence error rate**
  <text size="sm">Compared with a 2.05% high-confidence error rate over all TEST images.</text>
</box>

That means IG is disproportionately represented among ResNet18's confident failures, even after considering how many IG images exist.

For ResNet50 and ViT, however, monocytes have the highest class-conditioned HC-error rates: 5.63% and 4.58%, respectively.

The notebook then uses directional confusion counts to reveal *which wrong classes* are chosen.

| Confusion direction | ResNet18 | ResNet50 | ViT |
|---|---:|---:|---:|
| IG → Neutrophil | 16 | 17 | 7 |
| Neutrophil → IG | 10 | 16 | 16 |

<caption>These are counts of all errors in each direction, not exclusively high-confidence errors or class-conditioned rates.</caption>

This is the first evidence motivating our later focused investigation of immature granulocytes versus neutrophils.

The two directions also matter: misclassifying IG as neutrophil is not necessarily the same phenomenon as misclassifying neutrophil as IG.

## What have we learned from Story 1?

We now have three supported observations:

**Shared failure behavior:** The models frequently fail on some of the same images, and the CNN pair has the greatest proportional overlap in confident errors.

**Model-specific behavior:** Other failures are exclusive to individual models, so their decisions are not interchangeable.

**A focused class competition:** IG and neutrophil substitutions recur in the errors. This gives us a justified reason to investigate those cases more closely, rather than randomly selecting interesting-looking images.

What we have **not** learned yet is why the models confuse those classes. That's what the later appearance, occlusion, and perturbation experiments try to investigate.

---

## Your turn

Here's something worth thinking through before we move on to confidence and calibration.

Suppose two models make 100 high-confidence errors each, but they share only 10 erroneous images.

Would you interpret this as evidence that they behave similarly or differently? And would that automatically mean an ensemble of the two models would perform better?

You can answer in your own words; we'll use your reasoning to connect disagreement analysis with the next section.
