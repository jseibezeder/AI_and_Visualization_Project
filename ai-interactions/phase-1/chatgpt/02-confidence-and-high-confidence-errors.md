AI-aided pair: Viktor Szolga (K12219271) and Tobias Halmdienst (k12215223).

# Choosing confidence analysis and investigating confident mistakes

Source: ChatGPT conversation `6af094a1-545c-83eb-819d-4ea759c6fa6d`, Suggest Experiments.

Selected Phase I exchanges on this topic, in conversation-tree order. Replies are taken from the native conversation export, not reconstructed assistant summaries.

User and assistant text is reproduced from the source records. Historical results reflect the stage at which each message was written.

---

## 1. User | 2026-11-08T15:38:57.616Z

Message ID: `6ec2c2bb-a3d2-469c-98e2-c104055e2042`

ok dann planen wir mit dir nur was würdest du empfehlen wie wir das ganze angehen

---

## 2. Assistant | 2026-11-08T15:39:28.895Z

Message ID: `288ee766-5a5b-4483-b21c-ae2b805242cb`

Ich würde das Projekt so aufbauen, dass wir **nicht einfach ResNet und ViT anhand ihrer Accuracy vergleichen**, sondern gezielt herausfinden, *wann, wie und möglicherweise warum* sich ihre Vorhersagen unterscheiden.

[Later-stage recommendation omitted.]

## 1. Die zentrale Forschungsfrage

**How do ResNet and ViT differ in their decision-making behavior on BloodMNIST?**

Daraus würde ich drei konkretere Fragen ableiten:

1. Bei welchen Bildern widersprechen sich die Modelle, und was zeichnet diese Bilder aus?
2. Wie verändert sich ihre Vorhersage, wenn wir Farbe, Helligkeit, Position oder Bildbereiche verändern?
3. Nutzen die Modelle tatsächlich dieselben visuellen Merkmale zur Klassifizierung?

So entsteht eine zusammenhängende Geschichte statt vieler unabhängiger Experimente.

## 2. Zuerst: Ein einfaches Prediction-Notebook

Das wäre unser erster Schritt auf `HeuVik2`.

Wir haben im Repository bereits das BloodMNIST-Dataset, ein ResNet-18 und ein ViT mit zugehörigen Modellgewichten. Wir müssen also keine eigenen Modelle trainieren.

Ich würde ein einziges, leicht lesbares Notebook `01_predictions.ipynb` erstellen, das die originalen Testbilder einliest, beide Modelle ausführt und sämtliche acht Klassenwahrscheinlichkeiten pro Bild speichert.

Beispiel für eine Ausgabe:

| Image ID | True label | ResNet prediction | ViT prediction | ResNet confidence | ViT confidence |
|---|---|---|---|---|---|
| 0 | neutrophil | neutrophil | neutrophil | 0.98 | 0.94 |
| 1 | monocyte | monocyte | lymphocyte | 0.72 | 0.89 |
| 2 | eosinophil | neutrophil | eosinophil | 0.91 | 0.95 |

<caption>Illustrative Werte, keine tatsächlich berechneten Vorhersagen.</caption>

Zusätzlich speichern wir alle acht Wahrscheinlichkeiten je Modell und die Image-ID, damit wir später jedes Ergebnis auf das Originalbild zurückführen können.

Wichtig: ResNet verwendet 28×28-Bilder, das ViT verarbeitet auf 224×224 vergrößerte Bilder. Wir müssen deshalb ihre jeweilige Original-Preprocessing-Pipeline verwenden.

## 3. Welche Experimente würde ich durchführen?

Das sind meine Vorschläge, nach Priorität geordnet.

