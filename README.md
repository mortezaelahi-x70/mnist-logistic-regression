# MNIST Logistic Regression Classifier

Logistic Regression model trained on the MNIST dataset using PyTorch for data loading.  
Includes confusion matrix and ROC curve visualizations for multi-class classification.

---

## 🛠 Features
- Logistic Regression classifier
- Multi-class classification (10 classes)
- Confusion matrix visualization
- ROC curve and AUC for each class
- Easy to run with minimal setup

---

## 📂 Project Structure

```
mnist-logistic-regression/
 ├── logistic_mnist.py      # Main Python script
 ├── README.md              # This file
 ├── requirements.txt       # Dependencies
 └── data/                  # MNIST dataset (downloaded automatically)
```

---

## ⚡ How to Run

1. Create a virtual environment:

```bash
python -m venv venv
# Activate environment:
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Run the project:

```bash
python logistic_mnist.py
```

---

## 🧰 Requirements

- Python 3.8+  
- torch  
- torchvision  
- scikit-learn  
- matplotlib  
- numpy  

---

## 📄 License

MIT License
