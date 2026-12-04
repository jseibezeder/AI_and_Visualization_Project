AI-aided pair: Viktor Szolga (K12219271) and Tobias Halmdienst (k12215223).

# Building the baseline, confidence analysis and reusable prediction caches

Source: Pi session `2026-11-08T15-35-04-734Z_01a1bbcc-831d-7606-b8b9-39e0f088b856`.

Selected Phase I user turns and their assistant text replies, in session order. Tool calls, tool-result payloads and private reasoning are not rendered.

User and assistant text is reproduced from the source records. Historical results reflect the stage at which each message was written.

---

## 1. User | 2026-11-08T15:35:07.604Z

Message ID: `eab496e6`

checke das repo https://github.com/jseibezeder/AI_and_Visualization_Project mach einen neuen branch von main namens HeuVik2 und schaue dass das dataset und models dort sind. dann schreibe ein ipynb dass die model predictions holt schreibe kurzen leich zu verstehenden code

---

## 2. Assistant | 2026-11-08T15:35:27.368Z

Message ID: `b9d320c9`

Ich schaue mir das Repo, die vorhandenen Daten und Modelle an. Dann erstelle ich `HeuVik2` von `main` und ein möglichst kurzes, verständliches Notebook für die Predictions.


---

## 3. User | 2026-11-08T15:40:40.842Z

Message ID: `eba7af76`

do not write any clutter stuff i just want the main the data and a working ipynb with minimal code to achieve what we want and otherwise only markdown headers. and then pls execute it so we get the predictions

---

## 4. Assistant | 2026-11-08T15:43:11.852Z

Message ID: `963420ef`

Verstanden: nur ein schlankes Notebook mit Markdown-Überschriften und minimalem Code. Ich lasse die vorhandenen Dateien unverändert und führe beide Modelle aus, um die Predictions zu speichern.


---

## 5. Assistant | 2026-11-08T15:53:31.578Z

Message ID: `3fe007ea`

Erledigt und auf **`HeuVik2`** gepusht, ausgehend von `main`.

