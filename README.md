# 🧬 Genomic Pattern Finder

A hybrid **quantum-classical machine learning** web application built with Django that analyzes genomic variants from VCF files, predicts genetic disease risks, and generates detailed PDF diagnostic reports.

---

## 🌟 Features

- 📂 **VCF File Upload** — Accepts standard `.vcf` genomic variant files
- 🔬 **ClinVar Lookup** — Matches variants against a prebuilt ClinVar lookup index
- ⚛️ **Hybrid Quantum-Classical Model** — Uses PennyLane quantum circuits combined with PyTorch for disease classification
- 🧪 **Mutation Analysis** — Classifies variants as Pathogenic / Likely Pathogenic / Uncertain Significance / Likely Benign
- 📊 **Risk Categorization** — Labels each variant as HIGH RISK, MODERATE RISK, or LOW RISK
- 📄 **PDF Report Generation** — Produces a detailed genomic diagnostic PDF report for each patient
- 🌐 **Django Web Interface** — Clean UI for submitting, analyzing, and downloading reports

---

## 🧠 Predicted Disease Categories

| # | Disease |
|---|---------|
| 1 | Hereditary Cancer Syndrome |
| 2 | Genetic Cardiovascular Disorder |
| 3 | Genetic Diabetes Disorder |
| 4 | Hereditary Neurological Disorder |
| 5 | Other Genetic Disorder |

---

## 🗂️ Project Structure

```
genome/                         # Django project root
├── app1/                       # Main application
│   ├── ML/                     # ML model files (not included in repo — see below)
│   │   ├── hybrid_quantum_genomic_model.pth
│   │   ├── lookup.pkl
│   │   ├── scaler.pkl
│   │   └── review_map.pkl
│   ├── views.py                # Core logic: VCF parsing, inference, PDF generation
│   ├── models.py
│   ├── urls.py
│   └── migrations/
├── genome/                     # Django settings & URL config
│   ├── settings.py
│   └── urls.py
├── templates/                  # HTML templates
│   ├── home.html
│   ├── analysis.html
│   ├── result.html
│   └── base.html
├── static/                     # Static assets (CSS)
├── media/                      # Uploaded VCF files & generated PDFs (auto-created)
├── manage.py
└── requirements.txt
```

---

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/krutika-26/Genomic_Pattern_Finder..git
cd Genomic_Pattern_Finder.
```

### 2. Create & Activate a Virtual Environment

```bash
python -m venv env

# Windows
env\Scripts\activate

# macOS/Linux
source env/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Place ML Model Files

Download and place the following files into `app1/ML/`:

| File | Description |
|------|-------------|
| `hybrid_quantum_genomic_model.pth` | Trained hybrid quantum-classical PyTorch model |
| `lookup.pkl` | ClinVar variant lookup index (pandas DataFrame) |
| `scaler.pkl` | Feature scaler (sklearn) |
| `review_map.pkl` | ClinVar review status score mapping |

> ⚠️ These files are **not included** in the repository due to their large size. Place them manually in `app1/ML/`.

### 5. Apply Migrations

```bash
python manage.py migrate
```

### 6. Run the Development Server

```bash
python manage.py runserver
```

Then open your browser and visit: **http://127.0.0.1:8000/**

---

## 🚀 Usage

1. Navigate to the home page
2. Upload a `.vcf` genomic variant file
3. Enter a Patient ID
4. Click **Analyze** to identify high-risk variants
5. Click **Generate Report** to run the quantum model and download the PDF report

---

## 📦 Requirements

Key dependencies (see `requirements.txt` for full list):

| Package | Purpose |
|---------|---------|
| Django | Web framework |
| PyTorch | Deep learning |
| PennyLane | Quantum ML circuits |
| pandas / numpy | Data processing |
| joblib | ML model serialization |
| pyvcf | VCF file parsing |
| reportlab | PDF report generation |
| scikit-learn | Feature scaling |

---

## 🔒 Notes

- `db.sqlite3` is included for development convenience but should **not** be used in production.
- The `media/` directory is auto-created at runtime for uploaded files and generated reports.
- `env/` (virtual environment) is excluded from version control via `.gitignore`.

---

## 🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

---

## 📜 License

This project is intended for **research and educational purposes only**.

> ⚠️ **Disclaimer:** This tool is not a certified medical diagnostic device. Predictions are for research use only and should not be used for clinical decisions.
