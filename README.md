# AI Career Mentor

[Open the live app](https://ai-career-mentor-multi-agent-career.vercel.app) · [Backend status](https://ai-career-mentor-multi-agent-career.onrender.com/)

Turn a career goal into a short plan for building skills, preparing for interviews and choosing a portfolio project.

![AI Career Mentor — Career Coach suggests a three-step internship plan with a SQL project](docs/screenshots/ai-career-mentor.png)

*Career Coach suggests a three-step internship plan with a SQL project. The local demo profile uses the live chat backend.*

## Technology stack

| Layer | Technology | Role |
| --- | --- | --- |
| Client | React 19, Vite 8, React Router 7 | Render the chat and sign-in screens on Vercel |
| Presentation | React Markdown, syntax highlighting and Lucide | Display formatted guidance and code examples |
| Identity | Firebase Authentication | Support email sign-in and Google accounts |
| API | Node.js, Express 5 and server-sent events | Stream progress and answers from Render |
| Agents | Google ADK and Gemini | Select a specialist and generate guidance |
| Documents and profiles | Multer, pdf-parse and MCP tools | Extract résumé text and request GitHub profile data |

## How it works

1. The client in [App.jsx](frontend/src/App.jsx) submits the question and renders the response as it arrives.
2. The [orchestrator](backend/agents/orchestrator.js) selects a career, résumé or interview agent. The [tools](backend/tools) supply context for tasks that need external information.
3. The server stores active sessions in memory. A restart can clear agent context even if the browser still shows earlier messages.
4. If the agent stalls for 25 seconds without usable text, the server can retry directly with Gemini. This path can offer general advice but cannot inspect a linked profile.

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

## Checks and troubleshooting

Use Node.js 22.12 or later in the 22 series. Run `npm run build` in `frontend` to check the production bundle. For sign-in failures, check the Firebase provider and authorized domain. For chat failures, verify the API origin first, then run the stream test above. A progress event alone does not confirm that an answer arrived. Check for actual text and completion before treating the request as successful.
