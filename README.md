# Brain Tumor Classification using Voting Classifier & Flask

An end-to-end Machine Learning web application designed to classify brain MRI scans into four categories: **Glioma, Meningioma, Pituitary tumor, or No tumor**.

## 📌 Project Overview
- **Dataset:** Brain MRI Scans (Kaggle Dataset)
- **Image Preprocessing:** Grayscale conversion, resizing to $(128 \times 128)$, pixel normalization ($0-1$).
- **Classifiers Used:** 
  - $K$-Nearest Neighbors ($K=5$)
  - Support Vector Machine (RBF Kernel)
  - Multi-Layer Perceptron (MLP Classifier)
  - **Voting Classifier (Soft Voting Ensemble)** $\rightarrow$ Final Model
- **Deployment:** Flask Web Interface
- 
### Download the Model File
Due to GitHub's file size limits, the trained ensemble model (voting_classifier_model.pkl) is stored separately.
- Download the `.pkl` file from: `[[https://drive.google.com/file/d/1su-fbc9kF6iiZaKwtFC0pgijCGh5qCRq/view?usp=drive_link]]`
- Place the downloaded `voting_classifier_model.pkl` inside the `model/` folder.
  
## 📁 Repository Structure
```text
├── model/
│   └── model.ipynb             # Model training, evaluation & metrics
├── static/                     # Web assets and UI styling
├── templates/
│   └── index.html              # Frontend user interface
├── app.py                      # Flask backend API & prediction routes
├── requirements.txt            # Python dependencies
└── .gitignore                  # Ignored heavy files (data & weights)