<box gap={3}>
  <row align="start" gap={3}>
    <AsyncImage query="BloodMNIST microscopic blood cell images eight classes dataset image grid" aspectRatio="1:1" maxWidth="124px"/>
    <box flex="1" gap={1}>
      <row align="center" wrap="wrap" gap={2}>
        **Experiment A: Model Disagreement**
        <badge color="success">Zuerst</badge>
      </row>
      Finde Bilder, bei denen ResNet und ViT unterschiedliche Klassen vorhersagen. Untersuche besonders Fälle, in denen beide Modelle sehr sicher sind.

      **Visualisierung:** Bildgalerie, gefiltert nach Modellvorhersage, tatsächlicher Klasse und Confidence.
    </box>
  </row>
  <divider color="subtle"/>
  <row align="start" gap={3}>
    <AsyncImage query="microscope blood cell microscopy slide different saturation color hematology purple pink white background" aspectRatio="1:1" maxWidth="124px"/>
    <box flex="1" gap={1}>
      **Experiment B: Color & Brightness Sensitivity**

      Verändere systematisch Helligkeit, Sättigung oder Farbton derselben Bilder. Werden bestimmte Zelltypen plötzlich anders klassifiziert? Reagiert ein Modell stärker?

      **Visualisierung:** Kurven für die Wahrscheinlichkeit der ursprünglichen Klasse in Abhängigkeit von der Veränderung, getrennt nach Zelltyp und Modell.
    </box>
  </row>
  <divider color="subtle"/>
  <row align="start" gap={3}>
    <AsyncImage query="blood cell microscopy cropped isolated white blood cell located off center micrograph" aspectRatio="1:1" maxWidth="124px"/>
    <box flex="1" gap={1}>
      **Experiment C: Position & Rotation Robustness**

      Verschiebe oder rotiere dasselbe Blutkörperchen leicht. Bleibt die Vorhersage stabil, obwohl die Zellidentität unverändert ist?

      **Visualisierung:** Heatmap mit Verschiebung in X- und Y-Richtung sowie den resultierenden Klassenwahrscheinlichkeiten.
    </box>
  </row>
  <divider color="subtle"/>
  <row align="start" gap={3}>
    <AsyncImage query="microscopic purple white blood cell with small square grey occlusion overlay on part of image" aspectRatio="1:1" maxWidth="124px"/>
    <box flex="1" gap={1}>
      **Experiment D: Occlusion Sensitivity**

      Verdecke nacheinander kleine Bildbereiche. Welche Regionen verändern die Entscheidung besonders stark? Interessant ist, ob beide Modelle empfindlich auf dieselben Bereiche reagieren.

      **Visualisierung:** Räumliche Heatmaps über den Originalbildern. Diese Methode funktioniert bereits in Phase I, weil nur Eingabe und Ausgabe benötigt werden.
    </box>
  </row>
</box>

Die entscheidende Idee ist, nicht nur einzelne interessante Bilder zu präsentieren. Wir würden jedes Experiment für genügend viele Bilder ausführen und dann überprüfen, ob die beobachteten Muster über Klassen und Beispiele hinweg konsistent sind.

## 4. Wie wir daraus eine gute Analyse machen

Ich würde mit **Experiment A** anfangen, weil wir dadurch konkrete Hypothesen für die weiteren Untersuchungen bekommen.

Beispielsweise entdecken wir, dass ResNet bestimmte Zellbilder häufig als Monocytes klassifiziert, während ViT Lymphocytes vorhersagt. Dann suchen wir nach gemeinsamen visuellen Eigenschaften dieser Bilder.

Anschließend untersuchen wir, ob ihre Klassifizierung besonders stark auf Farbänderungen reagiert. Ist das tatsächlich der Fall, haben wir eine überprüfbare Hypothese entwickelt, anstatt nur eine Confusion Matrix zu beschreiben.

Für den Vergleich verwenden wir immer dieselben Ausgangsbilder und dieselben Bildtransformationen. Außerdem brauchen wir Kontrollbeispiele, bei denen beide Modelle ursprünglich richtig lagen. Sonst könnten wir Unterschiede fälschlich auf die Architektur zurückführen, obwohl sie durch die unterschiedlichen Trainings- und Preprocessing-Pipelines entstehen.

## 5. Aufbau der Notebooks

Ich würde bewusst auf eine einfache Struktur setzen:

