# Prompts of this chat

All user prompts in chronological order. Attachments are noted in brackets.

---

## Prompt 1

We are working on a AI and Visualisation project. We compare a ViT with a Resnet trained on bloodmnist. in phase 1 of the project we investigated model behavior. for this we looked at the label distribution on a t-sne plot, which classes are often misclassified and how the missclassifications and model confidence changed under rotation and cropping. Our hypothesis was that both models should be more or less rotation invariant since the blood cells do not have a natural rotation and that they are susceptible to cropping since cell size matters a lot to differentiate the cell types. We were able to show this successfully. In phase 2, we want to look into the model and find out why. By now we checked how hidden representations evolve over the layers and what areas the models look at using lime and saliency maps. First, answer: How can we connect our hypothesis from phase 1 to the investigations we did in phase 2? Secondly, suggest other, similar visual investigations that answer the hypothesis.

---

## Prompt 2

We found that "size matters" i.e. cropping makes prediction harder. What is the best way to visually investigate this in phase 2?

---

## Prompt 3

These are the data augmentations used:
```python
if "rotation" == data_aug:
                #transform = transforms.RandomRot(degrees=90)
                batch_imgs = np.stack([
                    np.rot90(img, k=np.random.randint(4)).copy()
                    for img in batch_imgs
                ])
            elif "croping"  == data_aug:
                data_dim = batch_imgs[0].shape[:2]
                transform = transforms.RandomResizedCrop(size=data_dim, scale=(0.8, 1.0), ratio=(0.9, 1.1))
```
Make suggestions on what would be the most important visualisation in phase 2 connecting the results to phase 1. keep your answer short.

---

## Prompt 4
[pasted code]

does this code implement the layerwise drift you suggested? if so, what is clean-image distance?

---

## Prompt 5

[Attached: `phase2_visuals.ipynb`]

Consider the notebook attached. Create code that i can paste into the last code cell that implements the following: choose one sample of class 0 that gets misclassified as 5 under  cropping. create a 3x4 plot. 1st row: original image, 2nd row: image rotated by 90°, 3rd row: 80% crop. 1st col: rgb image, 2nd col: saliency map, 3rd col: lime, 4th col: confusion matrix of classes 0 and 5.

create code another cell, that implements the layerwise drift.

---

## Prompt 6

Consider the notebook attached to the message above. Create code that i can paste into the last code cell that implements the following: choose one sample of class 0 that gets misclassified as 5 under  cropping. create a 3x4 plot. 1st row: original image, 2nd row: image rotated by 90°, 3rd row: 80% crop. 1st col: rgb image, 2nd col: saliency map, 3rd col: lime, 4th col: confusion matrix of classes 0 and 5.

create code another cell, that implements the layerwise drift.

---

## Prompt 7

change the first code cell you created: remove the margin from the title and image subtitles. dont use the short names but full names. change the image subtitles in the first col to "prediction: basophil (0)" and "prediction: monocyte (5)" for the confusion matrix use class labels 0 and 5 not short names. also add a variable cand_id, that is set to 0 by default. 0 means, the most clearly flipped candidate is chosen, 1 means the 2nd most clearly flipped candidate is chosen etc.

---

## Prompt 8

[Attached: `1796766530275_image.png` (the 3x4 plot for resnet50, TEST 2933)]

interpret the plot attached. also explain why the third example is missclassified even though there is more blue then red

---

## Prompt 9

summarize the findings in a few keywords

---

## Prompt 10

the bean in the cell is the nucleus, right?

---

## Prompt 11

Create a markdown file of all prompts of this chat