- Dataset und beide Modelle vorhanden und geprüft.
- [`predictions.ipynb`](https://github.com/jseibezeder/AI_and_Visualization_Project/blob/HeuVik2/predictions.ipynb): minimaler Code, nur Markdown-Überschriften, erfolgreich ausgeführt.
- Sechs CSVs unter `predictions/`: beide Modelle für Train, Validation und Test.

**Test-Accuracy:** ResNet18 **95,79 %**, ViT **96,99 %**. Keine zusätzlichen Hilfsdateien.

---

## 6. User | 2026-11-08T15:53:52.606Z

Message ID: `c8df86fd`

hast dud ie predictions schon gemacht?

---

## 7. Assistant | 2026-11-08T15:53:55.641Z

Message ID: `a302731d`

Ja, beide Modelle wurden vollständig ausgeführt. Die Predictions für **Train, Validation und Test** liegen als sechs CSV-Dateien unter `predictions/` auf Branch **`HeuVik2`**.

---

## 8. User | 2026-11-08T15:58:19.797Z

Message ID: `4f7dcf9c`

ok gut. mach ein weiteres notebook, stability_analysis.ipynb und gib experiment 2 stability correctness and class-specific responses from HeuVik into it. you need code that does the same thing (but simplest possible way to achive it) the notebook should include the code to run the experiment and the plots afterwards. i want to change up the experiment such that we have 10 points for each operation and we only use the operations, rotation, translation, brightness, blur, noise, and the 3 green red and blue scales

---

## 9. Assistant | 2026-11-08T15:58:33.624Z

Message ID: `88266b19`

Ich schaue mir Experiment 2 auf `HeuVik` an und übernehme es vereinfacht in `stability_analysis.ipynb` — mit genau zehn Werten pro gewünschter Operation und den anschließenden Plots.


---

## 10. Assistant | 2026-11-08T16:00:23.856Z

Message ID: `d932740a`

Ich behalte die 320 Testbilder (40 je Klasse), die drei Noise-Wiederholungen und die ursprünglichen Metriken bei. Für zehn Translation-Werte innerhalb von ±3 Pixeln nutze ich auch Subpixel-Verschiebungen. Das Notebook enthält die Ausführung, Stabilitäts- und Korrektheitskurven, Klassen-Heatmaps und Bildbeispiele.


---

## 11. User | 2026-11-08T16:08:07.493Z

Message ID: `d863991e`

oh and make sure to store everything we need if we later want to do confidence analysis

---

## 12. Assistant | 2026-11-08T16:08:28.461Z

Message ID: `ef44600e`

Ja — gespeichert werden die vollständigen acht Klassenwahrscheinlichkeiten, nicht nur die vorhergesagte Klasse: für beide Modelle, jedes Bild, jede Transformationsstufe und jede Noise-Wiederholung. Dazu kommen Original-Predictions, echte Labels, Bild-IDs, Stufen und Seed. Damit sind spätere Confidence-, Entropie- und Kalibrierungsanalysen möglich.


---

## 13. Assistant | 2026-11-08T16:09:33.367Z

Message ID: `22ed2d9d`

Ich speichere zusätzlich die **rohen Logits**, auch für die unveränderten Bilder. So bleiben später auch Temperature Scaling und Analysen sehr kleiner Wahrscheinlichkeiten möglich. Ich führe die ergänzte Version jetzt aus; alle Daten landen in einer einzigen NPZ-Datei.


---

## 14. Assistant | 2026-11-08T16:16:56.206Z

Message ID: `5ce2f47f`

Erledigt und auf **`HeuVik2`** gepusht:

- `stability_analysis.ipynb`: vollständig ausgeführt, acht Operationen mit je zehn Stufen und 18 eingebetteten Plots.
- `predictions/stability.npz`: sämtliche Klassenwahrscheinlichkeiten und rohen Logits, inklusive Originalwerten, Labels, Bild-IDs, Transformationsstufen und einzelnen Noise-Wiederholungen — für spätere Confidence-Analysen.

---

## 15. User | 2026-11-08T16:26:29.446Z

Message ID: `0fe1bc88`

ok create another ipynb named confidence analysis. here we want a reliability plot showing both models. two confidence stacked bar charts (stacked by class) showing both models once for all correct and once for all incorrect examples. once a similar analysis to the stability analysis but for how the confidence changes with transformation. and an extraction of the high confidence wrong examples for each model such that we can do further analysis on this. additionally i want a confidence disagreement between models plot showing resnet confidence vs vit confidence. and a predictive entropy analysis, think of a useful visualization. do everything on HeuVik2, write the code simlarly to the other notebooks you have just written

---

## 16. Assistant | 2026-11-08T16:28:29.943Z

Message ID: `ebe2baba`

Ich erstelle `confidence_analysis.ipynb` auf `HeuVik2`, im gleichen schlanken Stil. Die Auswertung nutzt den vollständigen Testsplit; für Transformationen die gespeicherten Stability-Ergebnisse. „High confidence wrong“ setze ich zunächst auf **≥ 99 %**, mit leicht änderbarem Grenzwert.


---

## 17. Assistant | 2026-11-08T16:29:23.600Z

Message ID: `9c2bb4f2`

Erledigt, ausgeführt und auf **`HeuVik2`** gepusht.

`confidence_analysis.ipynb` enthält alle gewünschten Analysen mit **14 eingebetteten Plots**.

High-confidence-Fehler (**≥ 99 %**, änderbar):
- ResNet18: **47**
- ViT: **20**

Unter `predictions/high_confidence_wrong_*.npz` sind Bilder, IDs, Labels und vollständige Wahrscheinlichkeiten für weitere Analysen gespeichert.

---

## 18. User | 2026-11-08T16:41:31.898Z

Message ID: `cd9b37f7`

the following is only for the high confidence error group: can you check the intersection

percentage of the high confidence errors of the 2 models as well. also group: true class ->

incorrectly predicted class and check if errors are concentrated in one such grouping. additionally

find similar images that were classified correctly and visualize a vew examples, such that we can

build a hypothesis we can later investigate.



BloodMNIST consists of small 28×28 RGB images. We can calculate some simple image characteristics without using the internal model representations.

Property    What to investigate

Mean brightness    Are confidently misclassified images darker or brighter?

Saturation    Do errors have unusual staining intensity?

Color distribution    Do certain color patterns occur more often in mistakes?

Contrast    Are misclassified cells less visually distinct?

Spatial structure    Are errors more common for cells near image boundaries?

Image similarity    Do mistakes resemble typical images of the predicted class?



We could visualize each feature as a distribution for correct and incorrect predictions.

6. Experimentally modify the mistaken images

Once we identify a common characteristic, we can test whether changing it affects the predictions.



For example, suppose we suspect the model is overly sensitive to staining intensity.



Take a set of confidently misclassified images and systematically modify their saturation.



A second powerful experiment would be to cover small regions of each image and measure the change in probability assigned to the incorrect class.

---

## 19. Assistant | 2026-11-08T16:41:40.931Z

Message ID: `46c58cfb`

Ich ergänze das Confidence-Notebook gezielt für die ≥99%-Fehler: Überschneidung, True→Predicted-Gruppen, einfache Bildmerkmale und ähnliche korrekt klassifizierte Bilder. Dazu kommen ein Sättigungs-Sweep und kleine Occlusion-Tests, um erste Hypothesen zu prüfen — ohne die Bildmerkmale als biologische Zellmerkmale zu interpretieren.


---

## 20. Assistant | 2026-11-08T16:46:24.049Z

Message ID: `5308d6b7`

Erste Ergebnisse: **8 Fehlerbilder sind gemeinsam** — 17,0 % der ResNet-Fehler und 40,0 % der ViT-Fehler. Beide Modelle sagen dort jeweils dieselbe falsche Klasse voraus.

Die Fehler häufen sich bei Verwechslungen mit **immature granulocytes**. Sättigungsänderungen korrigieren einige Fehler, machen aber auch zuvor korrekte Vergleichsbilder falsch. Das spricht für eine prüfbare Sensitivitäts-Hypothese, noch nicht für eine Verbesserung.


---

## 21. Assistant | 2026-11-08T16:46:38.036Z

Message ID: `0cbbe7f7`

Updated and executed `confidence_analysis.ipynb` on **HeuVik2**, then pushed.

**Findings**
- **8 shared errors:** 17.0% of ResNet’s, 40.0% of ViT’s; Jaccard overlap **13.6%**. Both predict the same wrong class for all eight.
- Largest confusion groups:
  - ResNet: immature granulocytes → neutrophil, **10/47**.
  - ViT: neutrophil → immature granulocytes, **6/20**.
- Correct-class-matched comparisons show modest appearance differences: ResNet errors have higher mean blue; ViT errors are brighter.

Added feature distributions, similar correctly classified examples, saturation experiments and occlusion maps. Saturation sometimes corrects errors **but also damages correct controls**, so these remain exploratory hypotheses.

All results are saved in `predictions/high_confidence_error_analysis.npz`.

---

## 22. User | 2026-11-08T16:49:09.022Z

Message ID: `297402f2`

hm, why do we only have so few samples? is this because the test set is so small? or did we just use a subset?

---

## 23. Assistant | 2026-11-08T16:49:14.152Z

Message ID: `0374dde4`

We used the **entire test set: 3,421 images**, not a subset.

The small groups come from filtering for predictions that are **both wrong and ≥99% confident**:

| Model | All incorrect | Incorrect with ≥99% confidence |
|---|---:|---:|
| ResNet18 | 144 | 47 |
| ViT | 103 | 20 |

Only the **transformation/stability experiment** used a balanced subset of **320 images**.

We could lower the confidence threshold to 95% to get larger error groups, while keeping the test split unchanged.

---

## 24. User | 2026-11-08T16:49:29.900Z

Message ID: `6f579407`

ah yes right maybe le't do 90 % confidence and rerun it

---

## 25. Assistant | 2026-11-08T16:49:36.995Z

Message ID: `a01ee91d`

Ich setze die Schwelle auf **90 %** und führe das gesamte Confidence-Notebook inklusive Vergleichen, Sättigungs- und Occlusion-Tests erneut aus.


---

## 26. Assistant | 2026-11-08T16:51:06.572Z

Message ID: `899eaecb`

Done — reran everything at **≥90% confidence** and pushed to **HeuVik2**.

| High-confidence errors | Count |
|---|---:|
| ResNet18 | **88** |
| ViT | **52** |
| Shared | **24** |

Overlap: **27.3%** of ResNet’s errors, **46.2%** of ViT’s; Jaccard **20.7%**.

All plots, comparisons, saturation/occlusion experiments and saved exports are updated.

---

## 27. User | 2026-11-08T16:52:19.023Z

Message ID: `6bed1466`

ok do not use the stacked bar charts but the chart style used in the HeuVik branch for the top class confidence. and thus aggregate it so we have 2 plots one for correct and 1 for incorrect predictions

---

## 28. Assistant | 2026-11-08T16:52:50.833Z

Message ID: `3dcaf159`

Ich ersetze die gestapelten Balken durch die überlagerten Linien-Histogramme aus `HeuVik`: genau zwei Plots, einer für korrekte und einer für falsche Predictions, jeweils mit beiden Modellen und über alle Klassen aggregiert.


---

## 29. Assistant | 2026-11-08T16:53:26.823Z

Message ID: `0f0915ec`

Done and pushed to **HeuVik2**. Replaced the stacked bars with HeuVik-style overlaid step histograms:

- One plot for **all correct predictions**
- One for **all incorrect predictions**

Each combines all classes and shows both models. Plots regenerated; everything else is unchanged.

---

## 30. User | 2026-11-08T16:55:21.398Z

Message ID: `c1ab20b5`

for the occlusion why do we only have a few examples i believe some aggregated effect per class and model would be more interesting to investigate

---

## 31. Assistant | 2026-11-08T16:55:58.103Z

Message ID: `78210e2e`

Die Occlusion wurde bereits für **alle 88 ResNet- und 52 ViT-Fehlerbilder** berechnet; gezeigt wurden nur drei Beispiele pro Modell.

Ich ergänze Heatmaps pro **wahrer Klasse und Modell**: mittlere vorzeichenbehaftete und absolute Wahrscheinlichkeitsänderung sowie den Anteil korrigierter Fehler pro Patch. Die Bildanzahl steht jeweils dabei — manche Klassen haben nur ein Bild, Platelets keines.

---

## 32. Assistant | 2026-11-08T16:57:32.518Z

Message ID: `cbb7626c`

Occlusion already covered **all 88 ResNet and 52 ViT high-confidence errors**; only a few examples were displayed.

I added aggregated heatmaps **per true class and model** showing:
- Mean probability drop for the original wrong class
- Mean absolute probability change
- Fraction corrected by occluding each patch

Each shows its sample count; empty classes are marked explicitly. Updated notebook and saved aggregates are pushed to **HeuVik2**.

---

## 33. User | 2026-11-08T17:01:18.680Z

Message ID: `38cdc25f`

ok we also have a resnet 50 can you extend all the predictions the stability and the confidence by adding the resnet 50 the weights are in weights_bloodmnist for the weights use the first 1 always i.e. resnet18_224_1 and resnet50_28_1 and the vit as before

---

## 34. Assistant | 2026-11-08T17:01:27.239Z

Message ID: `9a419860`

Ich erweitere alle drei Notebooks auf **ResNet18 (`resnet18_224_1`)**, **ResNet50 (`resnet50_28_1`)** und den bisherigen ViT. Dabei prüfe ich die passende Architektur und Vorverarbeitung, berechne die Predictions neu und passe Vergleiche, Stabilitäts- und Confidence-Auswertungen auf drei Modelle an.


---

## 35. User | 2026-11-08T17:06:21.473Z

Message ID: `c85c83ca`

keep the code as short as possible as always

---

## 36. Assistant | 2026-11-08T17:07:33.558Z

Message ID: `26391c23`

Ja — ich halte die Notebooks eigenständig und den Code knapp, ohne zusätzliche Hilfsmodule. Wichtig ist nur die korrekte Unterscheidung: ResNet18 nutzt hier die 224er-Architektur mit Nearest-Neighbor-Resize, ResNet50 die 28er-Architektur.


---

## 37. Assistant | 2026-11-08T17:08:59.214Z

Message ID: `4f569157`

Die drei Notebooks sind angepasst. Die vollständige Neuberechnung läuft jetzt mit den gewünschten Run-1-Gewichten; anschließend prüfe ich die Ergebnisse und pushe sie auf `HeuVik2`.

---

## 38. Assistant | 2026-11-08T17:19:26.602Z

Message ID: `1d3f0816`

Alle drei Notebooks wurden vollständig berechnet. Der Fehler kam erst danach beim Schreiben eines Unicode-Zeichens ins Windows-Log. Ich prüfe jetzt die gespeicherten Ergebnisse — ohne die Inferenz erneut auszuführen — und pushe anschließend die Änderungen.


---

## 39. Assistant | 2026-11-08T17:20:35.869Z

Message ID: `fa603600`

Erledigt und auf **HeuVik2** gepusht. Alle drei Notebooks sind ausgeführt und validiert.

| Modell | Test-Accuracy | Fehler mit ≥90 % Confidence |
|---|---:|---:|
| ResNet18 `224_1` | 96,61 % | 70 |
| ResNet50 `28_1` | 95,73 % | 79 |
| ViT unverändert | 96,99 % | 52 |

Stability, Confidence, paarweise Vergleiche und Occlusion berücksichtigen jetzt alle drei Modelle. Wahrscheinlichkeiten und Logits sind gespeichert.
