# Unturing

Are you smarter than the machine? You answer a question, five open-source models answer the
same question, and an independent LLM judge scores them all blind. A ranked bar chart shows where
you landed.

## Run

```bash
OPENROUTER_API_KEY=sk-or-... node server.js
```

Then open http://localhost:3000. Needs Node 18+, no `npm install`.

Without a key the app runs in demo mode with simulated answers and scores (flagged in the UI).

## Deploy on Vercel

Import the GitHub repository at vercel.com/new (framework preset "Other", no build command), add
`OPENROUTER_API_KEY` under Environment Variables, and deploy. `public/` is served as the site and
`api/question.js` and `api/play.js` run the same handler as the local server. Every push to `main`
redeploys. A round must finish within the 60 seconds set in `vercel.json`. Anyone with the link plays
on your OpenRouter credits, and rounds are still saved per browser.

### Saved profiles (optional)

In the Vercel project, open Storage, create an Upstash Redis database and connect it to the project,
then redeploy. That sets `KV_REST_API_URL` and `KV_REST_API_TOKEN` (`UPSTASH_REDIS_REST_URL` and
`UPSTASH_REDIS_REST_TOKEN` also work). Each browser then gets a player code, rounds are stored under
it, and entering the code on another browser or machine opens the same profile. Without the database
the app keeps rounds in the browser only. There are no passwords: the code is the key to the profile.

### Challenges (need the database)

After a round, "Challenge a friend" creates a link to that question. A friend who opens it answers
the same question against the same model answers; their answer is judged the same way, and everyone
who played appears on each other's chart. Other players' scores and answers stay hidden until you
have answered and only a first attempt counts. A challenge can also be sent from a question before answering it; the first person to play then sets the
model answers everyone faces. A challenge can be started from any round, including
older ones and "I don't know" rounds (the creator then is not ranked). Friends' scores are recorded by
the server; a creator's score from an older round is taken from their browser as sent.
Each player's answer is judged in their own run, so small differences between runs are possible.

### WhatsApp invitations

"Challenge a friend" also has a WhatsApp button. It opens the player's own WhatsApp (app or web) with
the invitation and link typed out; a mobile number with country code opens that chat, and leaving it
empty lets them pick a contact. Nothing is sent by the server and no number is stored. Shared links
show a preview card from the Open Graph tags in `public/index.html` and `public/og.png`.

### Email invitations (optional, need the database)

