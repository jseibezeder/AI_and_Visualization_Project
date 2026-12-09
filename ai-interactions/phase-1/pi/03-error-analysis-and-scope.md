AI-aided pair: Viktor Szolga (K12219271) and Tobias Halmdienst (k12215223).

# Interpreting confident mistakes and correcting the occlusion/PCA scope

Source: Pi session `2026-11-08T15-35-04-734Z_01a1bbcc-831d-7606-b8b9-39e0f088b856`.

Selected Phase I user turns and their assistant text replies, in session order. Tool calls, tool-result payloads and private reasoning are not rendered.

User and assistant text is reproduced from the source records. Historical results reflect the stage at which each message was written.

---

## 1. User | 2026-11-08T18:13:18.786Z

Message ID: `c6e53d89`

1. High-Confidence-Error-Galerie mit Interpretation

Zeigt die 40 gemeinsamen Fehler und vergleicht sie mit Bildern, bei denen nur eines der Modelle falsch liegt. Identifiziert wiederkehrende Klassenverwechslungen und visuelle Gemeinsamkeiten.

Das wäre meine wichtigste Ergänzung.

Explizite Hypothesen überprüfen

Nicht nur zeigen, dass das Modell bei bestimmten Bildern Fehler macht, sondern untersuchen, was diese Bilder unterscheidet.

Beispiel: Sind hohe Fehlkonfidenzen mit bestimmten Klassen, Helligkeitswerten oder Farbverteilungen verbunden? Vergleicht sie mit korrekt klassifizierten Kontrollbildern derselben Klassen.

Stability-Ergebnisse mit den Fehlermustern verbinden

Das Stability-Notebook existiert schon. Entscheidend wäre, gezielt zu zeigen, ob hochkonfident falsche Bilder bei Bildveränderungen anders reagieren als korrekte Kontrollbilder.

Eine aussagekräftige Visualisierung mit Interpretation reicht zunächst.


Ergebnisse und Grenzen schriftlich zusammenfassen

Ergänzt einen kurzen Findings-Abschnitt mit drei bis fünf konkreten Erkenntnissen, jeweils mit Visualisierung und Evidenz. Nennt außerdem Grenzen wie unterschiedliche Modell-Preprocessing-Pipelines und möglicherweise kleine Fehlergruppen.

die policy für code sowie für text ist: so kurz wie möglich halten nicht zu komplizierte sprache aber präzise

---

## 2. Assistant | 2026-11-08T18:13:33.802Z

Message ID: `a147ecdc`

Ich ergänze eine kurze Galerie, überprüfbare Hypothesen, einen gezielten Stability-Vergleich und knappe Findings. Zuerst prüfe ich die „40 gemeinsamen Fehler“, damit Galerie und Aussagen zur aktuellen Modellwahl und 90%-Schwelle passen.


---

## 3. Assistant | 2026-11-08T18:16:54.961Z

Message ID: `5a336b2e`

Aktuell sind es **39 Bilder, bei denen alle drei Modelle falsch liegen**; davon sind **18 bei allen drei Modellen ≥90 % konfident**. Ich zeige diese Gruppen klar getrennt, statt sie als 40 High-Confidence-Fehler zu bezeichnen.

Für den Stability-Vergleich nutze ich alle High-Confidence-Fehler und korrekt klassifizierte Kontrollen derselben Klasse mit ebenfalls ≥90 % Konfidenz.

---

## 4. Assistant | 2026-11-08T18:23:16.335Z

Message ID: `58fcada4`

Die Ergänzungen sind ausgeführt und geprüft. Bei den 18 gemeinsamen High-Confidence-Fehlern wählen alle Modelle dieselbe falsche Klasse; **9 dieser Fälle verwechseln immature granulocytes und neutrophils**.

Im gezielten Nachtest reagieren die Fehlentscheidungen im Mittel stärker auf Helligkeit und Translation als die korrekten Kontrollen. Das Notebook enthält dazu die Galerien, vier kurze Findings und die Grenzen der Vergleiche.


---

## 5. Assistant | 2026-11-08T18:23:26.869Z

