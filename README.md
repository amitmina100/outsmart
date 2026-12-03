# Outsmart

Are you smarter than the machine? You answer a question, two small open-source models answer the
same question, and an independent LLM judge scores all three blind. A ranked bar chart shows where
you landed.

## Run

```bash
OPENROUTER_API_KEY=sk-or-... node server.js
```

Then open http://localhost:3000. Needs Node 18+, no `npm install`.

Without a key the app runs in demo mode with simulated answers and scores (flagged in the UI).

## Configure

| Env var | Default | Purpose |
|---|---|---|
| `OPENROUTER_API_KEY` | none | All model calls go through OpenRouter |
| `CONTESTANT_MODELS` | `qwen/qwen3.5-9b,qwen/qwen3.8-27b` | Comma-separated OpenRouter model IDs |
| `JUDGE_MODEL` | `anthropic/claude-sonnet-5.5` | Model that scores the answers |
| `CONTESTANT_REASONING` | off | Set to `on` to let contestant models think before answering (slower, and small models sometimes return nothing) |
| `PORT` | `3000` | |

## How it works

- `questions.json` holds the question bank: scenario questions about agent memory and agent building.
  Each has a `context` with an `exhibit` (a trace, memory store, tool list or diagram, as plain text so
  people and models see exactly the same thing), a pointed question about it, and a `rubric` that only
  the judge sees. Edit this file to add or swap questions.
- `POST /api/play` asks the contestants in parallel, then shuffles all answers, labels them A/B/C
  and sends them to the judge, which returns a 0-100 score and a one-line note per answer.
  The judge never learns which answer is the human's.
- Each human answer also gets an authenticity check: the browser reports how much was pasted and how
  fast the text appeared, and the judge model separately estimates whether it reads as AI-written.
  A flagged round is marked as not counting; the scores are left alone. Both signals are heuristics.
- Answers can be dictated with the Speak button, which uses the browser's built-in speech recognition
  (Chrome, Edge, Safari; not Firefox). The page must be served from `localhost` or over HTTPS for the
  microphone to work.
- Progress is streamed to the browser as newline-delimited JSON.
- `public/index.html` is the whole frontend.
