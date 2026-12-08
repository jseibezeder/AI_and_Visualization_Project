## Additional research findings

In Phase 2 the AI-aided pair looked into how the presentations of the molecules changed throughout the layers of the models. Our main question was: How do the represenstions change through the layers and can an earlier representation help against data augmentation? This is split into 2 parts:

#### How do the representations change throughout the layer?
We first investigated how the representation of the image changes throughout the models. This was conducted in two ways. We first use linear probing, which is training a single linear layer on the frozen representations, and investigated how the accuracy changes through the layers:
![alt text](imgs/image1.png)
We can see that the performance could already be increase dramatically after 1 layer, but more layer lead to better recall.

The second approach we took is to use TSNE to downproject the representation and maybe see formation of cluster in the classe. Due to visual cluttering we just proceed to show single example, that of the Vision Transfoerm, but all the cases can be seen in the [code files](visualization/phase2_visuals.ipynb). 
![alt text](imgs/image2.png)

This very nicely shows how the classes are seperated into clusters, however some points are still in the erong cluster, leading to misclassifications. The immature granulocyte cluster (color purple), was the most misclassified example as we analyised in Phase 1. Investigating this cluster in the graphic, we can see in earlier layers the prurple points are scattered across the plot, while other classes already form clusters. This also shows that this class is very hard to distinguish, confirming the results from Phase 1.

#### Can earlier representations help against data augmentation?
Further we investigated how the hidden representations are affected by data augmentaion and if they may be better representative than the final prediction. We viusalized this in the following plot.
![alt text](imgs/image3.png)
We can see that rotation roughly affects all the representations equally, so earlier represenations do not help in the classification task. When looking at cropping, this strongly affects the performance. In Phase 1 we already argued, that due to size changes of the blood cells, all the predictions of all models is affected. However, this plot reveals that representations from the Vision Transformer perform better halfway through the model(at step B6). This could be since, as we have shown in the presentation, the Transformer overfits on the data background. Hidden representation can be more general and less specific and therefore increase recall.