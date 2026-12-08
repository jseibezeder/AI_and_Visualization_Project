## Documentation of AI use — Phase II
AI-aided pair: Theresa König (K12105472) and Jakob Seibezeder (k12208532).

For Phase II, we continued our investigation of BloodMNIST with ResNet18, ResNet50 and ViT, focusing on the confusion between the classes immature granulocytes, monocytes and neutrophils and how data augmentation changes the predictions and representations.

### AI-assisted investigation and visualization

The ideas on what to implement was largly done by us, but suggestions from ChatGPT and Claude about further plots were also part of the process.  AI allowed us to explore a broader range of methods, including signed attribution maps, nearest-neighbor analysis, linear probing, CKA and deletion and insertion curves. It also facilitated the implementation and refinement of visualizations, allowing us to test ideas before deciding whether they were worth including in the final analysis.

Similar to Phase I, the AI tended to suggest more investigations than necessary. Many proposed visualizations presented overlapping information, making human intervention important when deciding which experiments were worth pursuing. Some visualizations that we eventually considered unnecessary nevertheless influenced our understanding of the models and helped guide subsequent investigations.




### Failure patterns and emerging best practices
A recurring failure pattern across both phases was the AI's tendency to prioritize the number of experiments over their analytical value. It was less reliable at judging whether a visualization contributed new information and sometimes offered plausible explanations that were not directly supported by the results.

Overall, AI was most helpful for explaining unfamiliar techniques and supporting generation and refinement of visualizations.  It was less reliable at judging the relevance of experiments and distinguishing observations from speculative explanations. Across both phases, we found that AI works best as a collaborative tool for exploration, while the selection of research questions, interpretation of results and final conclusions should remain human decisions.

### Comparison with the human-only pair
TODO
Differences in research directions, visualization designs and findings between the two pairs should be discussed during the presentation using the actual results of both investigations.