<box border radius="lg" padding={3} gap={2}>
  <row align="center" gap={2}>
    <icon name="folder" color="secondary"/>
    **visualization/**
  </row>
  <box padding={{left:4}} gap={2}>
    <row align="center" gap={2}>
      <icon name="file-code" color="secondary"/>
      <box flex="1" gap={1}>
        **01_predictions.ipynb**
        <text color="secondary" size="xs">Modelle laden, Vorhersagen berechnen und speichern</text>
      </box>
    </row>
    <row align="center" gap={2}>
      <icon name="file-code" color="secondary"/>
      <box flex="1" gap={1}>
        **02_model_disagreement.ipynb**
        <text color="secondary" size="xs">Unterschiedliche Vorhersagen und Beispiele untersuchen</text>
      </box>
    </row>
    <row align="center" gap={2}>
      <icon name="file-code" color="secondary"/>
      <box flex="1" gap={1}>
        **03_perturbations.ipynb**
        <text color="secondary" size="xs">Farbe, Helligkeit, Verschiebungen und Rotationen testen</text>
      </box>
    </row>
    <row align="center" gap={2}>
      <icon name="file-code" color="secondary"/>
      <box flex="1" gap={1}>
        **04_occlusion.ipynb**
        <text color="secondary" size="xs">Einfluss einzelner Bildregionen visualisieren</text>
      </box>
    </row>
  </box>
</box>

Der Code soll möglichst einfach bleiben: kurze Funktionen, keine unnötigen Klassen und verständliche Erklärungen direkt im Notebook.

[Later-stage recommendation omitted.]

Hier würde ich die interessantesten Fehlergruppen aus Phase I wiederverwenden.

Für ResNet könnten wir Grad-CAM einsetzen und beim ViT Attention Rollout untersuchen. Zusätzlich würde sich Integrated Gradients für beide Modelle anbieten. Damit hätten wir mehrere Erklärungstechniken, deren Ergebnisse wir vergleichen können.

[Later-stage recommendation omitted.]

## 7. Meine Priorisierung bis zur Zwischenabgabe

Die Abgabe für Phase I ist bereits am **11. November 2026**. Deshalb würde ich den Umfang bewusst begrenzen.

<box gap={2}>
  <row align="center" gap={2}>
    <icon name="check-circle-2" color="success"/>
    **8. November:** Prediction-Notebook und Datenformat festlegen
  </row>
  <row align="center" gap={2}>
    <icon name="circle" color="secondary"/>
    **9. November:** Disagreement-Analyse und erste Visualisierungen
  </row>
  <row align="center" gap={2}>
    <icon name="circle" color="secondary"/>
    **10. November:** Ein gezieltes Perturbationsexperiment, Ergebnisse überprüfen
  </row>
  <row align="center" gap={2}>
    <icon name="circle" color="secondary"/>
    **11. November:** Erkenntnisse zusammenführen, AI-Interaction-Record, Reflexion und 5-Minuten-Video fertigstellen
  </row>
</box>

Da laut Aufgabenstellung ein Paar mit GenAI und das andere unabhängig davon arbeitet, sollten beide Paare dieselbe übergeordnete Forschungsfrage verfolgen, aber ihre Analysen separat entwickeln.

---

[Later-stage recommendation omitted.]

Occlusion und Positionsrobustheit behalten wir als Erweiterungen, falls die ersten Ergebnisse nicht ausreichend aufschlussreich sind.

---

## 3. User | 2026-11-08T16:01:35.805Z

Message ID: `65ba4680-3eac-47eb-ac1e-7f7d7d80e3a8`

we want to do confidence analysis which methods fit the dataset and task at hand

---

## 4. Assistant | 2026-11-08T16:01:49.027Z

Message ID: `7568cd3b-b800-485f-b732-fc4acb4b7500`

For BloodMNIST, I’d focus on confidence as a **behavior**, not just whether each model is well calibrated. I’ll narrow this to methods that work with your eight class probabilities and can produce meaningful visual findings for Phase I.

---

## 5. Assistant | 2026-11-08T16:02:00.669Z

Message ID: `be568d75-8024-4779-a6c0-e66bbb645f00`

For your **BloodMNIST ResNet vs. ViT project**, I would focus on understanding **when the models are confident, whether that confidence is justified, and how their confidence changes under different conditions**.

This fits Phase I particularly well because you have access to all eight class probabilities, without needing to inspect model internals.

My suggested research question is:

**How does confidence reflect correctness, class ambiguity, and prediction stability in ResNet and ViT on BloodMNIST?**

## 1. Recommended confidence-analysis methods

| Method | What it reveals | Priority |
|---|---|---|
| Confidence distributions | How confident are correct vs. incorrect predictions? | Essential |
| Reliability diagrams | Does 90% confidence correspond to roughly 90% accuracy? | Essential |
| High-confidence error analysis | Which mistakes do the models make with high certainty? | Essential |
| Class-wise confidence | Are certain blood-cell classes associated with unreliable confidence? | High |
| Model disagreement analysis | When models disagree, which one is more confident, and is either correct? | High |
| Confidence under perturbations | Does confidence remain stable when images are modified? | High |
| Prediction entropy / top-2 margin | How is probability distributed across competing classes? | Medium |
| Risk–coverage curves | Can confidence identify predictions likely to be incorrect? | Medium |

I would not attempt all eight independently. Instead, I would combine them into three connected experiments.

## Experiment 1 — Is model confidence trustworthy?

Start with each model's maximum predicted class probability:

\[
C(x)=\max_k P(y=k\mid x)
\]

For every image, record the confidence and whether the prediction was correct.

### A. Confidence distributions

<Chart content={{"chartType":"bar","meta":{"title":"Illustration: confidence distributions","description":"Hypothetical proportions of correct and incorrect examples; not measured BloodMNIST results."},"xKey":"confidence","series":[{"dataKey":"correct","label":"Correct predictions","valueSuffix":"%"},{"dataKey":"incorrect","label":"Incorrect predictions","valueSuffix":"%"}],"yAxisMin":0,"data":[{"confidence":"0.5–0.6","correct":4,"incorrect":18},{"confidence":"0.6–0.7","correct":6,"incorrect":23},{"confidence":"0.7–0.8","correct":10,"incorrect":22},{"confidence":"0.8–0.9","correct":20,"incorrect":20},{"confidence":"0.9–1.0","correct":60,"incorrect":17}]}}/>

<caption>Illustrative data showing how the two distributions could differ.</caption>

Investigate whether incorrect predictions tend to have lower confidence, whether some mistakes are made with nearly 100% confidence, and whether ResNet and ViT have different distributions.

**Key insight:** A model making fewer errors can still be worse at expressing uncertainty about the errors it makes.

### B. Reliability diagrams (calibration)

<box gap={2}>
  <svg viewBox="0 0 340 218" width="100%" xmlns="http://www.w3.org/2000/svg">
    {#each [0,0.25,0.5,0.75,1] as t}
      <line x1={47+t*262} y1="181" x2={47+t*262} y2="20" stroke="currentColor" opacity={0.1}/>
      <line x1="47" y1={181-t*161} x2="309" y2={181-t*161} stroke="currentColor" opacity={0.1}/>
      <text x={47+t*262} y="196" fontSize="9" textAnchor="middle" fill="currentColor">{t.toFixed(2)}</text>
      <text x="40" y={184-t*161} fontSize="9" textAnchor="end" fill="currentColor">{t.toFixed(2)}</text>
    {/each}
    <line x1="47" y1="181" x2="309" y2="181" stroke="currentColor" opacity="0.7"/>
    <line x1="47" y1="20" x2="47" y2="181" stroke="currentColor" opacity="0.7"/>
    <line x1="47" y1="181" x2="309" y2="20" stroke="currentColor" strokeDasharray="5 4" opacity="0.55"/>
    <polyline points="112,145 164,120 216,94 269,71 295,36" fill="none" stroke="#0D9488" strokeWidth="2.6" strokeLinecap="round" strokeLinejoin="round"/>
    {#each [[112,145],[164,120],[216,94],[269,71],[295,36]] as p}
      <circle cx={p[0]} cy={p[1]} r="3.5" fill="#0D9488"/>
    {/each}
    <text x="179" y="215" textAnchor="middle" fontSize="11" fill="currentColor">Mean predicted confidence</text>
    <text x="12" y="105" textAnchor="middle" fontSize="11" transform="rotate(-90 12 105)" fill="currentColor">Observed accuracy</text>
    <text x="185" y="36" fontSize="10" fill="currentColor" opacity="0.75">Perfect calibration</text>
    <text x="165" y="133" fontSize="10" fill="#0D9488">Example model</text>
  </svg>
  <caption>Illustrative reliability diagram. The dashed diagonal represents perfect calibration; the solid curve represents hypothetical overconfidence.</caption>
</box>

For example, take all images that received approximately 80% confidence. If only 60% were classified correctly, the model is overconfident in that group.

This is a standard approach to evaluating probability calibration. <Cite ref="turn942558search0"/>

**For BloodMNIST:** Use about 5–10 confidence bins, show the number of images per bin, and avoid strong conclusions from sparsely populated bins. With 3,421 test images and relatively few errors, low-confidence bins may contain few observations.

A calibration measure such as ECE can accompany the plot, but should not replace it.

## Experiment 2 — When and why is confidence misleading?

This is where your investigation becomes more interesting than a standard performance report.

### A. High-confidence mistakes

Collect cases in which a model is incorrect but reports, for example, more than 90% confidence.

<box border radius="lg" padding={3} gap={2}>
  <text weight="medium">Example comparison (hypothetical)</text>
  <grid columns={2} gap={3}>
    <grid-item>
      <AsyncImage query="BloodMNIST monocyte single purple white blood cell cropped microscopy square" aspectRatio="1:1"/>
      <text color="secondary" size="xs">True: Monocyte</text>
      <text size="sm">ResNet: Lymphocyte (96%)</text>
    </grid-item>
    <grid-item>
      <AsyncImage query="BloodMNIST lymphocyte microscopic single round purple white blood cell square" aspectRatio="1:1"/>
      <text color="secondary" size="xs">True: Lymphocyte</text>
      <text size="sm">ViT: Monocyte (94%)</text>
    </grid-item>
  </grid>
  <caption>Illustrative images and predictions, not actual model outputs.</caption>
</box>

Then investigate whether certain cell-type pairs are frequently confused, whether high-confidence mistakes share visual properties, and whether the other model gets those same images correct.

This is particularly useful with BloodMNIST because some classes can have overlapping visual characteristics.

### B. Class-wise confidence and calibration

A single reliability diagram may conceal class-dependent behavior.

I would compare:

- Average confidence for correct and incorrect predictions, grouped by true cell class.
- High-confidence error rates for each class.
- Class-specific reliability diagrams, especially for classes with many errors.

For instance, a model might be well calibrated overall but systematically overconfident when identifying immature granulocytes.

Class size matters here. Report sample counts and avoid treating a small number of mistakes as a robust class-wide pattern.

### C. Confidence disagreement between models

For each image, plot ResNet confidence against ViT confidence.

<box gap={2}>
  <svg viewBox="0 0 340 230" width="100%" xmlns="http://www.w3.org/2000/svg">
    <rect x="48" y="17" width="263" height="174" rx="3" fill="currentColor" opacity="0.035"/>
    {#each [0,0.25,0.5,0.75,1] as t}
      <line x1={48+263*t} x2={48+263*t} y1="17" y2="191" stroke="currentColor" opacity="0.1"/>
      <line x1="48" x2="311" y1={191-174*t} y2={191-174*t} stroke="currentColor" opacity="0.1"/>
    {/each}
    <line x1="48" y1="191" x2="311" y2="17" stroke="currentColor" strokeDasharray="4 4" opacity="0.5"/>
    {#each [[0.98,0.96],[0.92,0.95],[0.89,0.88],[0.78,0.86],[0.96,0.51],[0.88,0.44],[0.57,0.94],[0.43,0.91],[0.73,0.69],[0.95,0.89],[0.62,0.77],[0.81,0.9]] as p,i}
      <circle cx={48+263*p[0]} cy={191-174*p[1]} r="4.5" fill={i<4?"#0D9488":i<8?"#EA580C":"#64748b"} opacity="0.85"/>
    {/each}
    <text x="179" y="220" fontSize="11" textAnchor="middle" fill="currentColor">ResNet confidence →</text>
    <text x="12" y="105" fontSize="11" textAnchor="middle" transform="rotate(-90 12 105)" fill="currentColor">ViT confidence →</text>
    <text x="52" y="203" fontSize="10" fill="currentColor">0</text>
    <text x="311" y="203" fontSize="10" textAnchor="end" fill="currentColor">1</text>
    <text x="41" y="22" fontSize="10" textAnchor="end" fill="currentColor">1</text>
  </svg>
  <caption>Conceptual confidence scatterplot, not measured results. Color could encode whether both models are correct, both are wrong, or only one is correct.</caption>
</box>

I would make this interactive: select a point and display the original image, true class, both predictions, and both eight-class probability distributions.

The important distinction is that **confidence disagreement and classification disagreement are not the same thing**. Two models may predict the same class while assigning very different probabilities.

## Experiment 3 — Is confidence stable under image transformations?

This is my favorite extension for your assignment because it investigates confidence *behavior* rather than merely describing distributions.

Take an image, apply a controlled transformation, and measure how the confidence changes.

<grid columns={3} gap={2}>
  <grid-item>
    <AsyncImage query="single BloodMNIST eosinophil stained blood cell micrograph close up square" aspectRatio="1:1"/>
    <text size="xs" textAlign="center" color="secondary">Original</text>
  </grid-item>
  <grid-item>
    <AsyncImage query="single BloodMNIST eosinophil stained blood cell microscope pale low saturation bright image" aspectRatio="1:1"/>
    <text size="xs" textAlign="center" color="secondary">Reduced saturation</text>
  </grid-item>
  <grid-item>
    <AsyncImage query="single BloodMNIST eosinophil stained blood cell micrograph darker high contrast closeup" aspectRatio="1:1"/>
    <text size="xs" textAlign="center" color="secondary">Increased contrast</text>
  </grid-item>
</grid>

You could investigate:

- **Brightness:** Does one model become less confident as an image darkens?
- **Saturation:** Does confidence depend heavily on staining colors?
- **Rotation:** Is the model equally confident when the same cell is rotated?
- **Blur:** Does confidence decrease gradually when image detail disappears?

A particularly revealing behavior is **confidence remaining high after the predicted class changes**.

For example, a model could predict a neutrophil with 97% confidence, then after a small brightness change predict a monocyte with 95% confidence.

That would suggest a form of confident prediction instability.

For analysis, measure both the probability assigned to the *originally predicted class* and the confidence of the *new top prediction*. Tracking only maximum confidence could conceal a class flip.

I would begin with brightness and saturation, because blood-cell microscopy relies heavily on image appearance and staining. Use modest transformations first to avoid generating visually implausible samples.

## 2. Two useful additional measures

Since you have all eight probabilities, you are not limited to the maximum probability.

| Measure | Definition | Interpretation |
|---|---|---|
| Top-2 margin | \(p_{(1)}-p_{(2)}\) | How close is the second-best class? |
| Predictive entropy | \(-\sum_{k=1}^{8}p_k\log p_k\) | How spread out is the probability distribution? |

For example:

<box border radius="lg" padding={3} gap={3}>
  <box gap={1}>
    **Model A**

    <text color="secondary" size="xs">Top two probabilities: 0.55 and 0.42</text>
    <row height="14px" gap="2px">
      <box background="#0D9488" flex={55} radius={{topLeft:"sm",bottomLeft:"sm"}}/>
      <box background="#F59E0B" flex={42}/>
      <box background="surface-tertiary" flex={3} radius={{topRight:"sm",bottomRight:"sm"}}/>
    </row>
    <text size="xs">Top-2 margin: 0.13 — competing predictions</text>
  </box>
  <box gap={1}>
    **Model B**

    <text color="secondary" size="xs">Top two probabilities: 0.95 and 0.02</text>
    <row height="14px" gap="2px">
      <box background="#0D9488" flex={95} radius={{topLeft:"sm",bottomLeft:"sm"}}/>
      <box background="#F59E0B" flex={2}/>
      <box background="surface-tertiary" flex={3} radius={{topRight:"sm",bottomRight:"sm"}}/>
    </row>
    <text size="xs">Top-2 margin: 0.93 — one dominant prediction</text>
  </box>
  <caption>Illustrative probability distributions.</caption>
</box>

Entropy and margin are useful for examining *how* the models distribute their uncertainty, although they should not be interpreted as independent estimates of the probability of being correct.

## 3. Practical experiment design for BloodMNIST

I would use the official splits like this:

| Data | Images | Purpose |
|---|---:|---|
| Training | 11,959 | Explore class distributions and generate hypotheses |
| Validation | 1,712 | Choose analysis settings or fit optional calibration methods |
| Test | 3,421 | Final confidence analysis and model comparison |

For both models, save the same information for every image: sample ID, true label, eight probabilities, predicted class, confidence, entropy, margin, and correctness.

One important consideration: the supplied ResNet and ViT use different preprocessing and likely different training procedures. Therefore, observed differences cannot automatically be attributed to CNN versus Transformer architecture.

If you want to include calibration improvement as an optional extension, **temperature scaling** is a simple way to adjust probabilities without retraining the model. Fit it on validation logits and evaluate it on the untouched test set. <Cite ref="turn942558search0"/>

## 4. What I would actually implement for Phase I

Given the November 11 midpoint deadline, I recommend three deliverables:

<box gap={3}>
  <row align="start" gap={2}>
    <icon name="check-circle-2" color="success" size="lg"/>
    <box flex="1" gap={1}>
      **1. Confidence and calibration overview**

      Confidence histograms, reliability diagrams, correct-vs-incorrect confidence distributions, and simple calibration statistics.
    </box>
  </row>
  <row align="start" gap={2}>
    <icon name="check-circle-2" color="success" size="lg"/>
    <box flex="1" gap={1}>
      **2. High-confidence error explorer**

      An interactive gallery of mistakes with filters for confidence, true label, model, and agreement. This is likely to produce the most interesting qualitative findings.
    </box>
  </row>
  <row align="start" gap={2}>
    <icon name="check-circle-2" color="success" size="lg"/>
    <box flex="1" gap={1}>
      **3. Confidence stability experiment**

      Choose the most interesting error group from the gallery and systematically change brightness or saturation across multiple examples. Compare the two models' confidence responses.
    </box>
  </row>
</box>

Risk–coverage curves would be an excellent extra visualization if time allows. They test whether rejecting lower-confidence predictions actually reduces the remaining error rate. This connects confidence analysis to the practical usefulness of uncertainty estimates. <Cite ref="turn942558search2"/>

**The story I would aim for is:** First establish whether confidence is reliable overall; then discover where it fails, which classes or images are affected, and whether those failures persist under controlled image changes.

[Later-stage recommendation omitted.]


---

## 6. User | 2026-11-08T16:35:33.698Z

Message ID: `92a96c5d-c8bd-4761-860f-ce3e1c0bcba7`

how would you suggest we investigate the high error samples?

---

## 7. User | 2026-11-08T16:35:44.433Z

Message ID: `c4e0cbbd-a7a0-4582-8e03-a75d32bab012`

sry the high confidence but error samples i mean

---

## 8. Assistant | 2026-11-08T16:36:02.448Z

Message ID: `6c816056-17d8-4631-9d88-c4a1ad5c8ea3`

I would investigate **high-confidence mistakes as a distinct group of images** and try to understand what makes the models confidently choose the wrong class.

For BloodMNIST, I think the most interesting question is:

**Do high-confidence errors share visual characteristics, and do ResNet and ViT make these mistakes for the same reasons?**

Rather than just showing the worst mistakes, I would approach this as a sequence of experiments.

## 1. Identify the high-confidence errors

Define a high-confidence mistake as:

\[
\hat y\neq y_{\text{true}}
\quad\text{and}\quad
\max_k p_k\geq 0.9
\]

Start with 90%, but also inspect the top 20–50 most confident errors if there are too few examples.

Separate images into four groups:

| Group | ResNet | ViT | Why interesting? |
|---|---|---|---|
| A | Correct | Correct | Control images |
| B | Wrong | Correct | ResNet-specific failures |
| C | Correct | Wrong | ViT-specific failures |
| D | Wrong | Wrong | Shared difficult cases |

For group D, distinguish whether both models predict the same wrong class or different wrong classes.

## 2. Build an interactive error gallery

This would be my first major visualization.

<box border radius="lg" padding={3} gap={3}>
  <row align="center" justify="between">
    **High-confidence error explorer**
    <badge>Mockup</badge>
  </row>
  {@body const [errorGroup,setErrorGroup]=DIL.useState("all")}
  {@body const [minConfidence,setMinConfidence]=DIL.useState(90)}
  <box gap={1}>
    <label>Model behavior</label>
    <radio-group direction="col" value={errorGroup} onChange={setErrorGroup}>
      <radio value="all">All high-confidence errors</radio>
      <radio value="resnet">ResNet wrong, ViT correct</radio>
      <radio value="vit">ViT wrong, ResNet correct</radio>
      <radio value="both">Both wrong</radio>
    </radio-group>
  </box>
  <box gap={1}>
    <row justify="between" align="center">
      <label>Minimum confidence</label>
      <text weight="medium" tabularNums>{minConfidence}%</text>
    </row>
    <slider min={70} max={99} step={1} value={minConfidence} onChange={setMinConfidence}/>
  </box>
  <box background="surface-secondary" radius="md" padding={3} gap={1}>
    <row align="center" gap={2}>
      <icon name="image" color="secondary"/>
      <text weight="medium" size="sm">Filtered image gallery</text>
    </row>
    <text color="secondary" size="xs">After inference, this area would show real BloodMNIST samples matching the selected group and confidence threshold, with predictions and all eight class probabilities.</text>
    <text color="secondary" size="xs">Current filter: {errorGroup==="all"?"All errors":errorGroup==="resnet"?"ResNet-only errors":errorGroup==="vit"?"ViT-only errors":"Shared errors"}, ≥{minConfidence}%.</text>
  </box>
</box>

For each image, show the true class, both predictions, both confidence values, and ideally the complete probability distribution.

We can then examine whether similar-looking images appear repeatedly.

## 3. Find systematic confusion patterns

Instead of investigating every mistake independently, group them by **true class → incorrectly predicted class**.

For example:

- Lymphocyte → Monocyte
- Immature granulocyte → Neutrophil
- Eosinophil → Neutrophil

These are hypotheses to investigate, not confirmed error patterns.

For each pair, calculate:

- How many errors occur?
- What fraction of those errors have confidence ≥90%?
- Are both models affected?
- Are errors concentrated in particular visual subgroups?

I would visualize this with a confusion heatmap that shows the number of *high-confidence* errors rather than all errors.

Importantly, compare these counts with the total number of examples in each true class. Otherwise, a common class could look problematic simply because it has more samples.

## 4. Compare mistakes against similar correct samples

This is probably the most important step for understanding the behavior.

Suppose ResNet confidently classifies some lymphocytes as monocytes.

I would compare three groups:

<grid columns={3} gap={2}>
  <grid-item>
    <AsyncImage query="BloodMNIST lymphocyte microscope isolated purple round nucleus light blue cytoplasm cell" aspectRatio="1:1"/>
    <text weight="medium" size="xs">Correct lymphocytes</text>
    <text size="2xs" color="secondary">What do typical correctly classified examples look like?</text>
  </grid-item>
  <grid-item>
    <AsyncImage query="BloodMNIST monocyte cell large irregular purple nucleus microscopic hematology stain" aspectRatio="1:1"/>
    <text weight="medium" size="xs">Misclassified lymphocytes</text>
    <text size="2xs" color="secondary">What features could explain the wrong prediction?</text>
  </grid-item>
  <grid-item>
    <AsyncImage query="BloodMNIST monocyte cytology stained cell irregular kidney shaped nucleus blue cytoplasm" aspectRatio="1:1"/>
    <text weight="medium" size="xs">Correct monocytes</text>
    <text size="2xs" color="secondary">Do the mistakes resemble the predicted class?</text>
  </grid-item>
</grid>
<caption>Illustrative microscopy images, not selected BloodMNIST error samples.</caption>

This comparison lets us formulate a concrete explanation such as:

*The incorrectly classified lymphocytes tend to have a larger apparent cell area or an irregular-looking nucleus, making them visually more similar to monocytes.*

We would then test that hypothesis, rather than simply claiming that these images are difficult.

## 5. Investigate which image properties distinguish the errors

BloodMNIST consists of small 28×28 RGB images. We can calculate some simple image characteristics without using the internal model representations.

| Property | What to investigate |
|---|---|
| Mean brightness | Are confidently misclassified images darker or brighter? |
| Saturation | Do errors have unusual staining intensity? |
| Color distribution | Do certain color patterns occur more often in mistakes? |
| Contrast | Are misclassified cells less visually distinct? |
| Spatial structure | Are errors more common for cells near image boundaries? |
| Image similarity | Do mistakes resemble typical images of the predicted class? |

We could visualize each feature as a distribution for correct and incorrect predictions.

However, we should avoid overinterpreting global image features. For example, a lower mean brightness does not establish that the cell nucleus is darker. To make claims about cell shape or nucleus size, we would need reliable measurements or careful visual annotation.

## 6. Experimentally modify the mistaken images

Once we identify a common characteristic, we can test whether changing it affects the predictions.

For example, suppose we suspect the model is overly sensitive to staining intensity.

Take a set of confidently misclassified images and systematically modify their saturation.

<Chart content={{"chartType":"line","meta":{"title":"Example: probability of the wrong class vs. saturation","description":"Hypothetical response of two models, not real experimental results."},"xKey":"saturation","series":[{"dataKey":"resnet","label":"ResNet","valueSuffix":"%"},{"dataKey":"vit","label":"ViT","valueSuffix":"%"}],"yAxisMin":0,"yAxisMax":100,"data":[{"saturation":"50%","resnet":38,"vit":63},{"saturation":"75%","resnet":70,"vit":71},{"saturation":"100%","resnet":96,"vit":82},{"saturation":"125%","resnet":98,"vit":86},{"saturation":"150%","resnet":99,"vit":90}]}}/>

The key question would be:

**Does correcting a suspected image characteristic make the model change its prediction toward the true class?**

For this, track both the probability assigned to the original incorrect class and the probability assigned to the true class.

I would also test the same transformations on correctly classified control images, to see whether any changes are specific to the error group.

## 7. Occlusion analysis: Where does the wrong confidence come from?

A second powerful experiment would be to cover small regions of each image and measure the change in probability assigned to the incorrect class.

<grid columns={2} gap={3}>
  <grid-item>
    <AsyncImage query="single stained lymphocyte round purple nucleus microscope blood cell close up square" aspectRatio="1:1"/>
    <text color="secondary" size="xs" textAlign="center">Original cell</text>
  </grid-item>
  <grid-item>
    <box radius="lg" clip aspectRatio="1">
      <svg viewBox="0 0 140 140" width="100%">
        <rect width="140" height="140" fill="#efcdd5"/>
        <circle cx="70" cy="70" r="47" fill="#ad94bd"/>
        <path d="M47 54 C57 28 91 34 100 64 C106 94 73 112 50 91 C38 80 35 66 47 54" fill="#59386f"/>
        {#each [0,1,2,3,4] as i}
          {#each [0,1,2,3,4] as j}
            <rect x={i*28} y={j*28} width="28" height="28" fill="#E76F51" opacity={((i===2&&j===2)||(i===2&&j===1))?0.65:((i+j)%3===0?0.23:0.06)} stroke="#ffffff" strokeWidth="0.5"/>
          {/each}
        {/each}
      </svg>
    </box>
    <text color="secondary" size="xs" textAlign="center">Illustrative occlusion sensitivity</text>
  </grid-item>
</grid>

This is especially interesting because it can be done in Phase I without looking at model weights.

For every image, slide a small occluding patch across the image and record the change in the incorrectly predicted class probability.

Then compare heatmaps for:

- High-confidence incorrect predictions.
- Correct predictions of the same true class.
- The same images evaluated by the other model.

**Important:** An occlusion map shows which regions influence the output when altered. It does not prove that the model literally attends to those regions, and masking introduces artificial image content.

---

## What I would actually prioritize

I would organize the investigation around three questions:

<box gap={3}>
  <row align="start" gap={3}>
    <box background="surface-secondary" radius="lg" padding={2}>
      <icon name="images" size="lg"/>
    </box>
    <box flex="1" gap={1}>
      **1. Which images are confidently misclassified?**

      Find the mistakes, group them by class confusion, and compare ResNet against ViT.
    </box>
  </row>
  <row align="start" gap={3}>
    <box background="surface-secondary" radius="lg" padding={2}>
      <icon name="scan-eye" size="lg"/>
    </box>
    <box flex="1" gap={1}>
      **2. What distinguishes them from correctly classified images?**

      Compare visual examples, color distributions, brightness, contrast, and possibly morphology.
    </box>
  </row>
  <row align="start" gap={3}>
    <box background="surface-secondary" radius="lg" padding={2}>
      <icon name="sliders-horizontal" size="lg"/>
    </box>
    <box flex="1" gap={1}>
      **3. Can we reproduce or reverse the behavior?**

      Use targeted perturbations and possibly occlusion to see whether the suspected characteristics actually affect confidence.
    </box>
  </row>
</box>

For the midpoint submission, I would focus on the first two and implement one well-chosen perturbation experiment for the most interesting error group.

The strongest outcome would not be simply *"ResNet makes more confident mistakes than ViT."*

It would be something like:

*"We found that ResNet makes disproportionately many high-confidence errors on a particular cell-type confusion. These images differ systematically from correctly classified examples in a measurable visual characteristic, and changing that characteristic causes predictable changes in the model's output. ViT shows a different response."*

That is exactly the kind of **systematic, hypothesis-driven model behavior analysis** your assignment is looking for.