Message ID: `f9e203ad`

Ergänzt, ausgeführt und auf **HeuVik2** gepusht:

- Galerie aller **39 gemeinsamen Fehler**, davon **18 bei allen ≥90 % konfident**.
- Vergleich mit exklusiven Fehlern und korrekten Bildern derselben Klasse.
- Quantifizierte Klassen-, Helligkeits- und Farbvergleiche.
- Gezielter Stability-Vergleich für Helligkeit und Translation.
- **Vier kurze Findings mit Evidenz und Grenzen**.

Alles in `confidence_analysis.ipynb`; neue Rohdaten inklusive Logits in `predictions/high_confidence_followup.npz`.

---

## 6. User | 2026-11-08T19:17:13.451Z

Message ID: `1f7be083`

wo sind die analysen der daten

---

## 7. Assistant | 2026-11-08T19:17:24.401Z

Message ID: `558eb57a`

In **[`confidence_analysis.ipynb`](https://github.com/jseibezeder/AI_and_Visualization_Project/blob/HeuVik2/confidence_analysis.ipynb)** auf `HeuVik2`, **ganz unten**:

- **A:** Fehler-Galerien und korrekte Vergleichsbilder
- **B:** Klassenhäufung, Helligkeit, Farbe und weitere Bildmerkmale
- **C:** Zusammenhang mit Stability
- **Findings:** vier schriftliche Erkenntnisse und Grenzen

Die Interpretation steht direkt im Notebook, nicht in einer separaten Datei.

---

## 8. User | 2026-11-08T19:18:23.822Z

Message ID: `af4e320a`

hey findings und alle analysis auf englisch?...

---

## 9. Assistant | 2026-11-08T19:18:36.485Z

Message ID: `8b07f3b3`

Ja — ich stelle alle Analyse-Texte, Plot-Beschriftungen und Findings auf Englisch um. Die Berechnungen bleiben unverändert.


---

## 10. Assistant | 2026-11-08T19:20:51.006Z

Message ID: `505388d8`

Erledigt: Alle Analysen, Findings, Plot-Beschriftungen und Ausgaben sind jetzt auf **Englisch**. Auf `HeuVik2` gepusht; numerische Ergebnisse unverändert.

---

## 11. User | 2026-11-08T19:31:49.753Z

Message ID: `92fec08f`

i think the analysis can be better, maybe 3-4 sentences per point

---

## 12. Assistant | 2026-11-08T19:32:32.253Z

Message ID: `b82493c7`

Ich erweitere jeden Findings-Punkt auf 3–4 Sätze: mit konkreter Evidenz, einer klaren Interpretation und einer Einschränkung oder nächsten prüfbaren Hypothese. Alles bleibt auf Englisch.


---

## 13. Assistant | 2026-11-08T19:32:52.772Z

Message ID: `37ac8aea`

Updated and pushed to **HeuVik2**. Each Findings point now has **four clear English sentences** covering evidence, interpretation, and limitations or a testable next step. Calculations and plots are unchanged.

---

## 14. User | 2026-11-09T00:20:54.993Z

Message ID: `fd98f7fb`

where is the repo

---

## 15. Assistant | 2026-11-09T00:20:59.148Z

Message ID: `c4f83904`

- **GitHub:** https://github.com/jseibezeder/AI_and_Visualization_Project/tree/HeuVik2
- **Local:** `C:\Users\Viktor\projects\AI_and_Visualization_Project`

---

## 16. User | 2026-11-09T00:52:18.034Z

Message ID: `7f6475af`

would you say the 4 different plots for stability analysis contribute something or are they just repackaging the same information?

---

## 17. Assistant | 2026-11-09T00:52:36.553Z

Message ID: `2b33f9e9`

If you mean the four curves in **`stability_analysis.ipynb`**, they contribute different information, but some overlap:

| Plot | What it adds |
|---|---|
| **Change in p(original class)** | Detects weakening decisions even before the predicted class changes. |
| **Label flip fraction** | Shows actual decision changes—but a change can correct an error or introduce one. |
| **Accuracy** | Shows whether transformations improve or worsen correctness overall. |
| **Correct-label retention** | Compares models on the same initially-correct images, reducing differences caused by their original errors. |

**My recommendation:** keep the first three as the main analysis. Use correct-label retention as a supporting controlled comparison: it is useful scientifically, but will often resemble accuracy closely.

The most informative combination is **probability change + flip fraction + accuracy**: “Did confidence weaken?”, “Did the decision change?”, and “Was that change helpful?”

**If you mean the transformation plots in the confidence notebook:** mean confidence and change in confidence really *are* repackaging the same information—the latter simply subtracts the baseline. I would keep only the change. Entropy and high-confidence-error fraction add different information.

---

## 18. User | 2026-11-09T01:04:33.290Z

Message ID: `25c30be9`

check the sentences i wrote below the confidence plots, such sentences, in that writing style and that type of analysis should be below every major plot or finding in both analysis notebooks. however do not just try to write something everywhere, if plots don't have good interpretations we can also not write something, however, this then raises the questio whether the plots are useful at all.

---

## 19. Assistant | 2026-11-09T01:04:41.333Z

Message ID: `508aa0fe`

I’ll read your comments in the notebook and use their style for both analysis notebooks. I’ll add interpretations only where the plots support a useful point, and flag plots that seem redundant rather than filling space.


---

## 20. Assistant | 2026-11-09T01:10:26.587Z

Message ID: `ea4d1dd8`

Your comments connect the result to why it matters, rather than just describing the chart. I’ll follow that approach, but qualify the claim about calibration-aware training: the plots cannot tell us how the models were trained.

I also found an exact redundancy: mean confidence and change in confidence show the same curve shifted by the baseline. I’ll keep the change plot, trim repeated example galleries, and add interpretations to the remaining views.


---

## 21. Assistant | 2026-11-09T01:15:17.176Z

Message ID: `dfeb3505`

Both notebooks now have short English interpretations below the major plot groups: a result, why it matters, and a limit or next test.

I also reduced repeated views. The confidence plots no longer show both mean confidence and its baseline-subtracted version; occlusion keeps the probability-drop and correction maps, while absolute effects remain saved in the data. The underlying predictions are unchanged, and the figures were regenerated from cache.


---

## 22. Assistant | 2026-11-09T01:15:29.192Z

Message ID: `1b29fe60`

Updated both notebooks and pushed to **HeuVik2**.

- Added short English interpretations below major plot groups, following your evidence → meaning → limitation style.
- Qualified the unsupported inference about calibration-aware training.
- Removed redundant panels and repeated galleries rather than adding filler.
- Regenerated figures from cached results; predictions are unchanged.

---

## 23. User | 2026-11-09T01:16:41.341Z

Message ID: `0becf4d4`

i read a few off them and they are stupid, one say occlusion doesn't lead to better prediction, are you [expletive removed] me of course it doesn't this is not university level plot interpretation

---

## 24. Assistant | 2026-11-09T01:16:54.923Z

Message ID: `34ac9669`

You’re right. I framed occlusion as a way to improve predictions, which misses its purpose here. The useful question is **which regions support a confidently wrong decision, and whether that spatial dependence differs across classes and models**.

I’ll revise that interpretation and review the other captions for the same problem: obvious observations presented as findings, rather than answers to the experiment’s actual questions.


---

## 25. User | 2026-11-09T01:19:12.594Z

Message ID: `5dbc1824`

are the models actually predicting better when we apply occlustion?

---

## 26. Assistant | 2026-11-09T01:19:33.074Z

Message ID: `b996423f`

**Yes—occlusion corrects some of the originally wrong predictions.** My earlier wording was misleading.

| Model | Correct after occlusion, averaged over 49 patch positions | Images corrected by at least one patch |
|---|---:|---:|
| ResNet18 | **7.0%** | **43/70** |
| ResNet50 | **7.7%** | **55/79** |
| ViT | **4.4%** | **26/52** |

These groups contain **only initially wrong predictions**, so their original accuracy was 0%.

The interesting finding is that removing particular regions can reverse a confidently wrong decision. However, “at least one patch” searches 49 positions using the true label—it is not a usable prediction strategy. We also haven’t measured how often the same occlusions damage correct predictions, so we cannot claim an overall accuracy improvement.

---

## 27. User | 2026-11-09T01:20:22.146Z

Message ID: `c3c9e9c4`

Yes—occlusion corrects some of the originally wrong predictions. is this only applied to the confidently wrong predictions or to all, because the occlusion thing should be generally for the model not just for that data,

---

## 28. Assistant | 2026-11-09T01:21:01.626Z

Message ID: `4a3a6c92`

Currently, it is applied **only to the ≥90%-confident errors**: 70 ResNet18, 79 ResNet50 and 52 ViT images. Those results cannot describe general model behavior.

You’re right. I’ll make the main occlusion analysis use the **same full test set of 3,421 images for all three models**, measuring spatial sensitivity and changes in correctness. The high-confidence-error results will remain a separate subgroup analysis.


---

## 29. Assistant | 2026-11-09T01:29:18.976Z

Message ID: `c930430d`

Until now, **only the confidently wrong predictions** were tested. Those maps describe that error subgroup—not the models generally.

The **full-test run is now in progress**: all 3,421 images, all three models, all 49 patch positions. It will measure spatial sensitivity for every class and capture both newly introduced and corrected errors. The high-confidence-error maps will remain clearly separated as a subgroup analysis.

---

## 30. User | 2026-11-09T01:30:22.195Z

Message ID: `27d87d46`

no we want till all on the full dataset but we want to extract the high confidence wrong data as a subdataset and try to find out why the models are confidently wrong on that

---

## 31. Assistant | 2026-11-09T01:30:58.143Z

Message ID: `6e2d9dfe`

Understood: **all general analyses—confidence, stability and occlusion—use the full dataset.** High-confidence errors are then extracted as a subdataset to investigate *why* those predictions fail, compared with correctly classified images of the same classes.

One important scope check: do you mean **all 17,092 images, including train and validation**, or **all 3,421 test images**?

The current run covers the latter. If you mean all 17,092, we should retain split labels and report them separately, because performance on training images does not measure generalization.

---

## 32. User | 2026-11-09T01:31:41.914Z

Message ID: `66c4fad4`

no we investigate the test images checking on what they overfit makes little sense

---

## 33. Assistant | 2026-11-09T01:32:23.312Z

Message ID: `c40b1d45`

Agreed—**test images only**. I misunderstood your scope.

All general analyses should use the same **3,421 test images**. The high-confidence errors are a derived subgroup for investigating why they fail, using same-class correct controls. The current occlusion run has that scope; stability still uses 320 images and also needs expanding.


---

## 34. Assistant | 2026-11-09T01:34:03.969Z

Message ID: `ca172cdf`

Understood—**only the 3,421 test images**.

- General confidence, stability and occlusion analyses use **all test images**.
- High-confidence errors are extracted as a **subdataset to explain**, using same-class correct controls.
- Training and validation images stay out of these analyses.

The occlusion run already follows this scope; the 320-image stability experiment will be expanded accordingly.

---

## 35. User | 2026-11-09T01:42:21.009Z

Message ID: `b50b206f`

do you update all of that using the auto resume feature

---

## 36. Assistant | 2026-11-09T01:42:36.929Z

Message ID: `3aa59d4f`

Yes. The occlusion job is registered for **auto-resume**. ResNet18 and ResNet50 are finished; ViT has completed **18/49 patch positions**.

On completion, I’ll automatically validate it, launch full-test stability with auto-resume, then update the plots and interpretations, validate everything, and push to **HeuVik2**. You don’t need to prompt me again.

---

## 37. User | 2026-11-09T01:43:37.876Z

Message ID: `001c78d4`

yes and then pls also analyze the high confidence error dataset, and why some classes are confused, maybe show them in a pca plot i.e. compute pca and show the high confidence error points in the plot with the class they were assigned to and their true class shown

---

## 38. Assistant | 2026-11-09T01:44:39.976Z

Message ID: `9bb7ccee`

Yes. I’ll add a PCA fitted on **all test images**, then highlight each model’s high-confidence errors in two aligned views: colored by **true class** and by **predicted class**, using identical coordinates.

I’ll link the main confusion groups to image examples and same-class correct controls. This PCA will describe RGB-image variation—not internal model features—so it can show overlap patterns, but cannot by itself establish why a model made a particular decision.


---

## 39. User | 2026-11-09T01:44:40.065Z

Message ID: `b03a0652`

is there a way to map the decision boundary into the pca space while treating the model as a black box? or at least approximating the decision regions

---

## 40. Assistant | 2026-11-09T01:45:09.581Z

Message ID: `172ed156`

Yes—but we must distinguish **a boundary on a 2D slice** from **a projection of the full decision boundary**.

### 1. Query the actual model on a PCA slice
Create a grid in PCA space, reconstruct an image at each grid point, and query the black-box model. Color each point by its prediction; transitions approximate decision boundaries **on that slice**.

The limitation: ordinary inverse PCA produces blurry, potentially unrealistic images. A better local version starts from a real image and varies only its first two PCA coordinates, keeping its remaining image information fixed. Different starting images can yield different boundaries.

### 2. Approximate regions using real images
Fit a simple classifier in PCA space to reproduce the model’s predictions on real images. Its colored regions show an **empirical approximation**, not the original model’s boundary. Held-out agreement tells us whether two PCA dimensions represent the model’s decisions well enough for that approximation to be useful.

**For our analysis:** I’d use real-image PCA plots first, then local black-box slices around selected high-confidence errors and correct controls. This could reveal whether a confident error lies near a decision transition along the displayed directions—without pretending PCA captures the complete decision geometry.

---

## 41. User | 2026-11-09T01:46:43.040Z

Message ID: `f7108969`

yes do that

---

## 42. Assistant | 2026-11-09T01:48:14.573Z

Message ID: `4f3ca7fd`

I’ll add both: a full-test PCA view highlighting true versus predicted classes, and local black-box slices around selected high-confidence errors and matched correct images.

I’ll also measure how well a simple 2D surrogate reproduces held-out model predictions. If agreement is poor, its regions will be labeled as a limited visualization—not the model’s decision boundary. The local queries will run after the current GPU job, without interrupting it.


---

## 43. Assistant | 2026-11-09T01:53:00.437Z

Message ID: `0923f25d`

The PCA is computed: two components retain **35.6% of image variance**. The 2D surrogate reproduces only **57–58% of held-out model predictions**, so its regions will be clearly labeled as limited approximations.

The local black-box slice queries are prepared and will run after the current GPU job, followed automatically by full-test stability.

---

## 44. Assistant | 2026-11-09T02:00:24.437Z

Message ID: `00f635fc`

Full-test occlusion finished successfully. I’ll check the validated results, then run the local PCA queries followed by full-test stability. Afterward, I’ll update the interpretations using the full-population results and keep the high-confidence-error analysis clearly separate.


---

## 45. Assistant | 2026-11-09T02:09:51.226Z

Message ID: `95865d38`

Full-test occlusion and the local PCA queries are complete and validated. Full-test stability is now running with auto-resume.

An important PCA result: the selected high-confidence errors are **not consistently closer to a label change than their correct controls** in the tested 2D slices. I’ll report that result, rather than force a boundary-based explanation.

---

## 46. Assistant | 2026-11-09T02:10:02.715Z

Message ID: `f8ee4f22`

This is a delayed notification from the first launch. The import-path issue was already fixed.

The corrected run is healthy: PCA slices are complete, and full-test stability has finished **17/30 rotation conditions**. No restart is needed; auto-resume remains active.

---

## 47. Assistant | 2026-11-09T03:14:11.071Z

Message ID: `f1969b5e`

The local PCA queries and full-test stability run have both passed validation. I’m now integrating the plots, replacing the old 320-image statistics, and separating the population results from the high-confidence-error findings.

I’ll also replace the weak intervention captions with analyses of spatial dependence, class competition and saturation-induced class collapse—not whether masking “improves” the classifier.

