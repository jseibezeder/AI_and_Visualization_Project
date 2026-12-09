# GenAI interaction records

- **Phase I — Model behavior:** Viktor Szolga (K12219271) and Tobias Halmdienst (K12215223). See the [midpoint reflection](../ai_reflection_midpoint.md) and the [Phase I records](phase-1/) indexed below.
- **Phase II — Model internals:** Theresa König (K12105472) and Jakob Seibezeder (K12208532). See the [final reflection](../ai_reflection_final.md), the [Phase II ChatGPT prompt log](phase-2/ChatGPT/bloodmnist_chat_prompts.md), and the [Phase II Pi interaction record](phase-2/pi/01-phase2-visualizations.md).

## Phase I GenAI interaction records

These records document the important ChatGPT and Pi exchanges used in the BloodMNIST investigation, from experimental planning through the finished midpoint presentation. They contain actual user messages and assistant replies, rather than a list of example prompts.

The endpoint is the completion of `presentation_view_2.ipynb` at 22:58:09 UTC on 10 November 2026 (`907221f`). Later follow-ups and conversations about preparing these records are outside this collection.

## Reading the records

- ChatGPT records use the native conversation export.
- Pi records pair project-related user turns with their assistant text replies. Routine unrelated exchanges, tool payloads and private reasoning are not rendered.
- Message IDs and UTC timestamps identify each exchange. `phase-1/sources.json` records source IDs, message hashes and editorial changes.
- Slurs and profanity are replaced with `[insult removed]` or `[expletive removed]`. Recommendations for a later project stage and explicitly excluded method suggestions are omitted; editorial changes are recorded in the provenance manifest. Other wording, including informal phrasing, is retained.
- Intermediate counts and interpretations are historical. The final analysis notebooks, not early chat replies, are the reference for reported findings.

## ChatGPT

- [Black-box brainstorming, experimental plan and interpretation](phase-1/chatgpt/01-black-box-experimental-plan.md)
- [Choosing confidence analysis and investigating confident mistakes](phase-1/chatgpt/02-confidence-and-high-confidence-errors.md)
- [Deciding which investigations and visualizations to retain](phase-1/chatgpt/03-critical-review.md)
- [Reviewing the immature-granulocyte and neutrophil investigation](phase-1/chatgpt/04-class-confusion-review.md)
- [Rejecting an oversized agent prompt and narrowing the task](phase-1/chatgpt/05-agent-prompt-refinement.md)
- [Understanding the findings and training/preprocessing confounds](phase-1/chatgpt/06-methodological-walkthrough.md)
- [From analysis review to the midpoint presentation specification](phase-1/chatgpt/07-presentation-storyline.md)

## Pi

- [Early exploration: color, counterfactuals, dimensionality reduction and error images](phase-1/pi/01-exploratory-experiments.md)
- [Building the baseline, confidence analysis and reusable prediction caches](phase-1/pi/02-baseline-confidence-and-cache.md)
- [Interpreting confident mistakes and correcting the occlusion/PCA scope](phase-1/pi/03-error-analysis-and-scope.md)
- [Refining plots and questioning the reliability of PCA decision regions](phase-1/pi/04-visualization-and-pca-checks.md)
- [Targeted hypotheses, exploratory tools and class-confusion analysis](phase-1/pi/05-hypotheses-and-class-confusion.md)
- [Finalizing the analysis, organizing notebooks and improving readability](phase-1/pi/06-finalization-and-readability.md)
- [Building and checking the midpoint presentation and offline explorer](phase-1/pi/07-presentation-build-and-validation.md)

The reflection is in [`ai_reflection_midpoint.md`](../ai_reflection_midpoint.md).
