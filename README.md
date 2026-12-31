# CollabDoc · real-time collaborative editing

A team project on concurrent text editing. This repository is a [fork of the team project](https://github.com/shiavm006/Real-Time-Collaboration-Platform-System-Design-). Hardik Hathwal contributed to backend engineering.

[System report](report.pdf) · [Sequence diagram](presentation_diagrams/05_Sequence_Diagram.png) · [Database design](presentation_diagrams/04_ER_Diagram.png)

## What happens when two people type at once?

The Next.js client sends edits over WebSockets. The FastAPI backend processes inserts and deletes relative to a document revision. The [operational transformation engine](backend/ot_engine/) adjusts positions when another edit has changed the document. PostgreSQL stores persistent state, and Redis supports coordination.

![CollabDoc system architecture](presentation_diagrams/01_System_Block_Diagram.png)

## Local development

Use Docker Compose, Python 3.11 or later and Node.js 22 with npm. Review the [Compose configuration](docker-compose.yml) and use a fresh local database. Configure `backend/.env` from the example with local service URLs and a development signing secret before applying migrations.

```sh
docker compose up -d
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp -n .env.example .env
# Review .env before continuing
alembic upgrade head
uvicorn main:app --reload --port 8000
```

Start a separate terminal at the repository root.

```sh
cd frontend
npm ci
npm run dev
```

The [API client](frontend/src/lib/api.ts) defaults to `http://localhost:8000`. Set `NEXT_PUBLIC_API_URL` in `frontend/.env.local` to use another backend. Check the [API docs](http://localhost:8000/docs) and [editor](http://localhost:3000).

## Verify the interaction

Open the same document in two browser sessions. Type near the same position, then delete text in one session. Compare the resulting text after both sessions receive updates and again after reloading. See the [backend tests](backend/tests/) for automated cases.

## Development team

| Name | Role |
|---|---|
| **Shivam Mittal** | Backend Engineering, DevOps|
| **Divya Singh** | System Design, Software Engineering, Concurrency Core |
| **Kartik Yadav** | Frontend Engineering |
| **Hardik Hathwal** | Backend Engineering|
| **Kabir Sharma** | Frontend Engineering |

---
**License**: MIT