Create a [Resend](https://resend.com) account, verify a sending domain there, and set `RESEND_API_KEY`
and `EMAIL_FROM` (for example `Unturing <play@yourdomain.com>`) in Vercel. The creator of a challenge
then challenges in one step (the button opens a field for the friend's email and a Send button, with
"or copy a link" beside it); the friend receives a short email explaining the
challenge with an "Accept challenge" button. Without a verified domain Resend only delivers to the
account owner's own address. Friends' addresses are passed to Resend and not stored. Limits: 10 emails
per challenge and 30 per player per day. Set `PUBLIC_URL` if the link in the email should use a custom
domain.

### Sign in with Google (optional, needs the database)

Create an OAuth client ID of type "Web application" in Google Cloud Console (APIs & Services >
Credentials), add the site's address under "Authorized JavaScript origins", and set the client ID as
`GOOGLE_CLIENT_ID` in Vercel. No client secret is used. A "Sign in with Google" button then appears;
the first sign-in ties the browser's existing profile to the Google account, and signing in elsewhere
opens the same profile. New visitors get a landing page with the sign-in button and a "Continue
without signing in" link, and a signed-in player has an account menu with Sign out at the top right.
A challenge link opened by someone who is not signed in shows an invitation ("<name> challenged you")
with only the sign-in button; the question loads after sign-in. This is enforced by the page, not the
server.

## Configure

| Env var | Default | Purpose |
|---|---|---|
| `OPENROUTER_API_KEY` | none | All model calls go through OpenRouter |
| `CONTESTANT_MODELS` | 20 small open models (see `server.js`) | Comma-separated pool of OpenRouter model IDs |
| `CONTESTANTS_PER_ROUND` | `5` | How many models are drawn at random from the pool each round |
| `BOSS_MODELS` | 3 top open models (see `server.js`) | Models that only appear in boss rounds |
| `BOSS_ROUND_RATE` | `0.2` | Share of rounds that are boss rounds (0 switches them off) |
| `JUDGE_MODEL` | `anthropic/claude-sonnet-5.5` | Model that scores the answers |
| `CONTESTANT_REASONING` | off | Set to `on` to let contestant models think before answering (slower, and small models sometimes return nothing) |
| `PORT` | `3000` | |

## How it works

- `questions.json` holds the question bank: scenario questions about agent memory, agent building
  and forward-deployed work (scoping, automating, rolling out and securing agents at a customer).
  The bank has 116 questions. It also has non-technical questions: consulting cases, banking (credit and valuation, spreadsheet
  and slide snapshots), law (hypothetical cases on general principles), writing and film (shot lists).
  Set `"wrap": true` in a question's `context` when its exhibit is prose and should wrap, not scroll.
  Set `"slide": "<name>.svg"` to show a slide image from `public/slides/` to players; `exhibit` then holds the text version of the slide that models receive.
  Each has a `context` with an `exhibit` (a trace, memory store, tool list or diagram, as plain text so
  people and models see exactly the same thing), a pointed question about it, and a `rubric` that only
  the judge sees. Edit this file to add or swap questions.
- Some questions carry an `interactive` exhibit instead: a small repository the player acts on.
  `type: "mark"` (click up to `max` lines across `files`), `type: "insert"` (add one line of code to
  the `target` file) or `type: "order"` (drag `items` into a new order). The clicks are turned into
  one line of text (`Line(s): agent/loop.py:10`, `Insert in … after line 7: …`, `Order: E, C, …`),
  the models see the repository as numbered text and must answer in that same form, and the judge
  compares them. The player's written reason is optional but scored.
- `type: "ask"` is an interview simulation (used by the forward-deployed questions): the player may
  talk to `budget` of the listed people and sees only those replies before writing a plan. Models
  play it the same way in two calls: first they choose who to ask without seeing any reply, then
  they get only those replies and write their plan. The judge sees who each entrant asked.
- `POST /api/play` asks the contestants in parallel, then shuffles all answers, labels them A/B/C
  and sends them to the judge, which returns a 0-100 score and a one-line note per answer.
  The judge never learns which answer is the human's.
- Each human answer also gets an authenticity check: the browser reports how much was pasted and how
  fast the text appeared, and the judge model separately estimates whether it reads as AI-written.
  A flagged round is marked as not counting; the scores are left alone. Both signals are heuristics.
- Answers can be dictated with the Speak button, which uses the browser's built-in speech recognition
  (Chrome, Edge, Safari; not Firefox). The page must be served from `localhost` or over HTTPS for the
  microphone to work.
- Each round draws its models at random from the pool; a model that fails is replaced by another.
  In a boss round one slot goes to a top open model instead; the page marks the round and the boss.
  Models that cannot answer without thinking are retried with low reasoning effort.
- "I don't know" skips answering: the models answer, the judge scores them, and the player reads the
  answers. Every result also shows what a strong answer covers (the question's rubric).
- The judge also scores three skills per answer (diagnosis, fix, judgment). "Your profile" turns the
  rounds saved in the browser into averages by skill and topic and a win rate against each model and
  model size. Skipped and flagged rounds are not counted. It is per browser; there are no accounts.
- Players choose topics from a cluster of keywords in the sidebar (a scrolling row on phones). Any
  number can be switched on; with none on, questions come from everything. Keywords come from each
  question's `tags` in `questions.json`, so a new tag appears as a new chip. Questions the player
  has not had yet are served first. (`category` is still used for the profile's topic averages.)
- Progress is streamed to the browser as newline-delimited JSON.
- `public/index.html` is the whole frontend.
