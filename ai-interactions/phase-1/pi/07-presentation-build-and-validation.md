AI-aided pair: Viktor Szolga (K12219271) and Tobias Halmdienst (k12215223).

# Building and checking the midpoint presentation and offline explorer

Source: Pi session `2026-11-08T15-35-04-734Z_01a1bbcc-831d-7606-b8b9-39e0f088b856`.

Selected Phase I user turns and their assistant text replies, in session order. Tool calls, tool-result payloads and private reasoning are not rendered.

User and assistant text is reproduced from the source records. Historical results reflect the stage at which each message was written.

---

## 1. User | 2026-11-10T21:57:45.474Z

Message ID: `f03c6fff`

Create a new `presentation.ipynb` for our \*\*BloodMNIST Phase I midpoint presentation\*\* using the existing analyses in `01\_baseline.ipynb`, `02\_model\_behavior.ipynb`, and `03\_robustness.ipynb`.



\*\*Use the `unslop` skill\*\* to make the notebook polished, concise, visually consistent, and free of generic AI-generated wording, excessive decoration, and unnecessary explanatory text.



\## Goal



The notebook itself is the presentation.



My colleague should be able to open it, share his screen, and present it directly in Jupyter without changing, executing, or preparing anything.



It should feel like a professional scientific slide deck presented through a notebook, \*\*not an analysis notebook, tutorial, or written report\*\*.



The presentation must take \*\*2:30–3:00 minutes\*\*, aiming for approximately 2:45 without the optional introduction.



Important requirements:



\- No presenter notes, speaker scripts, timing instructions, or presentation guidance inside the final notebook.

\- Use short, meaningful scientific headlines, concise interpretation statements, and clear visualizations.

\- Every main section should function as a slide and fit comfortably on a typical laptop screen without requiring scrolling within that section.

\- Keep code cells hidden/collapsed by default. Only polished markdown and rendered figures should be visible during the presentation.

\- All figures must already be rendered and saved in the notebook. The presenter must not need to run any code.

\- Use consistent model colors, large readable fonts, appropriate spacing, restrained styling, and clean figure layouts.

\- Avoid walls of text, oversized figures, crowded subplots, long legends, excessive annotations, and distracting output.

\- Use existing calculations and cached results. \*\*Do not perform new experiments or change existing analyses.\*\*

\- Do not modify the original notebooks, datasets, checkpoints, or caches.



\## Storyline



The central message is:



\*\*High classification accuracy hides important differences in model behavior, including confident shared mistakes, transformation-dependent robustness, preprocessing effects, and systematic patterns in particular class confusions.\*\*



Organize the presentation as a connected investigation, not as independent experiment summaries.



\### 0. Dataset and models — optional (10 seconds)



Very small introductory section with representative BloodMNIST images and the model names ResNet18, ResNet50, and ViT.



Mention that all three models are evaluated on the same 3,421 TEST images.



Keep this section extremely compact because another team will likely have introduced the dataset and models already. The remaining presentation must work perfectly if this section is skipped.



\### 1. High accuracy hides confident mistakes (20 seconds)



\*\*Core finding:\*\* All models reach approximately 96–97% accuracy but still make highly confident incorrect predictions.



Show a clean model comparison:



| Model | TEST accuracy | High-confidence errors |

|---|---:|---:|

| ResNet18 | 96.61% | 70 |

| ResNet50 | 95.73% | 79 |

| ViT | 96.99% | 52 |



High-confidence means prediction confidence ≥90%.



Use one visually effective chart rather than a large table. Make the contrast between high accuracy and confident mistakes immediately obvious.



Suggested headline: \*\*High accuracy does not eliminate confident mistakes.\*\*



This motivates investigating the mistakes rather than focusing exclusively on accuracy.



\### 2. Different models share confident mistakes (25 seconds)



\*\*Core finding:\*\* The models make both shared and model-specific errors.



Existing results:



\- ResNet18–ResNet50: 36 shared high-confidence errors.

\- CNN–ViT pairs: 22–23 shared high-confidence errors.

\- 18 images are confidently misclassified by all three models with the same incorrect label.



Create a simplified error-overlap figure, preferably supplemented by one representative shared-error image with its true and predicted labels.



Do not display a cluttered, multi-panel error analysis.



