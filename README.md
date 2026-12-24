# Rice Leaf Disease Classification

Classifies rice leaf images into three diseases using deep learning:
Bacterial leaf blight, Brown spot and Leaf smut.

## Dataset
119 images (40 / 40 / 39), resized to 224 x 224.
Split: 83 training, 18 validation, 18 test.

## Approach
1. Exploratory data analysis
2. Stratified train, validation and test split
3. Data augmentation (flip, rotation, zoom, contrast)
4. Custom CNN baseline and four transfer learning models
5. Evaluation with accuracy, precision, recall, F1 score and confusion matrices

## Results

| Model          | Accuracy | F1 score |
|----------------|----------|----------|
| VGG16          | 88.9%    | 0.882    |
| MobileNetV2    | 83.3%    | 0.830    |
| EfficientNetB0 | 83.3%    | 0.822    |
| ResNet50       | 77.8%    | 0.784    |
| Custom CNN     | 61.1%    | 0.618    |

The notebook also includes a cross-validation model selection pipeline
that has not yet been run on the dataset.

## Tech stack
Python, TensorFlow/Keras, scikit-learn, pandas, Matplotlib, Seaborn

## How to run
1. Open `Rice_Leaf_Disease_Project.ipynb` in Google Colab.
2. Select Runtime > Run all.
3. Upload the dataset ZIP when prompted.

## Limitations
The test set is very small and was also used to choose the best model,
so these results are preliminary.
