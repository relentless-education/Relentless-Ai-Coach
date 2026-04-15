# Andy AI — Relentless Education Sales Coach

An on-demand AI sales and marketing coach trained on Relentless Education methodology. Built on the Anthropic Claude API with a streaming chat interface.

---

## Tech Stack

- **Backend:** Node.js + Express
- **AI:** Anthropic Claude API (claude-sonnet-4-6)
- **Frontend:** Vanilla HTML/CSS/JS (no framework needed)
- **Hosting:** Vercel
- **Memory:** Supabase (Phase 1 — to be added)
- **Voice:** ElevenLabs (Phase 2 — to be added)

---

## Quick Start (Local Development)

```bash
# 1. Clone the repo
git clone https://github.com/relentless-education/andy-ai.git
cd andy-ai

# 2. Install dependencies
npm install

# 3. Set up environment variables
cp .env.example .env
# Open .env and add your ANTHROPIC_API_KEY

# 4. Run locally
npm run dev

# 5. Open browser
# Go to http://localhost:3000
```

---

## Deploying to Vercel

```bash
# Install Vercel CLI
npm install -g vercel

# Deploy
vercel

# Set environment variables in Vercel dashboard:
# Settings → Environment Variables → Add ANTHROPIC_API_KEY
```

Or connect the GitHub repo directly in the Vercel dashboard for automatic deployments on every push.

---

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `ANTHROPIC_API_KEY` | Yes | From platform.anthropic.com |
| `PORT` | No | Auto-set by Vercel |
| `SUPABASE_URL` | Phase 1 | Supabase project URL |
| `SUPABASE_ANON_KEY` | Phase 1 | Supabase anon key |
| `ELEVENLABS_API_KEY` | Phase 2 | ElevenLabs API key |
| `ELEVENLABS_VOICE_ID` | Phase 2 | Cloned voice ID |

**IMPORTANT: Never commit the `.env` file to GitHub. It is listed in `.gitignore`.**

---

## Updating the System Prompt

The system prompt (Andy's brain) lives in `server.js` as the `SYSTEM_PROMPT` constant at the top of the file.

To update it:
1. Open `server.js`
2. Find the `const SYSTEM_PROMPT = ` line
3. Replace the content between the backticks with the new system prompt
4. Commit and push — Vercel redeploys automatically

The coach or their VA will provide updated system prompt content. Do not modify the content — only paste what is provided.

---

## Project Structure

```
andy-ai/
├── server.js          # Express server + API endpoint + system prompt
├── public/
│   └── index.html     # Full chat UI (HTML + CSS + JS in one file)
├── .env.example       # Environment variable template
├── .env               # Your local env vars (never commit this)
├── .gitignore
├── package.json
└── README.md
```

---

## Phase 1 — Adding Supabase Memory

When implementing Supabase for persistent chat history:

1. Create a `conversations` table in Supabase:
```sql
create table conversations (
  id uuid default gen_random_uuid() primary key,
  client_id text not null,
  role text not null,
  content text not null,
  created_at timestamp with time zone default timezone('utc', now())
);
```

2. Install Supabase client:
```bash
npm install @supabase/supabase-js
```

3. Load conversation history at the start of each session using `client_id` (from GHL membership user ID or cookie).

4. Save each message to Supabase after it is sent/received.

---

## Phase 2 — Adding ElevenLabs Voice

When implementing voice responses:

1. Install ElevenLabs SDK:
```bash
npm install elevenlabs
```

2. After the Claude stream completes, send the full response text to ElevenLabs text-to-speech endpoint using `ELEVENLABS_VOICE_ID`.

3. Stream the audio back to the frontend and autoplay it.

4. Add a mute/unmute toggle button to the UI.

---

## GHL Embedding

To embed Andy AI inside a GoHighLevel membership page:

```html
<iframe
  src="https://your-app-url.vercel.app"
  width="100%"
  height="700px"
  style="border:none; border-radius:12px;"
></iframe>
```

Place this in a Custom Code element inside the GHL membership page or course lesson.

---

## Support

For system prompt updates or content changes — contact the Relentless Education team.
For technical issues — check Vercel logs first: `vercel logs your-deployment-url`
