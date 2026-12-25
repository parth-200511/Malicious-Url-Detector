# 🛡️ Malicious URL Detection Using Machine Learning

A real-time web application that uses a **Random Forest** machine learning model to detect and classify malicious and phishing URLs. Built with **Python**, **Streamlit**, and **scikit-learn**, featuring a whitelist override system and interactive visualizations.

![Python](https://img.shields.io/badge/Python-3.12-blue)
![Streamlit](https://img.shields.io/badge/Streamlit-1.52-red)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.7-orange)
![License](https://img.shields.io/badge/License-MIT-green)

**Author:** Parth Shivhare  
**Student ID:** 2304921540114  
**Course:** B.Tech  

---

## ✨ Features

### 🎯 Real-Time URL Analysis
* **Instant Detection:** Analyzes URLs in milliseconds (~60 URLs/second throughput)
* **4 Threat Categories:** Benign, Phishing, Malware, Defacement
* **Confidence Scores:** Detailed probability breakdown for each category
* **27 Extracted Features:** URL patterns, character analysis, and domain inspection

### 🎨 Modern User Interface
* **Glassmorphism Design:** Gradient backgrounds with frosted-glass panels
* **Interactive Visualizations:**
  * Real-time confidence gauge (Plotly)
  * Security score radar chart
  * Feature importance bar charts
* **Quick Test Buttons:** One-click testing with pre-populated URLs
* **Responsive Layout:** Works on desktop and mobile screens

### 🔒 Intelligent Security System
* **Whitelist Override:** 150+ trusted domains (Google, GitHub, Microsoft, Netflix, etc.) to reduce false positives
* **Security Recommendations:** Contextual advice based on URL classification
* **Debug Mode:** Transparent model predictions and override decisions

---

## 🧠 Machine Learning Model

* **Algorithm:** Random Forest Classifier
* **Features:** 27 lexical and structural URL characteristics
* **Training Data:** 651,191 URLs (ISCX URL 2016, PhishTank, PhishStorm, Malware Domain List)
* **Classes:** 4 (`benign`, `phishing`, `malware`, `defacement`)
* **Performance:** ~98% Accuracy | ~0.97 Macro F1-Score | ~23ms per URL

### Class Distribution
* **Benign:** 428,103 (65.7%)
* **Defacement:** 96,457 (14.8%)
* **Phishing:** 94,111 (14.5%)
* **Malware:** 32,520 (5.0%)

---

## 🚀 Quick Start (Run Locally)

### Prerequisites
* Python 3.12 or higher
* `pip` package manager
* Virtual environment (recommended)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/parth-200511/Malicious-Url-Detector.git
   cd Malicious-Url-Detector
   ```

2. **Create and activate a virtual environment**
   ```bash
   # Windows (PowerShell)
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1

   # Linux / macOS
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Generate the model files locally**
   *(Because the trained Random Forest model is ~328 MB, `.pkl` files are excluded from GitHub via `.gitignore`.)*
   Open and run `notebooks/malicious_url_detection.ipynb` to generate the model files inside `models/`.

5. **Run the Streamlit app**
   ```bash
   streamlit run app.py
   ```

6. **Open in your browser**
   Navigate to `http://localhost:8501`

---

## 📁 Project Structure

```text
Malicious-Url-Detector/
├── app.py                   # Main Streamlit web application
├── requirements.txt         # Python dependencies
├── README.md                # Project documentation
├── LICENSE                  # MIT License
├── data/
│   └── raw/                 # Dataset directory
├── models/                  # Trained ML models (generated locally)
├── notebooks/
│   └── malicious_url_detection.ipynb  # Analysis & model training
├── tests/                   # Model validation tests & feature checks
├── docs/                    # Detailed documentation
├── reports/                 # Generated test reports (HTML, JSON, TXT)
├── Figues/                  # Visualizations and evaluation plots
└── scripts/                 # Utility scripts
```

---

## 🛠️ Key Technologies

| Technology | Purpose |
| :--- | :--- |
| **Python 3.12** | Core programming language |
| **Streamlit** | Web application framework |
| **scikit-learn** | Machine learning models |
| **Plotly** | Interactive visualizations |
| **pandas** | Data manipulation and analysis |
| **TLD** | Domain extraction and parsing |

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

## 👤 Author

**Parth Shivhare**
* **Course:** B.Tech
* **Student ID:** 2304921540114
* **GitHub:** [@parth-200511](https://github.com/parth-200511)
* **Repository:** [Malicious-Url-Detector](https://github.com/parth-200511/Malicious-Url-Detector)

---

## 📅 Project Status

* **Last Updated:** December 25, 2026
* **Status:** ✅ Active — Local / Offline Ready