Suggested headline: \*\*Even model agreement can be confidently wrong.\*\*



The higher overlap between the ResNets is interesting, but do not imply that architecture alone explains it.



\### 3. IG–neutrophil confusion (25 seconds)



\*\*Core finding:\*\* A large proportion of confident mistakes involve immature granulocytes (IG), with IG–neutrophil confusion being a recurring pattern.



Existing IG involvement counts:



\- ResNet18: 58/70 high-confidence errors.

\- ResNet50: 61/79.

\- ViT: 45/52.



Create a focused figure highlighting IG involvement and the IG ↔ neutrophil confusion.



A compact error distribution with representative cell images would be more informative than three complete confusion matrices.



Suggested headline: \*\*Many confident mistakes involve immature granulocytes.\*\*



Make clear that not every IG-related error is necessarily an IG–neutrophil confusion.



This section introduces the specific class confusion that we investigate more deeply near the end.



\### 4. Robustness depends on the transformation (30 seconds)



\*\*Core finding:\*\* Model robustness differs dramatically depending on how images are changed.



Use two representative robustness results from the existing full-TEST analysis.



\*\*Brightness ×0.8:\*\*



\- ResNet18: 46.9% accuracy.

\- ResNet50: 50.1%.

\- ViT: 94.4%.



\*\*Strong blur (radius 1.5):\*\*



\- ResNet18: 51.8%.

\- ResNet50: 54.9%.

\- ViT: 52.3%.



Create two clean, consistently styled accuracy plots, ideally showing the complete existing response curves for brightness and blur.



Highlight the relevant comparison points.



Use the same model colors and appropriate axes in both panels.



Suggested headline: \*\*There is no universal robustness winner.\*\*



The key takeaway is that ViT performs substantially better under the tested brightness reduction, but all models struggle under sufficiently strong blur.



Do not attempt to display all eight transformations in the main presentation.



\### 5. Preprocessing changes the robustness comparison (25 seconds)



\*\*Core finding:\*\* Some apparent robustness differences depend strongly on preprocessing.



Use the existing 96-image resizing/noise control for ResNet18.



| Resizing | Clean accuracy | Loss at noise σ=0.1 |

|---|---:|---:|

| Original nearest-neighbor | 95.8% | −47.9 pp |

| Bilinear | 80.2% | −7.3 pp |



Design a clear paired comparison that communicates BOTH the smaller noise-induced accuracy loss and the decrease in clean accuracy.



This is important: bilinear resizing must not be presented as an unambiguous improvement.



Label this as a separate \*\*96-image control\*\*, not the full TEST evaluation.



Suggested headline: \*\*Preprocessing strongly influences measured robustness.\*\*



The key message is that we cannot attribute the observed differences solely to ResNet versus Transformer architecture. Training and checkpoint differences also remain confounded.



\### 6. Investigating IG–neutrophil errors (30 seconds)



\*\*Core finding:\*\* The focused analysis identifies systematic image-appearance differences, but not an established causal explanation.



Use the existing matched comparison between confidently misclassified and correctly classified images.



For IG images classified as neutrophils, the observed associations are:



\- Higher brightness.

\- Lower saturation.

\- Lower boundary-gradient fraction.



The reverse confusion direction exhibits less consistent differences.



Create a clean figure combining:



1\. A representative matched pair of IG images, one misclassified and one correctly classified.

2\. A simplified comparison of the three relevant appearance features, reusing the existing calculated differences and uncertainty estimates.



Avoid reproducing the entire original IG investigation figure.



Suggested headline: \*\*IG mistakes show appearance patterns, not proven causes.\*\*



Do not claim that the models necessarily rely on particular biological features, or that these measurements explain the confusion mechanistically.



The existing interventions did not establish reliable selective corrections.



This should be the final substantive investigation in the presentation.



\### 7. Conclusion (10 seconds)



Finish with three concise findings:



1\. \*\*Confident failures can be shared across models.\*\*

2\. \*\*Robustness depends on input transformations and preprocessing.\*\*

3\. \*\*IG–neutrophil errors exhibit systematic but unexplained appearance patterns.\*\*



No additional charts, future-work recommendations, or elaborate conclusion slide.



Make this visually simple and memorable.



