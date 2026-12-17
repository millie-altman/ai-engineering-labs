# MediNotes: AI SaaS lab

A demo web app that turns a doctor's visit notes into a summary, next steps and a patient email. Users sign in first, and the answer streams onto the page as it's written.

**Demo only. Never enter real patient information.**

**Built with:** Next.js, FastAPI, Clerk sign-in, OpenAI, Docker and AWS Lambda.

## Run it

Copy `.env.example` to `.env.local` and fill in your Clerk and OpenAI keys, then build the container:

```bash
docker build --build-arg NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your-publishable-key -t medinotes .
docker run -p 8000:8000 --env-file .env.local medinotes
```

Open http://localhost:8000.

`api/index.py` is the Vercel version of the backend. `api/server.py` is the Docker and AWS version.
