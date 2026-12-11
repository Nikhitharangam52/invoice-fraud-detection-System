# 🛡️ Invoice Fraud Detection System

An AI-powered invoice analysis application built using Python and Streamlit. It uses Machine Learning anomaly detection and Optical Character Recognition (OCR) to identify potentially suspicious invoices.

## 🚀 Project Overview

The Invoice Fraud Detection System analyzes invoice data from CSV files and invoice images. It extracts invoice information, evaluates unusual patterns, calculates risk scores, and highlights potentially fraudulent transactions.

## ✨ Features

- **CSV Upload:** Upload invoice datasets for analysis.
- **OCR Processing:** Extract invoice details from uploaded images.
- **Machine Learning:** Detect unusual invoice patterns using anomaly detection.
- **Risk Assessment:** Calculate risk scores and categorize suspicious invoices.
- **Fraud Analysis:** Display possible fraud reasons and risk levels.
- **Interactive Dashboard:** Visualize invoice statistics and suspicious vendors.
- **Report Download:** Download fraud analysis results as a CSV file.

## 🛠️ Technologies Used

- Python
- Streamlit
- Pandas
- NumPy
- Scikit-learn
- Pytesseract (OCR)
- Tesseract OCR
- Matplotlib

## 📂 Project Structure

```text
fraud-detection/
│
├── app1.py
├── data_loader.py
├── data_preprocessing.py
├── generate_synthetic_data.py
├── logger_config.py
├── model_saver.py
├── model_training.py
├── train_detect_fraud.py
├── requirements.txt
├── packages.txt
├── models/
├── test_data/
└── README.md
```

## ⚙️ Installation and Setup

1. Clone the repository:

```bash
git clone https://github.com/Nikhitharangam52/invoice-fraud-detection-System.git
```

2. Navigate to the project folder:

```bash
cd invoice-fraud-detection-System
```

3. Create a virtual environment:

```bash
python -m venv venv
```

4. Activate the environment on Windows:

```bash
venv\Scripts\activate
```

5. Install dependencies:

```bash
pip install -r requirements.txt
```

6. Install Tesseract OCR and configure its executable path if it is not automatically detected.

7. Run the application:

```bash
streamlit run app1.py
```

## 📊 How It Works

1. Upload an invoice CSV file or invoice image.
2. Extract and process invoice information.
3. Apply feature engineering and machine learning analysis.
4. Calculate anomaly scores and risk levels.
5. View suspicious invoices and analysis charts.
6. Download the analysis report.

## ⚠️ Disclaimer

This application identifies potentially suspicious invoice patterns. A flagged invoice is not necessarily confirmed fraud. All results should be reviewed and verified by a human.

## 👩‍💻 Author

**Sai Nikhitha Rangam**

GitHub: [Nikhitharangam52](https://github.com/Nikhitharangam52)
