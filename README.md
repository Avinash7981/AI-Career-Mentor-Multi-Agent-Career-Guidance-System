# AI Career Mentor

[Open the live app](https://ai-career-mentor-multi-agent-career.vercel.app) · [Backend status](https://ai-career-mentor-multi-agent-career.onrender.com/)

AI Career Mentor helps students explore roles, review a résumé and practise interviews. A Google ADK orchestrator routes prompts to career, résumé and interview specialists. The Express backend streams progress and responses to a React interface.

## Try a conversation

Sign in and ask “I know Python and SQL. What project could I build in two weeks to prepare for a data analyst internship?” Then ask for three interview questions about that project.

Use fictional or redacted résumés for testing. Uploaded files are processed on the server and text may be sent to an AI provider. Generated feedback can be inaccurate. The browser stores conversation history locally, and server sessions can reset after a restart.

## Run locally

Use a recent Node.js release that supports the Vite version in the lockfile. Configure Firebase Authentication for the sign-in methods you plan to use and add localhost as an authorized domain.

1. In `backend/.env`, set `PORT=8000` and a server-side `GEMINI_API_KEY`. An optional `GITHUB_TOKEN` supports GitHub profile lookups.
2. In `frontend/.env.local`, set `VITE_FIREBASE_API_KEY`, `VITE_FIREBASE_AUTH_DOMAIN`, `VITE_FIREBASE_PROJECT_ID`, `VITE_FIREBASE_STORAGE_BUCKET`, `VITE_FIREBASE_MESSAGING_SENDER_ID` and `VITE_FIREBASE_APP_ID` from your Firebase web app configuration.
3. The client uses the hosted API by default. To test your local server, replace the Render origin in `frontend/src/App.jsx` with `http://localhost:8000` in your local copy.
4. Start each process in a separate terminal from the repository root.

```sh
cd backend && npm ci && npm start
```

```sh
cd frontend && npm ci && npm run dev
```

Keep server credentials out of frontend files and version control.

## Verify the backend

A GET request to `/` checks server availability. To check generation, run the following against the local server and look for text events followed by a done event.

```sh
curl -N http://localhost:8000/chat/stream \
  -H 'Content-Type: application/json' \
  -d '{"message":"Give one short internship tip."}'
```

Model demand and quotas can interrupt a response even when the server is reachable. The other primary routes are `/upload-resume` and `/ats-analyze`, which accept multipart uploads with a resume field.
