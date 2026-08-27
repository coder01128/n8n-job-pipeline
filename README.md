# Automated Job-Matching Pipeline

Self-hosted n8n orchestration pipeline running in Docker that scrapes South African job boards, scores each listing against a skills profile using the Claude API, and delivers filtered matches by email.

![Pipeline](docs/pipeline.png)

## How it works

1. **Apify Call** — scrapes Pnet.co.za via the [Pnet Job Scraper](https://apify.com/shahidirfan/pnet-job-scraper) Actor (configurable keyword, location, date range)
2. **Normalize Fields** — maps Apify output to a consistent schema (title, company, location, description, url)
3. **Claude Scoring Output** — sends each listing to the Claude API with a candidate skills profile; Claude returns a 1–10 score, a match/reject verdict, and a one-line reason
4. **Score ≥ 5 Filter** — routes matches to email, rejects to archive
5. **Extract Scoring** — parses Claude's JSON response (strips markdown code fences)
6. **Send a message** — emails matched jobs with score, reason, and a direct link to the listing

## Stack

- **n8n** (self-hosted in Docker) — orchestration
- **Apify** — web scraping (free tier)
- **Claude API** (Anthropic) — LLM scoring
- **Gmail API** (Google Cloud OAuth) — email delivery
- **Docker Compose** — containerised deployment

## Setup

1. Clone this repo
2. Copy `docker-compose.yml` and run `docker compose up -d`
3. Open `http://localhost:5678` and create an owner account
4. Import `workflow.json` into n8n
5. Add your own credentials:
   - Anthropic API key (in the Claude HTTP Request node)
   - Apify API token (in the Apify Call node URL)
   - Gmail OAuth2 (requires a Google Cloud project with Gmail API enabled)
6. Update the scoring prompt with your own skills profile
7. Execute the workflow

## What I learned building this

- n8n orchestration: node wiring, expression mode, JSON body configuration, IF branching
- Docker: compose files, named volumes, port mapping, container lifecycle
- Google Cloud OAuth: project setup, consent screen, credential creation, redirect URIs, test user whitelisting
- Apify: Actor selection, sync API endpoints, dataset output schemas
- Claude API integration: structured JSON prompting, handling markdown-wrapped responses, response parsing in downstream nodes