\## Presentation design and notebook behavior



This is especially important.



The notebook must look professional \*\*when opened directly in Jupyter\*\*, with no manual adjustments.



Treat each major section as one slide-like block consisting of:



\- One finding-oriented headline.

\- One dominant visualization.

\- At most one or two short sentences of interpretation.



Avoid separate markdown sections explaining methodology, motivation, implementation details, or individual plotting decisions. Those belong in the original analysis notebooks.



The visualizations should carry most of the communication.



The final notebook should contain approximately six scientific figures, not dozens of diagnostic plots.



\### Technical requirements



\- Reuse existing cached data, predictions, and analysis methods.

\- Keep the notebook independently executable from the project root.

\- No GPU, training, new inference, downloads, or additional experiments.

\- Hide code cells and suppress all intermediate output.

\- Store the final rendered figures in the notebook.

\- Ensure every displayed figure has a clear scientific purpose.

\- Use consistent styling throughout all sections.

\- Ensure everything renders correctly in the intended Jupyter environment.

\- Prefer a light, restrained scientific presentation style that works well over screen sharing.

\- Do not rely on fragile interactive components or external assets.

\- Keep all original analysis files unchanged.



\### Scientific accuracy



Carefully distinguish:



\- Full TEST results versus the 96-image preprocessing control.

\- Accuracy versus high-confidence error counts.

\- Shared-error counts versus errors assigned the same incorrect class.

\- Observed associations versus causal explanations.

\- Architecture differences versus differences between the actual trained model pipelines.



Preserve the original scientific conclusions and do not exaggerate them to make the presentation more dramatic.



\## Timing



Use the planned section durations to determine how much information to present, but \*\*do not put the durations or any speaker notes into the notebook\*\*.



The notebook should naturally support approximately 2:45 of spoken presentation through the amount and sequence of visual information.



It must not depend on the optional dataset introduction to reach 2:30.



\## Final validation



Before finishing:



1\. Execute the notebook from a clean kernel using the existing results.

2\. Save all final outputs.

3\. Inspect the rendered notebook visually, preferably at typical laptop-screen dimensions.

4\. Ensure figures, headings and interpretation text are readable without zooming.

5\. Check for unnecessary scrolling, clipped figures, excessive whitespace, visible code, empty outputs or Jupyter warnings.

6\. Confirm the notebook can be opened and presented immediately without execution or editing.

7\. Verify all numerical statements against the existing analyses.

8\. Apply the `unslop` skill for a final language and visual-design pass.



Outside the notebook, give me a short report describing the final storyline, selected figures, any presentation concerns and estimated speaking duration.



\*\*Do not include this report, speaker notes, slide numbers, timing annotations or implementation commentary in the notebook itself.\*\*



The finished `presentation.ipynb` must be something I can send directly to my colleague, who opens it, shares his screen, and presents it professionally without making any changes.

---

## 2. Assistant | 2026-11-10T21:58:29.530Z

Message ID: `b4ed614f`

I’ll build `presentation.ipynb` as a short deck with six main figures, a compact optional introduction, and saved outputs. I’ll verify the numbers, hide the code for JupyterLab, and inspect the layout at laptop-screen size without changing the source analyses or caches.

---

## 3. User | 2026-11-10T22:16:03.368Z

Message ID: `4f3e0d0b`

contineu

---

## 4. User | 2026-11-10T22:16:38.928Z

Message ID: `0d66533b`

continue

---

## 5. User | 2026-11-10T22:17:08.495Z

Message ID: `496c7a9c`

continue

---

## 6. User | 2026-11-10T22:19:10.902Z

Message ID: `d0338038`

continue

---

## 7. User | 2026-11-10T22:19:22.632Z

Message ID: `470e5a8e`

continue

---

## 8. User | 2026-11-10T22:21:46.923Z

Message ID: `4bb66efd`

continue with your task

---

## 9. Assistant | 2026-11-10T22:22:09.975Z

Message ID: `9cee29ac`

The notebook and figures are built. I’m finishing the Jupyter checks; I found a preview-server path issue and am fixing that before verifying code hiding and screen fit.

---

## 10. Assistant | 2026-11-10T22:31:11.938Z

Message ID: `05981c75`

