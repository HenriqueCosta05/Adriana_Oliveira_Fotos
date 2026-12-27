<h1 align="center">Photography Management System</h1>
<h3 align="center">Course project: client, gallery, finance and calendar management for a photographer</h3>

<p align="center">
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" />
</p>

Projeto Interdisciplinar III (FATEC): a small management system for a photographer, covering clients, photo galleries, financial records, appointments and a dashboard.

**Status:** course project. **Not ready for production:** the API routes do not require authentication. There are no automated tests.

## Screenshots

<img src="./1.png" alt="Screenshot 1" />
<img src="./2.png" alt="Screenshot 2" />
<img src="./3.png" alt="Screenshot 3" />
<img src="./4.png" alt="Screenshot 4" />

[Demo video](./exemplo_funcionamento.mp4)

## How it works

![React client calls a FastAPI back end that uses MongoDB, a calendar and e-mail](.github/assets/architecture.svg)

## Running the back end

Create a `.env` file with `ATLAS_URI` or `LOCAL_URI`, `SECRET_KEY`, `ALGORITHM`, `ACCESS_TOKEN_EXPIRE_MINUTES`, `REFRESH_TOKEN_EXPIRE_DAYS`, `OUTLOOK_EMAIL` and `OUTLOOK_PASSWORD`.

```bash
cd app/backend
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

## Running the front end

```bash
cd app/frontend/client
npm i
npm run dev
```
