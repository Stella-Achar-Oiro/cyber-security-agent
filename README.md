# Cyber-Security Agent

**Stella Achar Oiro** — Week 3 project for the [AI in Production](https://github.com/ed-donner/production) course.

| | |
|---|---|
| **Azure Live URL** | https://cyber-analyzer.redmushroom-c74997c1.eastus.azurecontainerapps.io |
| **GCP Live URL** | https://cyber-analyzer-608805582585.us-central1.run.app |

## What it does

An AI-powered cybersecurity code analyzer. Upload a Python file and get a detailed security vulnerability report powered by **Semgrep MCP** and **OpenAI**.

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 15 (static export), TypeScript, Tailwind CSS |
| Backend | FastAPI, Python 3.12, OpenAI, Semgrep MCP |
| Azure deployment | Azure Container Apps via Terraform |
| GCP deployment | GCP Cloud Run via gcloud CLI |

## Run locally

```bash
# Backend
cd backend && uv run server.py

# Frontend (new terminal)
cd frontend && npm install && npm run dev
```

Add a `.env` file in the project root:
```
OPENAI_API_KEY=your-key
SEMGREP_APP_TOKEN=your-token
```

Then open http://localhost:3000 and upload a Python file to analyze.

---

## A Code Analyzer via Semgrep MCP server for Azure and GCP

![Course Image](assets/cyber.png)

### Course notes

Then open this as a project in Cursor; then head into the week3 directory and start with guide "day1.part0" - right click and select "Open Preview".

#### Keep in mind

- Please submit your community_contributions, including links to your repos, in the production repo community_contributions folder
- Regularly do a git pull to get the latest code
- Reach out in Udemy or email (ed@edwarddonner.com) if I can help!