The numerical checks pass, including exact agreement with the original bootstrap intervals. I’ve also checked JupyterLab at a 1366×650 viewport: code stays hidden and every section fits. I’m removing the empty setup cell, then packaging the notebook for delivery.

---

## 11. Assistant | 2026-11-10T22:33:31.377Z

Message ID: `0d0447de`

[Download presentation.ipynb](C:/Users/Viktor/projects/AI_and_Visualization_Project/presentation.ipynb) · [ZIP](C:/Users/Viktor/pc-status-server/web-uploads/bloodmnist-phase-i-presentation-b7d73c7.zip)

The six figures connect high accuracy with shared confident errors, IG involvement, brightness/blur sensitivity, the resizing tradeoff, and matched IG appearance differences.

- Estimated duration: **2:45**, or **2:55** with the opening strip.
- All figures are saved and code is collapsed.
- Clean execution and numerical checks passed. Original analyses and data are unchanged.
- Visually checked in JupyterLab at 1366×650; every section fits. Older Classic Notebook versions may handle code hiding differently.

Pushed as `b7d73c7`.

---

## 12. User | 2026-11-10T22:35:04.103Z

Message ID: `be4f3869`

is there a way to hide the code cells that would be easier for presentation and pls provide a few interpretations or things to say for each section according to unslop guidlines as an aid for the presenter

---

## 13. Assistant | 2026-11-10T22:35:41.026Z

Message ID: `8f36367e`

Yes. I’ll make a code-free copy for presenting, with no collapsed-cell bars, and keep the executable notebook unchanged. I’ll also add a separate presenter aid with a few plain-language points for each section.

---

## 14. Assistant | 2026-11-10T22:42:11.928Z

Message ID: `35142fd2`

The code-free copy is ready. I checked it in JupyterLab: all figures render, every section fits, and there are no code cells or collapse bars. The separate aid has talking points for all eight sections, including the preprocessing tradeoff and the limits of the IG findings.

---

## 15. Assistant | 2026-11-10T22:42:40.583Z

Message ID: `992bfbee`

Yes. Use the **code-free copy** for presenting. It has no code cells or collapse bars, and all figures are embedded.

- [Presentation view](C:/Users/Viktor/projects/AI_and_Visualization_Project/presentation_view.ipynb)
- [Presenter aid](C:/Users/Viktor/projects/AI_and_Visualization_Project/presentation_aid.md), with brief, unslopped talking points for every section.
- [Download both as ZIP](C:/Users/Viktor/pc-status-server/web-uploads/bloodmnist-presenter-pack-17b9090.zip)

The executable `presentation.ipynb` is unchanged. Notes remain outside the presentation. Pushed as `17b9090`.

---

## 16. User | 2026-11-10T22:46:44.079Z

Message ID: `b3690c5b`

pls in the presentation view add the interactive robustness exploration we did not the workbench just that view where we can show the different plots and zoom in etc, make this as a presentation_view_2

---

## 17. Assistant | 2026-11-10T22:47:10.808Z

Message ID: `eea4a533`

I’ll add the existing transformation explorer to `presentation_view_2.ipynb`, after the robustness curves. It will keep the plot selection and zoom controls, with no workbench or model server. Jupyter may require a one-time trust confirmation for the interactive content.

---

## 18. Assistant | 2026-11-10T22:55:12.668Z

Message ID: `9014d531`

The explorer works in the new notebook. I tested all 80 transformation/level combinations, the slider, linked zoom buttons, wheel and drag zoom, reset, and full screen. It fits at laptop size, and the existing plots are still there.

---

## 19. Assistant | 2026-11-10T22:58:09.757Z

Message ID: `03b04a5b`

Created [presentation_view_2.ipynb](C:/Users/Viktor/projects/AI_and_Visualization_Project/presentation_view_2.ipynb).

It retains the existing presentation and adds the explorer with transformation selection, level slider, linked zoom, drag/wheel zoom, reset and full screen. No workbench.

[Download ZIP](C:/Users/Viktor/pc-status-server/web-uploads/bloodmnist-presentation-view-2-907221f.zip), including the standalone explorer as a fallback.

If Jupyter blocks the controls, choose **Trust Notebook** once. All 80 cases and controls passed testing. Pushed as `907221f`.
