## Additional research findings

In Phase 2, the AI-aided pair looked into how the presentations of the molecules changed throughout the layers of the models. Our main question was: How do the representations change throughout the layers and whether earlier representation can help robustness against data augmentation? We split this analysis into two parts.

#### 1. How do the representations change throughout the layer?
First, we investigated how the representation of the image changes throughout the model's layers. This was conducted in two ways. We first use linear probing, which is training a single linear layer on the frozen representations, and investigated how the accuracy changes through the layers:
![alt text](imgs/image1.png)
We find that the prediction accuracy increases throughout the layers and each layer adds to better recall. The most significant accuracy increase already happens after a single layer.

In our second approach, we use T-SNE to downproject the representation to investigate the formation of clusters. For the sake of demonstration, we proceed to show only the flow through Vision Transformer, the other models can be found in our [Group 1 Phase II notebook](group1/phase2_visuals.ipynb). 
![alt text](imgs/image2.png)

This nicely shows how the classes are separated into clusters, however we find some points that are still assigned to the wrong cluster, leading to misclassifications. Immature Granulocytes (class 3, color purple) was the most misclassified class, which we also found in our analysis of Phase 1. When we investigate this class in the T-SNE plot, we see that purple points are scattered across all clusters in earlier layers and only form a separable cluster in later layers. This confirms that this class is hard to distinguish, aligning with our results from Phase 1.

#### 2. Can earlier representations help robustness against data augmentation?
Further, we investigated how the hidden representations are affected by data augmentation and if they may pose better representatives for prediction than the representations in the final layer. We visualized this in the following plot.
![alt text](imgs/image3.png)
We can see that rotation roughly affects all the representations equally, so earlier represenations do not help in the classification task. When looking at cropping, this strongly affects the performance. In Phase 1 we already argued that due to size changes of the blood cells, the predictive power of all models is affected. However, this plot reveals that representations from the Vision Transformer perform better halfway through the model(at step B6). This could be the case because, as we have shown in the final presentation, the Vision Transformer overfits on the data background. Thus, hidden representations can be more general and less specific and therefore increase recall.