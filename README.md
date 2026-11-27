# Tandem Leads

Tandem is a B2B prospecting workspace built with Python, FastAPI, LangGraph, Supabase, and React components for the lead table and pipeline. Start with a request in English or Gujarati, review the suggested filters, and search for companies that match a product, region, and business role. Inspect the evidence behind each score before shortlisting a company. The pipeline tracks shortlisting, contact, and qualification. Export the visible results to CSV or prepare a first-touch draft for human review.

## Run the demo locally

Requires Python 3.12. Open a terminal in the extracted project folder.

```bash
python -m venv .venv
```

Activate it with `source .venv/bin/activate` on macOS/Linux or `.\.venv\Scripts\Activate.ps1` in Windows PowerShell. Install dependencies and start the server.

```bash
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --reload
```

Open http://127.0.0.1:8000. No keys are needed. The overview starts with fictional prospects and two example runs. Start a new search and try **Find packaging buyers in Gujarat** or **ગુજરાતમાં પેકેજિંગ ખરીદનાર કંપનીઓ શોધો**. Click **Suggest filters**, then **Run research**. Demo data stays in your browser. Live data stays in Supabase.

## Connect Supabase and enable live search

1. Create a Supabase project and run the SQL in `supabase/migrations/202611270001_tandem_leads.sql` in its SQL Editor. Run the migration once on the target database.
2. In **Authentication → Users**, create an email/password user. This starter uses Supabase-managed users. Sign in through Tandem and create a workspace.
3. Copy `.env.example` to `.env` (PowerShell: `Copy-Item .env.example .env`). Set the values below locally and restart the app.

| Variable | Purpose |
| --- | --- |
| `SUPABASE_URL` | Project URL from Supabase Connect |
| `SUPABASE_PUBLISHABLE_KEY` | Publishable project key. Tandem uses the signed-in user's token and database row-level security. |
| `BRAVE_SEARCH_API_KEY` | Enables company discovery using Brave Search |
| `OPENAI_API_KEY` | Optional. Enables AI-generated brief suggestions, evidence observations, and outreach drafts. |
| `OPENAI_MODEL` | Optional. Defaults to `gpt-4o-mini`. Choose a Chat Completions model that supports JSON mode. |
| `APP_ENV` | Set to `production` on deployment to require Supabase configuration. |

In a shared workspace, authenticated members can see and update the team's leads. A Supabase administrator can provision additional memberships by inserting the workspace and user IDs into `public.workspace_members`. Membership administration and self-service invitations are outside this version.

In live mode, Brave receives the search filters. If OpenAI is configured, it receives the brief, selected public search snippets, or the offer used in an outreach draft. Keys remain server-side.

## How prospecting works

- **Discover.** LangGraph runs a bounded public web search using the industry, target role, region, and optional keywords.
- **Qualify.** The agent filters common directories, deduplicates by hostname, and scores industry terms, role cues, and region mentions. Scores indicate snippet relevance. Confirm company identities and business roles using the sources before acting.
- **Review.** Open a company to see the source and score signals. Shortlist it to unlock drafting. Pipeline stages are updated by workspace members. Tandem prepares drafts for review and copying.
- **Track.** Supabase stores completed runs and one saved lead per domain per workspace. The workspace view loads the 50 most recent runs and up to 500 saved leads.

This version covers company-level sourcing and sales prospecting. It uses one public search provider and supports outreach drafts. Verified contacts, campaign sending, and the reference demo's accounting and customer-service modules are outside this version.

## Test and deploy

Run `python -m unittest discover -s tests -v`. The tests cover the no-key demo, live qualification with mocked results, and the workspace and shortlist checks. FastAPI serves the API docs at http://127.0.0.1:8000/docs.

```bash
docker build -t tandem-leads .
docker run --rm --env-file .env -p 127.0.0.1:8000:8000 tandem-leads
```

For hosted use, configure HTTPS, keep keys in the host's secret store, and apply per-user request quotas at the gateway before opening live search to a wider audience. The API signs in using Supabase email/password and the browser holds the short-lived access token in tab session storage. Sign in again after it expires.

The React bundle is included. If you change `ui/leads.jsx`, rebuild it with `npm ci` followed by `npm run build:ui`.
