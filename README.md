# Handwritten Digit Recognition

Comparison of five classifiers on handwritten digits, with three hyperparameter settings each. ELC activity, Data Analytics.

## Results

| Model | Best setting tried | Test accuracy |
|---|---|---|
| CNN | 64/128 filters, Adam | 98.93% |
| SVM | RBF kernel, C=10 | 97.83% |
| K-Nearest Neighbors | k=3, distance weights | 97.17% |
| Logistic Regression | C=1.0, 100 iterations | 92.62% |
| Decision Tree | entropy, depth 20 | 88.69% |

## Report

[View the project report (PDF)](https://drive.google.com/file/d/1fciEzJXvW4VCjSem_ft9d6hSithHyDft/view?usp=drive_link)

## Dataset

[MNIST](https://github.com/fgnt/mnist): 60,000 training and 10,000 test images, 28x28 grayscale. The notebook downloads it automatically.

## Hyperparameters compared

- **KNN:** k, neighbour weighting
- **SVM:** kernel, C
- **Logistic Regression:** C, maximum iterations
- **Decision Tree:** depth, split criterion
- **CNN:** number of filters, optimizer (Adam, SGD)

## Key observations

- The RBF kernel beat the linear kernel by about 4.3 points.
- With the CNN, Adam beat SGD by about 4.3 points after 3 epochs.
- Logistic Regression and KNN changed little across the settings tried.

## How to run

Upload `Handwritten_Digit_Recognition.ipynb` to [Google Colab](https://colab.research.google.com) and select **Runtime → Run all**.

To run locally:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn tensorflow jupyter
jupyter notebook Handwritten_Digit_Recognition.ipynb
```

## Files

- `Handwritten_Digit_Recognition.ipynb`: code, outputs and confusion matrices
- `Digit_Recognition_Report.pdf`: metrics and observations

## Limitations

- SVM was trained on a random 20,000-image subset.
- CNNs were trained for only 3 epochs.
- Settings were compared on the test set, with one run each.
