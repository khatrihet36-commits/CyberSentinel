# 🛡️ CyberSentinel – AI-Powered Cybersecurity Threat Detection

CyberSentinel is a Machine Learning-based cybersecurity application designed to analyze network traffic, detect potential cyber threats, and classify suspicious activities.

The application provides an interactive dashboard built with Streamlit, allowing users to upload network traffic datasets and receive predictions using trained Machine Learning models.

## 🚀 Live Demo

**Try CyberSentinel:** https://cybersentinel-m7kfxposcnlnuyxucp3jbj.streamlit.app/

## ✨ Features

- **Network Traffic Analysis:** Analyze uploaded network traffic datasets.
- **Intrusion Detection:** Identify potentially malicious network activities.
- **Attack Classification:** Classify detected traffic using a trained category prediction model.
- **Machine Learning:** Uses trained and compressed ML models for predictions.
- **CSV File Upload:** Upload network traffic data in CSV format.
- **Interactive Dashboard:** Visualize results through a Streamlit interface.
- **Data Visualization:** Uses Plotly for interactive visualizations.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Streamlit | Interactive web application |
| Pandas | Data processing |
| NumPy | Numerical operations |
| Scikit-learn | Machine Learning |
| Joblib | Model loading |
| Plotly | Data visualization |

## 🧠 Machine Learning Models

CyberSentinel uses two trained Machine Learning models:

1. **Network Detection Model:** Analyzes network traffic and predicts potential threats.
2. **Category Classification Model:** Classifies network traffic into relevant categories.

The trained models are stored in compressed or optimized `.pkl` files.

## 📂 Project Structure

```text
CyberSentinel/
│
├── data/
│
├── models/
│   ├── cybersentinel_model_compressed.pkl
│   └── cybersentinel_category_model_final.pkl
│
├── utils/
│
├── app.py
├── compress_models.py
├── retrain_category_model.py
├── test.py
├── requirements.txt
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/CyberSentinel.git
```

### 2. Navigate to the project directory

```bash
cd CyberSentinel
```

### 3. Create a virtual environment

```bash
python -m venv .venv
```

### 4. Activate the virtual environment

**Windows:**

```bash
.venv\Scripts\activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the application

```bash
streamlit run app.py
```

The application will open in your browser.

## 📊 Dataset

The project folder includes UNSW-NB15 training and testing CSV datasets used in the project workflow.

The application also supports uploading network traffic data through its CSV upload interface.

Dataset files are not included in this GitHub repository.

## 🎯 Project Objectives

- Develop a Machine Learning-based cybersecurity threat detection system.
- Analyze network traffic to identify suspicious activities.
- Classify potential network attacks.
- Provide an easy-to-use interactive dashboard.
- Demonstrate the practical application of Machine Learning in cybersecurity.

## 🔮 Future Improvements

- Real-time network traffic monitoring.
- Improved threat detection accuracy.
- Integration with additional Machine Learning models.
- Automated security alerts.
- Enhanced dashboard and reporting features.

## 👨‍💻 Author

**Het Khatri**

B.E. Computer Science and Engineering

Cybersecurity | Machine Learning | Python

## ⚠️ Disclaimer

CyberSentinel is an academic and educational cybersecurity project. Its predictions should not be treated as a replacement for professional security monitoring or incident response systems.

---

⭐ If you find this project interesting, consider giving the repository a star!
