# Sequential Healthcare Prediction with RNN, CNN, and RETAIN

This repository contains a portfolio project focused on **sequential deep learning for healthcare prediction**.

The project demonstrates how neural networks can learn from time-ordered patient records, such as diagnosis codes or visit histories, to support prediction tasks like heart failure risk or mortality prediction.

## Project Overview

Healthcare data is often sequential. A patient may have multiple visits over time, and each visit can contain diagnosis codes, procedures, medications, or other clinical information.

This project explores several deep learning approaches for sequential healthcare data:

- Recurrent Neural Networks, or RNNs
- CNN-based models for sequential prediction
- RETAIN, a reverse-time attention model designed for interpretable healthcare prediction

The project is for learning and portfolio demonstration only. It is **not** a medical diagnostic tool.

## Repository Files

```text
sequential-healthcare-rnn-retain-project/
├── README.md
├── .gitignore
├── requirements.txt
├── LICENSE
├── Data_README.md
├── 01_rnn_heart_failure_prediction.ipynb
├── 02_retain_reverse_attention_heart_failure_prediction.ipynb
├── 03_cnn_sequential_mortality_prediction.ipynb
└── 04_rnn_model_building.ipynb
```

## Notebooks

### 1. `01_rnn_heart_failure_prediction.ipynb`

This notebook focuses on using an RNN model for heart failure prediction from sequential patient data.

Main topics:

- Sequential patient visit representation
- RNN model structure
- Training loop setup
- Prediction for binary classification

### 2. `02_retain_reverse_attention_heart_failure_prediction.ipynb`

This notebook focuses on the RETAIN model.

RETAIN is useful in healthcare because it uses attention mechanisms to help identify which visits and clinical features are important for prediction.

Main topics:

- Reverse-time sequence modeling
- Attention weights
- Interpretable healthcare prediction
- Heart failure risk prediction

### 3. `03_cnn_sequential_mortality_prediction.ipynb`

This notebook applies a CNN-style model to sequential clinical data for mortality prediction.

Main topics:

- Sequential mortality prediction
- Convolution over time-based patient records
- Model training and evaluation

### 4. `04_rnn_model_building.ipynb`

This notebook focuses on building and understanding RNN components for sequential healthcare modeling.

Main topics:

- RNN model design
- Input shape handling
- Hidden states
- Training workflow

## Tools and Libraries

This project uses:

- Python
- PyTorch
- NumPy
- pandas
- scikit-learn
- Matplotlib
- Jupyter Notebook

## Data Instructions

The dataset is not included in this repository.

Create a local data folder if you want to run the notebooks:

```text
data/
```

Depending on the notebook, the original course files may expect processed patient datasets such as:

```text
train/
val/
test/
```

or serialized files such as:

```text
*.pkl
*.csv
```

Do not upload private patient data, protected health information, or restricted course datasets to GitHub.

See `Data_README.md` for more details.

## How to Run This Project

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/sequential-healthcare-rnn-retain-project.git
cd sequential-healthcare-rnn-retain-project
```

Replace `YOUR-USERNAME` with your GitHub username.

### 2. Create a Virtual Environment

For Windows:

```bash
python -m venv venv
venv\Scripts\activate
```

For macOS or Linux:

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Required Libraries

```bash
pip install -r requirements.txt
```

### 4. Add the Dataset Locally

Create a folder named:

```text
data/
```

Place the required dataset files inside that folder.

Do not upload the dataset to GitHub unless you have permission.

### 5. Open Jupyter Notebook

```bash
jupyter notebook
```

Then open any of the notebooks:

```text
01_rnn_heart_failure_prediction.ipynb
02_retain_reverse_attention_heart_failure_prediction.ipynb
03_cnn_sequential_mortality_prediction.ipynb
04_rnn_model_building.ipynb
```

## Skills Demonstrated

This project demonstrates:

- Sequential healthcare data modeling
- RNN model building
- RETAIN attention model concepts
- CNN-based sequential prediction
- Binary classification in healthcare
- PyTorch training workflows
- Model evaluation
- GitHub portfolio project organization

## Why This Project Matters

Many healthcare prediction problems depend on time. A patient's clinical history can provide important signals that are not visible from a single visit.

Sequential models can learn patterns across visits and help answer questions such as:

- Does a patient's visit history suggest increased heart failure risk?
- Which previous visits are most important for the prediction?
- Can deep learning models use diagnosis sequences for mortality prediction?

## Important Medical Disclaimer

This repository is for education and portfolio demonstration only.

It should not be used for real diagnosis, treatment, triage, or clinical decision-making. Any real healthcare AI system requires clinical validation, privacy review, regulatory review, and expert supervision.

## Future Improvements

Possible next steps:

- Add final model results to the README
- Add loss and accuracy plots
- Add confusion matrix and classification report
- Add model comparison table
- Improve interpretability visualizations for RETAIN
- Convert repeated code into reusable Python scripts
- Add a Streamlit demo using synthetic sample data

## Author

Created by **Nobel789** as a healthcare AI and deep learning portfolio project.

## License

This project is licensed under the MIT License.
