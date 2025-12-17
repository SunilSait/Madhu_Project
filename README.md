# Intrusion Detection System

This project implements a Machine Learning-based Intrusion Detection System (IDS) using the CIC-IDS 2017 dataset.

## 📋 Prerequisites

Ensure you have **Python 3.x** installed.

You need to install the following Python libraries:
```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

## 🚀 How to Run

1. **Open your terminal** (Command Prompt or PowerShell).
2. **Navigate** to the project folder:
   ```bash
   cd c:\Users\CSD\Desktop\Sunil\Madhu_Project-1
   ```
3. **Execute the script**:
   ```bash
   python code
   ```
   *(Note: If `python` doesn't work, try `py code` or `python3 code`)*

## 📂 Output

- The script will train three models: **Logistic Regression**, **Decision Tree**, and **Random Forest**.
- It will print the **Accuracy** and **Classification Report** for each model.
- A **Confusion Matrix** for the best performing model will be saved as an image file: `confusion_matrix.png`.

## 🛠 Troubleshooting

- **`KeyError: 'label'`**: This usually happens if the CSV headers have extra spaces. The script includes a fix for this, but ensure your dataset format matches the expected `CIC-IDS` structure.
- **`ModuleNotFoundError`**: Run the `pip install` command mentioned in Prerequisites.
