# Digital Twin

A chatbot that answers questions about a person's background, using their profile and a summary. It remembers the conversation and can run on AWS.

**Built with:** Next.js, FastAPI, Amazon Bedrock, AWS Lambda and S3.

## Run it

You need AWS credentials with access to Amazon Bedrock.

**Backend**, from `backend/`. Copy the three files in `data/`, removing `.example` from each name, and add your own details. `linkedin.pdf` is optional.

```bash
cp .env.example .env
uv sync
uv run uvicorn server:app --reload
```

**Frontend**, from `frontend/`:

```bash
npm install
cp .env.example .env.local
npm run dev
```

## Before putting this online

This lab has no sign-in or rate limits, so anyone with the backend address could run up AWS charges. Saved conversations can also be read by anyone who has the session ID. Add access controls and a spending alert first.
