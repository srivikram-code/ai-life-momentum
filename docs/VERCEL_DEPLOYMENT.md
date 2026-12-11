# Deploying AI Life Momentum

The app is two parts, and each goes where it runs best:

| Part | Folder | Host | Why |
|---|---|---|---|
| Frontend (Next.js) | `frontend/` | **Vercel** | Built for Next.js; free; global CDN |
| Backend (FastAPI + LangGraph) | `backend/` | **Render** | Keeps **one always-on Python process**, which is where the static memory lives |

```mermaid
flowchart LR
    U[Browser] -->|https| V[Vercel<br/>Next.js frontend]
    U -->|https API calls<br/>NEXT_PUBLIC_API_URL| R[Render<br/>FastAPI + LangGraph<br/>static memory]
    R -->|GOOGLE_API_KEY| G[(Gemini)]
```

> **Why not put the backend on Vercel too?** Vercel runs Python as serverless functions. Instances start and stop on their own, and several can run at once. Each one would have its own empty memory, so your old activities wouldn't reliably come back. Render runs one long-lived server, which is what static memory needs.

Do the steps **in this order**. The frontend needs the backend's URL, and the backend needs the frontend's URL for CORS.

---

## Before you start

- This repo pushed to GitHub (`ai-life-momentum`).
- A Gemini API key: <https://aistudio.google.com/apikey>.
- Free accounts on <https://render.com> and <https://vercel.com>, both signed in with GitHub.

---

## Step 1 – Backend on Render

The repo includes [`render.yaml`](../render.yaml), so Render can set everything up from it.

1. In Render, click **New → Blueprint**.
2. Connect your GitHub account if asked, then pick the **ai-life-momentum** repo and click **Connect**.
3. Render reads `render.yaml` and shows one service, **ai-life-momentum-api**, and asks for the secret values:

   | Variable | Value |
   |---|---|
   | `GOOGLE_API_KEY` | your Gemini key |
   | `CORS_ORIGINS` | `http://localhost:3000` for now. You'll change it in step 3. |
   | `CORS_ORIGIN_REGEX` | leave empty for now |

4. Click **Apply**. The first build takes 3–5 minutes.
5. When it shows **Live**, copy the service URL, e.g. `https://ai-life-momentum-api.onrender.com`.
6. Check it: open `https://<your-api>.onrender.com/api/health`. You should see:

   ```json
   {"status":"ok","gemini_configured":true,"model":"gemini-3.1-flash-lite"}
   ```

**If you prefer to set it up by hand instead of using the Blueprint:** New → Web Service → pick the repo, then:
- Root Directory: `backend`
- Runtime: Python
- Build command: `pip install -r requirements.txt`
- Start command: `uvicorn app.main:app --host 0.0.0.0 --port $PORT`
- Health check path: `/api/health`
- Env vars: as in the table above, plus `PYTHON_VERSION=3.13.5`.

> ⚠️ Never add `--workers` to the start command. Each worker would get its own separate memory.

---

## Step 2 – Frontend on Vercel

1. In Vercel, click **Add New… → Project** and import the **ai-life-momentum** repo.
2. Under **Root Directory**, click **Edit** and choose `frontend`. Vercel then detects **Next.js** automatically. Leave the build settings at their defaults.
3. Open **Environment Variables** and add:

   | Name | Value |
   |---|---|
   | `NEXT_PUBLIC_API_URL` | your Render URL from step 1, e.g. `https://ai-life-momentum-api.onrender.com` (no trailing `/`) |

4. Click **Deploy**. It takes about 1–2 minutes.
5. Copy your site URL, e.g. `https://ai-life-momentum.vercel.app`.

> `NEXT_PUBLIC_API_URL` is baked in **when the site is built**. If you change it later, go to **Deployments → ⋯ → Redeploy**, or the old value stays.
>
> It's safe for this to be public: it's only the API's address. The Gemini key is never sent to Vercel or the browser.

---

## Step 3 – Allow the frontend to call the backend (CORS)

Browsers block calls between two different sites unless the API allows them.

1. In Render, open **ai-life-momentum-api → Environment**.
2. Set `CORS_ORIGINS` to your Vercel URL, with no trailing `/`. To keep local development working too, separate multiple values with commas:

   ```text
   https://ai-life-momentum.vercel.app,http://localhost:3000
   ```

3. Optional: Vercel also creates a preview URL for every branch and pull request. To allow those, set:

   ```text
   CORS_ORIGIN_REGEX=^https://ai-life-momentum.*\.vercel\.app$
   ```

4. Click **Save Changes**. Render restarts the service automatically.

---

## Step 4 – Check it works

1. Open your Vercel URL. The model name badge at the top should be green.
2. Send: *"Spent 30 minutes on a Python course and saved 500 rupees"*. You should see two activities, and the metrics should appear on the right.
3. Reload the page. The chat and metrics should come back from the backend's memory.
4. Try the mic. The browser will ask for permission; Vercel serves the site over HTTPS, which browsers require for microphone access.

---

## Good to know

**Free Render plan sleeps.** After about 15 minutes without requests, Render stops the free service:
- **The first visit after that takes ~30–60 s.** The page shows "Can't reach the API…" and reconnects by itself when the server is up.
- **Memory is cleared** when it sleeps, restarts or redeploys, so the chat starts empty.
- **To keep data longer:** switch the service to Render's **Starter** plan, which never sleeps, or add a real database later. Swapping `MemoryStore` in `backend/app/memory.py` is the only backend change needed.

**Every `git push` redeploys both** (Render: `autoDeploy: true`, Vercel: default), and each Render deploy clears memory.

**Secrets stay out of git.** `backend/.env` and `frontend/.env.local` are git-ignored. On the hosts, the key exists only in Render's environment settings.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Page says **"Can't reach the API at http://localhost:8000"** on Vercel | `NEXT_PUBLIC_API_URL` wasn't set when the site was built | Add it in Vercel, then **Redeploy** |
| Browser console: **"blocked by CORS policy"** | Vercel URL missing from `CORS_ORIGINS` | Step 3: exact URL, `https://`, no trailing `/` |
| Badge red / **"Gemini isn't configured"** | `GOOGLE_API_KEY` missing on Render | Render → Environment → add it → Save |
| Reply says **"Gemini couldn't process that right now"** | Gemini busy or quota reached | Wait and retry; check the key's quota in Google AI Studio |
| Render build fails on the Python version | That Python version isn't offered by Render | Change `PYTHON_VERSION` in `render.yaml` (3.12 or later works) |
| Old activities disappeared | Free instance slept, restarted or redeployed | Expected with static memory (see "Good to know") |
| Mic button does nothing | Site opened over `http://` or permission blocked | Use the `https://` Vercel URL; allow the mic in the address bar |

## Environment variables reference

| Where | Name | Required | Example |
|---|---|---|---|
| Render | `GOOGLE_API_KEY` | ✅ secret | `AIza…` |
| Render | `CORS_ORIGINS` | ✅ | `https://ai-life-momentum.vercel.app` |
| Render | `CORS_ORIGIN_REGEX` | optional | `^https://ai-life-momentum.*\.vercel\.app$` |
| Render | `GEMINI_MODEL` | set by `render.yaml` | `gemini-3.1-flash-lite` |
| Render | `APP_TIMEZONE` | set by `render.yaml` | `Asia/Kolkata` |
| Render | `PYTHON_VERSION` | set by `render.yaml` | `3.13.5` |
| Vercel | `NEXT_PUBLIC_API_URL` | ✅ | `https://ai-life-momentum-api.onrender.com` |
