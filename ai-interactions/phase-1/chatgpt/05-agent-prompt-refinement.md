AI-aided pair: Viktor Szolga (K12219271) and Tobias Halmdienst (k12215223).

# Rejecting an oversized agent prompt and narrowing the task

Source: ChatGPT conversation `6af28129-a810-83ed-974b-e21f7b37bd53`, Write Coding Agent Prompt.

Selected Phase I exchanges on this topic, in conversation-tree order. Replies are taken from the native conversation export, not reconstructed assistant summaries.

User and assistant text is reproduced from the source records. Historical results reflect the stage at which each message was written.

---

## 1. User | 2026-11-10T02:28:01.713Z

Message ID: `51bad951-74a2-476a-b32f-15b9d85ea50c`

inspect the HeuVik2 branch
can you write a prompt for my coding agent that finishes up everything

---

## 2. Assistant | 2026-11-10T02:28:04.236Z

Message ID: `ed7de6cb-65dd-4753-9cf4-e491d0b82c3e`

I’ll inspect the current `HeuVik2` branch, including the notebooks, results, and project requirements. Then I’ll write one coding-agent prompt focused on finishing the remaining work, removing redundant analysis, and making the submission reproducible.

---

## 3. Assistant | 2026-11-10T02:29:01.583Z

Message ID: `fcee5fbc-1712-4dfc-a3bd-986375a93f4f`

