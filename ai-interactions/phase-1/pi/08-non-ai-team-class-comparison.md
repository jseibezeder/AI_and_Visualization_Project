# Supplement: non-AI team comparison and class summaries

Later Phase I follow-up, recorded separately from the original midpoint cutoff. The user supplied the code credited to the non-AI team.

## 1. User | 2026-12-09T13:30:09.342Z

Message ID: `7836767f`

can you extend teh model behavior on phase 1 branch i.e. heuvik2 and add a section (this is after comparing with the non ai team and the code i give you now is from them attribute that) # sample images, mean+var, labels dist

print("Training set size: ", len(t_images))
print("Test set size: ", len(test_images))

# fig, axes = plt.subplots(2,8,figsize=(15,5))
# for i in range(8): 
#     class_img = t_images[t_labels==i]
#     axes[0,i].imshow(class_img[0])
#     axes[0,i].title.set_text(f"Label: {i}")
#     axes[1,i].imshow(class_img[1])
#     axes[1,i].title.set_text(f"Label: {i}")

# plt.tight_layout()
# plt.show()

class_names = [
    "Basophil", "Eosinophil", "Erythroblast", "Immature Granulocytes",
    "Lymphocyte", "Monocyte", "Neutrophil", "Platelet"
]

fig, axes = plt.subplots(2, 8, figsize=(15, 5))
for i in range(8):
    class_img = t_images[t_labels == i]
    title_str = f"label: {i}\n{class_names[i]}"
    
    axes[0, i].imshow(class_img[0])
    axes[0, i].set_title(title_str)
    axes[0, i].axis("off")
    
    axes[1, i].imshow(class_img[1])
    axes[1, i].set_title(title_str)
    axes[1, i].axis("off")

plt.tight_layout()
plt.show()

fig, axes = plt.subplots(2,8,figsize=(15,5))
for i in range(0,8):
    class_img = t_images[t_labels==i]
    mean_image = np.mean(class_img, axis=(0,), dtype=np.int64) 
    var_image = np.var(class_img, axis=(0,), dtype=np.int64) 
    var_image_gray = np.mean(var_image, axis=-1)
    var_image_gray = var_image_gray/np.max(var_image_gray)
    axes[0,i].imshow(mean_image)
    axes[0,i].title.set_text(f"Mean image {i}")    
    im_var = axes[1,i].imshow(var_image_gray)
    axes[1,i].title.set_text(f"Var image {i}")   
fig.subplots_adjust(right=0.88, wspace=0.35, hspace=0.65)
cax = fig.add_axes([0.90, 0.13, 0.012, 0.28])
fig.colorbar(im_var, cax=cax, label="Normalized variance")
plt.show()



true_labels = np.bincount(test_labels)
pred_labels = np.bincount(test_predictions["resnet18"]["no_aug"])
df = pd.DataFrame({"Class": np.arange(8), "Label Count": true_labels, "Predicted labels": pred_labels})
#fig = px.bar(df,x="Class", y=["True labels", "Predicted labels"],barmode="group")
fig = px.bar(df, x="Class", y="Label Count", title="Class Distribution in Test Set")
fig.update_layout(showlegend=False)
fig.show() and then i want the difference between the class 3 and class 5 (for mean and variance) as an extions on why the high confidence errors happen there

---

## 2. Assistant | 2026-12-09T13:30:16.894Z

Message ID: `b7504791`

I’ll add this to `02_model_behavior.ipynb` on `HeuVik2`, credit the non-AI team’s code, and compare classes 3 and 5. I’ll treat the mean/variance comparison as descriptive evidence, not proof of why individual errors occur.

---

## 3. User | 2026-12-09T13:31:10.246Z

Message ID: `5ee6393c`

and after calculating that give me the path of this notebook

---

## 4. User | 2026-12-09T13:31:18.922Z

Message ID: `f143fea0`

(and add this to the ai interactions
