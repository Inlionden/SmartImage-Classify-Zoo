
# 🧠 Image Classification with CNN

## 🚀 Model Overview

- **Model Type:** Convolutional Neural Network (CNN)
- **Framework:** PyTorch
- **Task:** Binary Image Classification (e.g., Cats vs Dogs)
- **Loss Function:** Binary Cross Entropy
- **Optimizer:** Adam
- **Epochs:** 5

### 🧾 Training Summary

| Epoch | Train Loss | Train Acc | Val Loss | Val Acc |
|-------|------------|-----------|----------|---------|
| 1     | 0.6273     | 65.10%    | 0.5386   | 72.42%  |
| 2     | 0.5137     | 75.08%    | 0.4735   | 78.02%  |
| 3     | 0.4362     | 79.71%    | 0.4187   | 80.77%  |
| 4     | 0.3497     | 84.50%    | 0.3883   | 82.90%  |
| 5     | 0.2798     | 88.25%    | 0.4223   | 81.10%  |

✅ **Best Validation Accuracy:** ~83% (Epoch 4)

---

## 📊 Features

- Custom CNN architecture with 3+ convolutional layers.
- Live tracking of accuracy and loss.
- Early indications of generalization without overfitting.
- Easy to extend with data augmentation or pretrained models.

---

## 🛠️ How to Run

> Requires Python ≥ 3.8 and PyTorch ≥ 1.12

### 1. Clone this repo

```bash
git clone https://github.com/yourusername/your-repo-name.git
cd your-repo-name
````

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

Or install manually:

```bash
pip install torch torchvision matplotlib
```

### 3. Run the notebook

Open in Jupyter:

```bash
jupyter notebook notebooks/image-classification.ipynb
```

---

## 🧪 Dataset

* Dataset used is assumed to be a binary image classification set.
* You can replace the dataset loader section with any custom dataset directory using `ImageFolder`.

---

## 📈 Future Improvements

* Add data augmentation (e.g., random crop, flip, rotation)
* Use transfer learning (e.g., ResNet, EfficientNet)
* Introduce learning rate scheduling
* Add model saving & loading

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).

---

## 🙌 Acknowledgments

Inspired by standard PyTorch CNN image classification pipelines.

---



# auto-commit
