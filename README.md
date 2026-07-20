# CyberForge

CyberForge is a legal, educational cybersecurity training platform starter kit.

## Included

- Next.js + TypeScript frontend
- FastAPI backend
- PostgreSQL database
- Sample learning modules
- Sample CTF challenges
- Flag validation API
- Docker Compose
- Basic responsible-use safeguards

## Start with Docker

```bash
cp .env.example .env
docker compose up --build
```

Open:

- Frontend: http://localhost:3000
- Backend API: http://localhost:8000
- Swagger: http://localhost:8000/docs

## Local development

### Backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

## Safety scope

This starter is designed for authorized training only. Labs must be isolated from the public internet and private networks before production deployment.
