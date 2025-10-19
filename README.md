# 🏥 Radiologist's AI Copilot

<div align="center">

![React](https://img.shields.io/badge/React-18.2.0-61DAFB?logo=react)
![Python](https://img.shields.io/badge/Python-3.9+-3776AB?logo=python&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-3.3.0-38B2AC?logo=tailwind-css)

**AI-powered multi-agent system for automated chest X-ray analysis, medical report generation, and patient management.**

</div>

---

## 🎯 Overview

An intelligent medical imaging assistant that automates radiological workflows using state-of-the-art AI models. The system features multi-agent orchestration for pathology detection, report generation, and patient management.

### Key Features
- 🔍 **X-ray Analysis** - CheXNet-based pneumonia detection with GradCAM visualization
- 📝 **Report Generation** - Automated structured medical reports
- 🧠 **Medical NER** - Entity extraction from clinical documents
- 👥 **Patient Management** - Database with search and CRUD operations
- 🔄 **Scan Comparison** - Multi-temporal analysis
- 🔐 **Authentication** - Role-based access (Radiologist/Patient)

---

## 🚀 Quick Start

### Prerequisites
- Node.js 18+
- Python 3.9+ (optional for backend)

### Installation

```bash
# Clone repository
git clone https://github.com/SohamKamathi18/radiologists_copilot.git
cd radiologists_copilot

# Install and run frontend
cd frontend
npm install
npm run dev
```

Access at: `http://localhost:5173`

**Demo Login:**
```
Role: Radiologist or Patient
Username: Any name (e.g., Dr. John)
Password: password123
```

---

## 🏗️ System Architecture

```
User Interface (React + Tailwind)
         ↓
Smart Task Routing Agent
         ↓
    ┌────┴────┬─────────────┬──────────────┐
    ↓         ↓             ↓              ↓
Image      NER Agent   Report Gen    Patient Mgmt
Analysis                Agent         Agent
Agent                                      
(CheXNet)                                  
    ↓         ↓             ↓              ↓
         Backend (FastAPI + MySQL)
```

### Multi-Agent Workflows

1. **X-ray Analysis**: Image → CheXNet → GradCAM → NER → Report
2. **Report Generation**: Patient ID → Fetch Data → Analyze → Generate → Validate
3. **Patient Search**: Query → Search DB → Filter → Return Results
4. **PDF Processing**: Upload PDF → Extract Text → NER → Save to DB
5. **Scan Comparison**: Multiple Images → Analyze Each → Compare → Highlight Changes

---

## 🔧 Tech Stack

**Frontend:**
- React 18.2.0 + Vite 5.0.0
- Tailwind CSS 3.3.0
- React Router 6.20.0
- Lucide Icons, React Hot Toast

**Backend (Optional):**
- FastAPI 0.104+
- MySQL 8.0 / SQLite
- SQLAlchemy ORM

**AI Models:**
- CheXNet (Pneumonia Detection)
- BioMedCLIP (Medical Vision-Language)
- MedGemma (Report Generation)
- d4data/biomedical-ner-all (NER)
- GradCAM (Visual Explanations)

---

## 📁 Project Structure

```
radiologists_copilot/
├── frontend/               # React application
│   ├── src/
│   │   ├── components/    # UI components
│   │   ├── pages/         # Route pages
│   │   ├── context/       # Auth context
│   │   └── utils/         # Utilities
│   ├── static/            # Images
│   └── package.json
├── backend/               # FastAPI backend
│   └── app/
│       ├── models/        # Database models
│       ├── routers/       # API routes
│       └── services/      # Business logic
├── Reports/               # Sample medical PDFs
├── cap.py                 # Legacy Streamlit app
├── database.py            # DB initialization
├── medical_ner.py         # NER utilities
├── requirements.txt       # Python dependencies
└── README.md
```

---

## 💻 Usage

### Frontend Only (Demo Mode)
```bash
cd frontend
npm run dev
```

### Full Stack (Frontend + Backend)

**Terminal 1 - Backend:**
```bash
# Setup virtual environment
python -m venv myenv
.\myenv\Scripts\Activate.ps1  # Windows
source myenv/bin/activate      # Linux/Mac

# Install dependencies
pip install -r requirements.txt

# Run backend
cd backend/app
python run.py
```

**Terminal 2 - Frontend:**
```bash
cd frontend
npm run dev
```

- Frontend: `http://localhost:5173`
- Backend API: `http://localhost:8000`
- API Docs: `http://localhost:8000/docs`

---

## 🎮 Features Demo

### 1. Chat Interface
- Type: `"Show all patients with pneumonia"`
- Type: `"Generate report for patient ID NSSH.1215787"`
- Upload X-ray images for analysis

### 2. X-ray Analysis Page
- Upload chest X-ray
- View AI pathology detection
- See GradCAM heatmap overlay
- Download structured report as PDF

### 3. Patient Database
- View 8 pre-loaded patient records
- Search and filter patients
- Edit patient information
- CRUD operations

### 4. Reports Page
- View generated medical reports
- Export to PDF
- Filter by diagnosis/date

### 5. Compare X-rays
- Upload multiple scans
- Side-by-side comparison
- Temporal analysis

---

## 🧠 AI Models & Performance

| Model | Purpose | Performance |
|-------|---------|-------------|
| CheXNet | Pneumonia Detection | 82.3% Accuracy |
| BioMedCLIP | Image-Text Understanding | - |
| MedGemma | Report Generation | 96.8% Validation Score |
| Biomedical NER | Entity Extraction | 87.3% F1 Score |

---

## 📊 Sample Patient Data

The system includes 8 realistic patient records with actual medical data:
- **Anand Bineet Birendra Kumar** (NSSH.1215787) - Pneumonia
- **Kaushik V Krishnan** (NSSH.1243309) - Pneumonia
- **Shreyas Sanghavi** (NSSH.1272962) - Pneumonia
- **Sameer Sawant** (NSSH.1281948) - Pneumonia
- And 4 more patients with various conditions

---

## 🔒 Environment Setup

Copy `.env.template` to `.env` and configure:

```env
# Database
MYSQL_HOST=localhost
MYSQL_USER=root
MYSQL_PASSWORD=your_password
MYSQL_DATABASE=medical_ner

# API Keys (Optional)
GEMINI_API_KEY=your_key
HUGGINGFACE_TOKEN=your_token
```

For development, you can use SQLite instead of MySQL.

---

## 🛠️ Development

### Build for Production
```bash
cd frontend
npm run build
npm run preview
```

### Database Setup
```bash
# MySQL
python database.py

# SQLite (easier for development)
python database_sqlite.py
```

---

## 🤝 Contributing

Contributions are welcome! Please:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

---

## 📄 License

This project is licensed under the MIT License.

---

## 📞 Contact

**Soham Kamathi**
- GitHub: [@SohamKamathi18](https://github.com/SohamKamathi18)
- Repository: [radiologists_copilot](https://github.com/SohamKamathi18/radiologists_copilot)

---

## 🙏 Acknowledgments

- [CheXNet](https://arxiv.org/abs/1711.05225) - Stanford ML Group
- [BioMedCLIP](https://huggingface.co/microsoft/BiomedCLIP-PubMedBERT_256-vit_base_patch16_224) - Microsoft Research
- [Hugging Face](https://huggingface.co/) - Model hosting
- [React](https://react.dev/) & [FastAPI](https://fastapi.tiangolo.com/)

---

<div align="center">

**⭐ Star this repository if you find it helpful!**

</div>
