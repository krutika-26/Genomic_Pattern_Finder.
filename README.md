# 🧬 Genomic Pattern Finder

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-6.0-092E20?style=for-the-badge&logo=django&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![PennyLane](https://img.shields.io/badge/PennyLane-Quantum_ML-9B59B6?style=for-the-badge)
![License](https://img.shields.io/badge/License-Research_Only-orange?style=for-the-badge)

**A hybrid quantum-classical machine learning web application that analyzes genomic variants, predicts genetic disease risks, and generates detailed PDF diagnostic reports.**

[Features](#-features) · [Architecture](#-architecture) · [Installation](#-installation--setup) · [Usage](#-usage) · [Requirements](#-requirements)

</div>

---

## 🌟 Features

| Feature | Description |
|---------|-------------|
| 📂 **VCF File Upload** | Accepts standard `.vcf` genomic variant files |
| 🔬 **ClinVar Lookup** | Matches variants against a prebuilt ClinVar lookup index |
| ⚛️ **Hybrid Quantum-Classical Model** | Uses PennyLane quantum circuits with PyTorch for disease classification |
| 🧪 **Mutation Analysis** | Classifies variants as Pathogenic / Likely Pathogenic / Uncertain / Likely Benign |
| 📊 **Risk Categorization** | Labels each variant as HIGH RISK, MODERATE RISK, or LOW RISK |
| 📄 **PDF Report Generation** | Produces a detailed genomic diagnostic PDF report per patient |
| 🌐 **Django Web Interface** | Clean UI for submitting, analyzing, and downloading reports |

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

## 🏗️ Architecture

```
                    ┌─────────────────────────────────────┐
                    │         Django Web Interface         │
                    │   (Upload VCF → Analyze → Report)    │
                    └────────────────┬────────────────────┘
                                     │
                    ┌────────────────▼────────────────────┐
                    │          VCF File Parser             │
                    │       (PyVCF → variant list)         │
                    └────────────────┬────────────────────┘
                                     │
                    ┌────────────────▼────────────────────┐
                    │         ClinVar Lookup Index         │
                    │   (pandas DataFrame → feature vec)   │
                    └────────────────┬────────────────────┘
                                     │
              ┌──────────────────────▼──────────────────────┐
              │      Hybrid Quantum-Classical Model          │
              │                                              │
              │  Linear(5→5) → PennyLane Quantum Circuit    │
              │  (AngleEmbedding + StronglyEntanglingLayers) │
              │  → Linear(5→5) → Softmax                    │
              └──────────────────────┬──────────────────────┘
                                     │
                    ┌────────────────▼────────────────────┐
                    │       PDF Report (ReportLab)         │
                    │  Scores + Variants + Mutation Table  │
                    └─────────────────────────────────────┘
```

---

## 🗂️ Project Structure

```
genomic_pattern_finder/
├── app1/                          # Main Django application
│   ├── ML/                        # ML model files (⚠️ not in repo — see below)
│   │   ├── hybrid_quantum_genomic_model.pth   # Trained quantum-classical model
│   │   ├── lookup.pkl                          # ClinVar variant lookup index
│   │   ├── scaler.pkl                          # Feature scaler (sklearn)
│   │   └── review_map.pkl                      # ClinVar review status scores
│   ├── migrations/                # Django DB migrations
│   ├── views.py                   # Core logic: VCF parsing, inference, PDF generation
│   ├── models.py                  # GenomeUpload model
│   ├── urls.py                    # App-level URL routing
│   ├── admin.py
│   └── apps.py
│
├── genome/                        # Django project configuration
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── templates/                     # HTML templates
│   ├── base.html
│   ├── home.html
│   ├── analysis.html
│   └── result.html
│
├── static/                        # Static assets (CSS, JS, images)
├── media/                         # Auto-created: uploaded VCFs & generated PDFs
├── manage.py
└── requirements.txt
```

---

## ⚙️ Installation & Setup

### Prerequisites

- Python 3.10 or higher
- pip
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/amaljithkh/genomic_pattern_finder.git
cd genomic_pattern_finder
```

### 2. Create & Activate a Virtual Environment

```bash
python -m venv env

# Windows
env\Scripts\activate

# macOS / Linux
source env/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Place ML Model Files

> ⚠️ The ML model files are **not included** in this repository due to their large size (the ClinVar lookup index alone is ~43 MB). You must place them manually.

Download and place the following files into `app1/ML/`:

| File | Description |
|------|-------------|
| `hybrid_quantum_genomic_model.pth` | Trained hybrid quantum-classical PyTorch model |
| `lookup.pkl` | ClinVar variant lookup index (indexed pandas DataFrame) |
| `scaler.pkl` | Feature scaler (scikit-learn `StandardScaler`) |
| `review_map.pkl` | ClinVar review status → numeric score mapping |

```
app1/
└── ML/
    ├── hybrid_quantum_genomic_model.pth
    ├── lookup.pkl
    ├── scaler.pkl
    └── review_map.pkl
```

### 5. Apply Migrations

```bash
python manage.py migrate
```

### 6. Run the Development Server

```bash
python manage.py runserver
```

Open your browser and navigate to: **http://127.0.0.1:8000/**

---

## 🚀 Usage

1. **Home Page** — Navigate to `http://127.0.0.1:8000/`
2. **Upload** — Upload a `.vcf` genomic variant file and enter a Patient ID
3. **Analyze** — Click **Analyze** to identify and display high-risk variants
4. **Generate Report** — Click **Generate Report** to run the quantum classification model
5. **Download** — Download the auto-generated PDF diagnostic report

### Sample VCF Format

```
##fileformat=VCFv4.1
#CHROM  POS     ID  REF  ALT  QUAL  FILTER  INFO
1       925952  .   G    A    .     .       .
2       179511  .   C    T    .     .       .
```

---

## ⚛️ Quantum Model Details

The quantum classification model uses **5 qubits** with:
- **AngleEmbedding** — encodes normalized genomic features as rotation angles
- **StronglyEntanglingLayers** — 2 layers of parameterized entangling gates
- **PauliZ expectation values** — 5 measurement outputs mapped to 5 disease classes

The hybrid architecture wraps the quantum circuit as a `TorchLayer` inside a `nn.Sequential` model:

```
Linear(5→5) → [Quantum Circuit] → Linear(5→5) → Softmax
```

---

## 📦 Requirements

Key dependencies (see [`requirements.txt`](requirements.txt) for the full pinned list):

| Package | Version | Purpose |
|---------|---------|---------|
| `django` | 6.0 | Web framework |
| `torch` | latest | Deep learning / quantum layer |
| `pennylane` | latest | Quantum ML circuits |
| `pennylane-torch` | latest | PennyLane–PyTorch integration |
| `pandas` | latest | Data manipulation |
| `numpy` | latest | Numerical computing |
| `joblib` | latest | Model serialization |
| `pyvcf` | latest | VCF file parsing |
| `reportlab` | latest | PDF report generation |
| `scikit-learn` | latest | Feature scaling |

---

## 🔒 Security & Configuration Notes

- **`SECRET_KEY`** — Replace the default Django secret key with a secure value before any public deployment. Use an environment variable:
  ```python
  SECRET_KEY = os.environ.get('DJANGO_SECRET_KEY', 'fallback-only-for-dev')
  ```
- **`DEBUG = False`** — Always set to `False` in production
- **`ALLOWED_HOSTS`** — Add your domain(s) before deploying
- **`db.sqlite3`** — Excluded from version control. Suitable for development only; use PostgreSQL/MySQL in production
- **`media/`** — Auto-created at runtime for uploaded VCF files and generated PDF reports

---

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork this repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m 'Add your feature'`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a Pull Request

For major changes, please open an issue first to discuss the proposed changes.

---

## 📜 License

This project is intended for **research and educational purposes only**.

> ⚠️ **Disclaimer:** This tool is **not a certified medical diagnostic device**. All predictions are for research use only and must **not** be used for clinical decisions or patient care.

---

<div align="center">

Made with ❤️ | Genomic Pattern Finder &copy; 2026

</div>
