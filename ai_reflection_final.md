## Documentation of AI use — Phase II
AI-aided pair: Theresa König (K12105472) and Jakob Seibezeder (K12208532).

For Phase II, we continued our investigation of BloodMNIST with ResNet18, ResNet50 and ViT, focusing on the confusion between the classes immature granulocytes, monocytes and neutrophils and how data augmentation changes the predictions and representations.

### AI-assisted investigation and visualization

The ideas on what to implement was largly done by us, but suggestions from ChatGPT and Claude about further plots were also part of the process.  AI allowed us to explore a broader range of methods, including signed attribution maps, nearest-neighbor analysis, linear probing, CKA and deletion and insertion curves. It also facilitated the implementation and refinement of visualizations, allowing us to test ideas before deciding whether they were worth including in the final analysis.

Similar to Phase I, the AI tended to suggest more investigations than necessary. Many proposed visualizations presented overlapping information, making human intervention important when deciding which experiments were worth pursuing. Some visualizations that we eventually considered unnecessary nevertheless influenced our understanding of the models and helped guide subsequent investigations.


### Failure patterns and emerging best practices
A recurring failure pattern across both phases was the AI's tendency to prioritize the number of experiments over their analytical value. It was less reliable at judging whether a visualization contributed new information and sometimes offered plausible explanations that were not directly supported by the results.

Overall, AI was most helpful for explaining unfamiliar techniques and supporting generation and refinement of visualizations.  It was less reliable at judging the relevance of experiments and distinguishing observations from speculative explanations. Across both phases, we found that AI works best as a collaborative tool for exploration, while the selection of research questions, interpretation of results and final conclusions should remain human decisions.

### Most important prompts
- ok i got an idea code it: for each model exract the hidden reps per layer as you already do and visualize them with the right classes as tsne, as done in phase 1.
- but thats still not fully what i wanted, can you come up with a salency map for the rotated and croped version for all in comparision to the original image
- ok the phase_2 file has some added code so do not delete this, now do linear probing on the various representions through layers and compare them with the data aug techniques, for each model a lineplot with 3 lines, one per setting and 4 points for the 4 layers as already done

This prompts produced or refined plots that were most influencal to our understanding.

### Comparison with the human-only pair
After we discussed our research directions with the other pair, we came to following conclusions. While the human-only pair mainly focused on which sections of the images are important for the prediction and focused on using predefined libraries for visualizations. The AI-aided pair took the same approach, but extended the approaches, by applying the visualizations to data augmented images and averaging over them. A direction only the AI-aided pair took, is to investigate how the representations of the images evolve throughout the model. This led to further findings, which are added in the [supplementary file]\(suppl.md). Especially interesting was that the human-aided pair look at the decision boundaries of the models, which the AI-aided pair did not investigate.