I inspected the current [`HeuVik2` branch](https://github.com/jseibezeder/AI_and_Visualization_Project/tree/HeuVik2) and compared it against `main`.

The branch is **24 commits ahead of `main`**, with four analysis notebooks, a live image sandbox, an offline transformation explorer, and substantial cached experimental results.

My recommendation is to focus on **consolidation, scientific validation, and presentation**, rather than adding more experiments indiscriminately.

A few things stand out:

- **Redundant analysis:** `confidence_analysis.ipynb` already covers transformation behavior, while `stability_analysis.ipynb` provides full-test transformation grids. Their roles should be clearly separated.
- **Oversized archive:** `archive.ipynb` contains roughly 5,800 lines of notebook JSON. Preserve useful reproducibility material, but don't make readers navigate abandoned investigations.
- **IG/neutrophil investigation:** The immature-granulocyte versus neutrophil confusion deserves a coherent conclusion that distinguishes observed model behavior from unproven biological explanations.
- **Experimental validity:** The ResNet18, ResNet50, and ViT use different preprocessing pipelines. Claims about architectural differences must acknowledge this.
- **Reproducibility:** Check the consistency of cached probabilities, model checkpoints, selected example IDs, uncertainty estimates, and notebook execution.

I could inspect the README, stability notebook, inference implementation, and branch changes. The GitHub connector did not return the complete large confidence and archive notebooks, so the prompt explicitly instructs your agent to inspect those locally rather than treating my preliminary observations as confirmed defects.

## Coding-agent prompt

<WritingBlock id="68421" variant="standard">You are working on the GitHub repository:

https://github.com/jseibezeder/AI_and_Visualization_Project

**Target branch: `HeuVik2`**

Your task is to FINISH the existing BloodMNIST black-box model visualization project so that the branch is scientifically sound, reproducible, clean, understandable, and ready for submission.

Do not start over. Build on the extensive analysis already implemented.

## 1. Project context

We investigate and visualize the behavior of three frozen BloodMNIST classifiers:

- ResNet18
- ResNet50
- Vision Transformer (ViT)

The main goal is NOT to produce another classification performance benchmark.

We want to understand and visualize how the models behave, where they disagree, when they make confident mistakes, and how their predictions react to controlled changes in their inputs.

We have access to model inputs, predicted labels, probabilities/logits, and the dataset labels. Our investigation must remain black-box: do not use internal activations, attention maps, gradients, or model parameters to explain predictions.

The branch currently contains:

- `predictions.ipynb`
- `confidence_analysis.ipynb`
- `stability_analysis.ipynb`
- `archive.ipynb`
- `image_sandbox.py`
- `visualizations/image_sandbox.html`
- `visualizations/transformation_explorer.html`
- Cached predictions and experimental results in `predictions/`
- README and model/data documentation

The README organizes the investigation into four stories:

1. Model disagreement and error patterns.
2. Confidence, calibration, and confidently wrong predictions.
3. Prediction stability under input transformations.
4. Possible visual factors driving differences, including color, appearance, and occlusion experiments.

Preserve this narrative unless your inspection identifies a genuinely better organization.

## 2. First inspect everything

Before modifying anything:

1. Fetch the latest `HeuVik2` branch.
2. Read all notebooks, including markdown, code, plots, and saved outputs.
3. Inspect the cached NPZ/CSV files and their provenance.
4. Review the README, experimental scripts, and visualizations.
5. Identify what is genuinely complete, redundant, weakly supported, unfinished, or incorrect.
6. Check the project's Phase I assignment requirements if they are available in the repository.

Do not assume something is missing simply because it is not in the main notebook.

An investigation may already be present in the archive or companion notebook.

Proceed autonomously with the implementation. Do not stop after writing an audit or ask me to select which changes to make.

## 3. Consolidate the scientific narrative

The current project already contains substantial analysis. It needs a strong final structure, not additional plots for their own sake.

For every existing investigation, decide whether it:

- Answers a distinct, meaningful question.
- Provides evidence not already communicated by another visualization.
- Helps compare actual model behavior.
- Is scientifically interpretable.
- Deserves a place in the final presentation.

Remove redundant analysis from the primary notebooks, or move historically useful material into the archive.

In particular:

### Confidence analysis

Keep investigations that meaningfully distinguish:

- Confidence from correctness.
- Calibration from raw confidence.
- Shared versus model-specific mistakes.
- High-confidence wrong predictions.
- Class-specific failures.
- Different behavior between models.

Avoid presenting multiple almost-identical ways of showing the same underlying result.

Use confidence-matched examples only where the matching procedure is valid and genuinely improves the interpretation.

### Transformation analysis

Investigate the relationship between:

- Label stability.
- Accuracy after transformation.
- Recovery of previously incorrect predictions.
- Corruption of previously correct predictions.
- Changes in the probability distribution.

Do not present label-change rate, accuracy, and confidence changes as independent discoveries if they merely repeat the same observation.

Retain complementary views that answer different questions.

Clearly distinguish the full-test aggregate analysis from selected local examples.

Make sure `confidence_analysis.ipynb` and `stability_analysis.ipynb` complement rather than duplicate one another.

### PCA, entropy, and previous experiments

Examine the archived experiments.

Keep or reinstate an experiment only if it contributes a distinct, defensible finding.

Do not resurrect PCA, entropy, or other investigations merely to increase the amount of analysis.

## 4. Finish the immature-granulocyte/neutrophil investigation

This is an important case study.

The project has investigated confusion between immature granulocytes (IG) and neutrophils.

Revisit the complete existing analysis, including recent targeted follow-up experiments.

Determine:

- How frequent and asymmetric the confusion is for each model.
- Whether errors are shared between models or model-specific.
- Whether the errors occur predominantly at high confidence.
- How the competing class probabilities behave.
- Whether visually similar examples suggest a plausible explanation.
- What the color, saturation, masking, and other follow-up experiments actually establish.
- Whether a proposed explanation survives relevant controls.

Do not assume that color, morphology, or texture is the explanation before examining the results.

Pay particular attention to confounding:

- Global versus local color changes.
- Different intervention strengths.
- Approximate ROI masks.
- Background changes.
- Out-of-distribution inputs.
- Small sample sizes.
- Selection bias from focusing on confident errors.

If an existing finding is inconclusive, say so.

If a small additional experiment would resolve a meaningful ambiguity, implement it with suitable controls.

Do not introduce large exploratory experiments without a clear hypothesis.

The end result should communicate:

1. The observed confusion.
2. The strongest supporting evidence.
3. What is ruled out or weakened by controls.
4. What remains uncertain.

Prefer a few compelling, interpretable visualizations over extensive galleries with little additional information.

## 5. Audit experimental correctness

This is critical.

Verify the following against the actual data, code, and caches:

**Model and data provenance**

- Exact checkpoints.
- Input preprocessing.
- Image resizing and interpolation.
- Normalization.
- Class ordering.
- Train/validation/test split usage.
- Relationship between the analyzed checkpoints and repository model assets.

The existing pipelines differ:

- ResNet18: 224-pixel nearest-neighbor preprocessing.
- ResNet50: native 28-pixel processing.
- ViT: its supplied 224-pixel processor.

Confirm these details against the actual implementation.

Do not attribute observed differences solely to CNN versus Transformer architecture when the comparison also changes checkpoints, training procedures, and preprocessing.

**Numerical validation**

- Probability normalization.
- Consistency between logits, probabilities, and predicted classes.
- Correct sample IDs and labels.
- Consistency between caches and actual checkpoint inference.
- Correct confidence thresholds.
- Correct aggregation axes.
- Correct denominators for percentages.
- Appropriate uncertainty intervals.
- Proper handling of paired observations.
- Independence assumptions in bootstrapping.
- Repeat aggregation for randomized perturbations.
- Correct unchanged-input reference conditions.

Inspect all transformation definitions and ensure comparisons are meaningful.

For example, changing image brightness can change the apparent image without necessarily preserving its biological interpretation.

Check that notebooks do not silently use training or validation samples for findings described as TEST results.

Where evidence is insufficient to support a claim, correct the claim rather than inventing stronger evidence.

## 6. Improve the visualizations

Evaluate every visualization based on what it communicates.

Priorities:

- Clear and meaningful titles.
- Readable axes and legends.
- Consistent model naming and ordering.
- Appropriate scales across comparable plots.
- Clearly identified baselines.
- Sample sizes and uncertainty where appropriate.
- Meaningful visual examples.
- Correct and visible class labels.
- Captions that explain what the reader should notice.

Avoid unnecessary decorations and excessively large figures.

For each major result, use a short explanatory structure:

**Question → Experiment → Observation → Interpretation → Limitation**

The notebooks should tell a coherent scientific story without requiring readers to reverse-engineer the code.

Do not overexplain elementary Python operations.

Keep code readable, simple, and reasonably concise.

## 7. Preserve and polish interactive visualizations

Inspect both:

- `visualizations/transformation_explorer.html`
- `image_sandbox.py` and `visualizations/image_sandbox.html`

The live sandbox should remain based on actual frozen-model inference.

Verify that:

- Displayed probabilities correspond to the visible edited image.
- Original and edited probabilities are clearly distinguishable.
- All eight classes are visible.
- Model comparisons are easy to interpret.
- Reset and editing controls behave correctly.
- The interface distinguishes cached results from fresh inference.
- Random/test-ID selection behaves correctly.
- Invalid inputs produce understandable errors.
- The application can run locally using documented commands.

Check the purpose of both interactive tools.

If they provide genuinely distinct capabilities, preserve both and explain their different uses.

If one is substantially redundant, simplify the final presentation rather than maintaining duplication for its own sake.

Do not add complex infrastructure or frameworks unnecessarily.

## 8. Reorganize the notebooks for submission

Aim for a clear entry point.

The reader should be able to follow the main analysis in a sensible order without opening an archive or running expensive experiments.

Recommended structure:

**Main confidence/behavior notebook**

Four connected research stories with the strongest evidence and conclusions.

**Stability companion notebook**

Full-test transformation comparisons and complementary aggregate views, if they justify a separate notebook.

**Prediction notebook**

Reproducible generation of model predictions and cached outputs.

**Archive**

Earlier investigations, intermediate results, and optional replay code.

The archive should not be required to understand the final conclusions.

However, do not discard valuable reproducibility information or unique experimental implementations.

Where practical, extract genuinely reusable analysis logic into small Python modules instead of maintaining difficult-to-follow notebook duplication.

Avoid overengineering.

## 9. Verify reproducibility

Run the actual project.

Do not rely on static code inspection alone.

At minimum:

- Validate the existing cached prediction data.
- Re-execute the primary analysis notebooks.
- Re-execute the stability notebook.
- Check the prediction-generation workflow.
- Test the interactive visualization locally where the environment allows.
- Confirm that plots and markdown conclusions match the numerical outputs.
- Check that the notebooks execute from a clean kernel in their documented order.
- Ensure paths work from the repository root.

If full inference is expensive, use existing verified caches for the analysis notebooks and perform targeted inference validation separately.

Do not unnecessarily recompute the full dataset.

Do not retrain any model.

Do not silently change the evaluated checkpoints or their preprocessing.

If a dependency or resource prevents validation, report exactly what was not tested rather than claiming success.

## 10. Final scientific conclusions

Every major research story should end with a short evidence-based conclusion.

The final notebook should answer:

- Where do the models differ in their errors?
- What does confidence reveal about those errors?
- Which transformations affect model decisions most strongly?
- Do models respond differently to the same perturbations?
- What do controlled experiments reveal about potential visual dependencies?
- Which apparent explanations are unsupported or confounded?
- What can and cannot be concluded about architectural differences?

Focus on discoveries about model behavior, not just performance rankings.

Use precise language:

- "The results suggest..."
- "Under this intervention..."
- "On the analyzed TEST set..."
- "This does not establish..."
- "A possible explanation is..."

Do not make unsupported causal or generalization claims.

## 11. README and submission cleanup

Update the README to accurately explain:

- Project goal.
- Models and dataset.
- Analysis structure.
- How to reproduce results.
- How to use the interactive visualizations.
- Main findings.
- Scientific limitations.

Check dependencies, broken references, unused files, temporary outputs, and unnecessary generated artifacts.

Keep model and dataset licensing intact.

Do not delete required datasets, checkpoint assets, validated caches, or provenance information just to make the repository smaller.

Avoid adding large unnecessary files.

Keep the final submission focused on the analysis rather than development history.

## 12. Completion criteria

The task is complete only when:

1. The primary analysis tells a coherent, nonredundant story.
2. All major conclusions are supported by actual experimental results.
3. The IG/neutrophil investigation has a defensible conclusion with appropriate limitations.
4. Preprocessing and experimental confounders are explicitly addressed.
5. The interactive visualizations work as documented.
6. Primary notebooks execute cleanly using the intended cached data.
7. Figures are readable and scientifically useful.
8. Reproducibility and provenance are documented.
9. The README accurately reflects the final project.
10. Unnecessary or repetitive analysis is removed from the submission path.

Make the changes directly on `HeuVik2`, unless repository safety considerations require a separate working branch.

Preserve existing uncommitted user work.

Use meaningful commits.

At the end, provide a concise report containing:

- What you changed.
- Which investigations were removed or consolidated and why.
- Any new experiments and why they were necessary.
- The strongest final scientific findings.
- Validation/tests actually performed.
- Remaining limitations.
- Final commit SHA and working-tree status.

**Important operating principle:**

Do not optimize for the quantity of plots, experiments, or code.

Optimize for a clean, convincing, technically correct black-box investigation whose conclusions can be defended in front of the course instructors.

Finish the project autonomously, making reasonable decisions based on the evidence already available. Do not stop at a plan or audit. Implement, validate, document, and commit the finished work.</WritingBlock>

I would give this to **Claude Opus 4.5/4.6 or another strong reasoning-oriented coding agent**, with access to the checked-out repository and a Python environment.

The most important constraint is that the agent should not interpret “finish everything” as “add as much analysis as possible.” Given the current branch, the biggest likely improvement is making the existing experiments form a concise, defensible scientific argument.

---

## 4. User | 2026-11-10T02:36:22.368Z

Message ID: `bbb21ed6-3621-4952-b5ba-8dc26f69185e`

no what this prompt is way too big [expletive removed] are you instructing it to do

---

## 5. Assistant | 2026-11-10T02:36:23.863Z

Message ID: `017dc5e8-1331-4753-887b-8fbcfcc1dfe3`

You're right. I overcomplicated it. The prompt was basically instructing your agent to review and potentially rebuild the entire project instead of just finishing the remaining work.

The branch already has substantial analysis. We should preserve it, fix genuine problems, remove redundancy, and finish the presentation.

Here's the prompt I'd actually use:

<WritingBlock id="58413" variant="standard">Finish the `HeuVik2` branch of `jseibezeder/AI_and_Visualization_Project`.

The analysis is already largely complete. Do not redesign the project or introduce lots of new experiments.

1. Review the existing notebooks, visualizations, and results. Identify actual gaps, redundant investigations, and unsupported conclusions.
2. Consolidate repetitive analysis, especially overlapping transformation plots. Keep visualizations that provide distinct insights.
3. Check that the recent immature-granulocyte/neutrophil investigation reaches a meaningful, evidence-based conclusion. Only extend experiments if an important question remains unresolved.
4. Improve explanations and conclusions so the notebooks clearly communicate what we learned about ResNet18, ResNet50, and ViT behavior.
5. Check experimental correctness, reproducibility, and whether the notebooks run successfully.
6. Clean up the submission structure and README without unnecessarily changing working code.

Keep the black-box focus of the assignment. Avoid overengineering, unnecessary experiments, and cosmetic changes.

**Make the necessary changes directly, test them, and commit them to `HeuVik2`.**

Finally, briefly summarize what you changed, what you removed, and whether anything important remains unresolved.</WritingBlock>

That's enough direction for a capable coding agent. It lets the agent make decisions based on the actual repository instead of following a massive checklist that may cause unnecessary work.
