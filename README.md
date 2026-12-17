# SkillPath AI — 2 Day Hackathon Starter

This is a complete Django starter for the SkillPath AI concept:
- Design 3 inspired soft-gradient/glass UI
- Signup/Login
- Dynamic dashboard
- PDF learning-material upload + text extraction
- Grok AI MCQ generation
- Quiz + score + XP
- Personalized learning-path screen
- Grok AI assistant
- AI Resume Builder
- Resume PDF generation with ReportLab
- Resume Analyzer / ATS analysis

## 1. Setup

```powershell
python -m venv venv
.\venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
```

Put your xAI key into `.env`:

```env
XAI_API_KEY=your_key_here
XAI_MODEL=grok-4.6
```

The xAI API is OpenAI-compatible and uses `https://api.x.ai/v1`; this project uses the current Responses API pattern.

## 2. Database

```powershell
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser
```

## 3. Run

```powershell
python manage.py runserver
```

Open:
http://127.0.0.1:8000/

## Important

The first version intentionally uses one Django app (`core`) to save development time during the 2-day build. After the demo, it can be split into accounts, learning, quiz, AI, resume, and analytics apps.

For production:
- keep the xAI key only on the server
- use PostgreSQL
- add file-type/size validation
- add CSRF/security hardening
- add proper role-based authorization
- verify the actual iGOT Karmayogi integration/API before claiming a live integration
