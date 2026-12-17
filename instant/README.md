# Instant

The first lab: a one-file FastAPI app deployed to Vercel. Each visit asks an OpenAI model to write a welcome message for the page.

```bash
pip install -r requirements.txt
export OPENAI_API_KEY=your-key
uvicorn instant:app --reload
```

Every page load makes a paid API call, so don't leave it running publicly.
