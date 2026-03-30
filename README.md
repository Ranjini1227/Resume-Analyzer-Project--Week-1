# 📄 ResumeIQ — ATS Resume Analyzer

A full-stack AI-powered resume analyzer that scores your resume against a job description and gives actionable improvements.

## 🚀 Features

- 📊 ATS Score (0-100) with Grade
- ✅ Strengths and Gap Analysis  
- 🔑 Keyword Match and Missing Keywords
- 💡 Prioritized Improvement Suggestions
- 🎯 ATS Optimization Tips
- 📁 Supports PDF, DOCX, and TXT resumes

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React, Create React App |
| Backend | Python, FastAPI |
| AI Model | Groq (LLaMA 3.3 70B) |
| Resume Parsing | pdfplumber, python-docx |
| Package Manager | uv |

## 📁 Project Structure
```
resume-analyzer/
├── backend/
│   ├── main.py            
│   ├── pyproject.toml     
└── frontend/
    ├── src/
    │   └── App.js         
    └── package.json
```

## ⚙️ Setup & Installation

### Prerequisites
- Python 3.10+
- Node.js 18+
- uv package manager
- Groq API Key (free at https://console.groq.com)

### Backend Setup
```bash
cd backend
uv add fastapi "uvicorn[standard]" groq pdfplumber python-docx python-multipart

# Windows
set GROQ_API_KEY=your-groq-key-here

# Mac/Linux
export GROQ_API_KEY=your-groq-key-here

uv run uvicorn main:app --reload --port 8000
```

### Frontend Setup
```bash
cd frontend
npm install
npm start
```

### Open in Browser
```
http://localhost:3000
```

## 🔑 Environment Variables

| Variable | Description | Get it from |
|---|---|---|
| `GROQ_API_KEY` | Groq API Key | https://console.groq.com |

## 📡 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Root check |
| GET | `/health` | Server status |
| POST | `/analyze` | Analyze resume |

### POST /analyze — Request

| Field | Type | Description |
|---|---|---|
| `job_description` | string (form) | Full job description |
| `resume` | file | PDF, DOCX, or TXT |

### POST /analyze — Response
```json
{
  "score": 78,
  "grade": "B+",
  "summary": "Overall assessment here...",
  "strengths": ["Strong Python skills", "Good education"],
  "gaps": ["No FastAPI experience", "Missing Docker"],
  "improvements": [
    {
      "category": "Skills",
      "priority": "High",
      "suggestion": "Add FastAPI to your skillset",
      "example": "Built REST APIs using FastAPI with PostgreSQL"
    }
  ],
  "keywords": {
    "matched": ["Python", "Git"],
    "missing": ["Docker", "AWS", "FastAPI"]
  },
  "ats_tips": [
    "Use standard section headings",
    "Include measurable achievements"
  ]
}
```

## 🖥️ How It Works

1. User pastes a **Job Description**
2. User uploads their **Resume** (PDF/DOCX/TXT)
3. Backend extracts text from resume
4. Groq AI (LLaMA 3.3 70B) analyzes resume vs job description
5. Returns structured JSON with score, gaps, improvements
6. Frontend displays beautiful dark dashboard with results

## 👩‍💻 Author

Made by Ranjini J