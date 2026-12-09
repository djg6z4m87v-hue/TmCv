# Careerpilot

Single-owner UK job search, application queue and supported submission worker.
Built with Flask, SQLite, Playwright Chromium and the OpenAI API.

## Application workflow

Open `/applications` from the vacancies dashboard.

1. Save your name, email, phone and a readable PDF/DOCX CV (maximum 5 MB).
2. Add your own OpenAI API key and explicitly authorise sending your CV, profile
   and vacancy descriptions to OpenAI. API usage is billed to that account.
   Keys entered in the app are encrypted using a key derived from `SECRET_KEY`.
   Keep that secret stable across deployments. An optional server-managed
   `OPENAI_API_KEY` overrides the saved connection.
3. Confirm your profile. Enable the worker. Choose automatic submission or
   individual material approval, and optionally daily discovery after 08:00 UK.
4. Add saved vacancies to the queue. Paste a direct employer link when a search
   result links to an aggregator. Include the full advert and verified starting
   salary. The default starting salary minimum is £27,000; enter 0 to remove it. The maximum is ten attempts per UK day.
5. The worker checks essential requirements against the CV and prepares a tailored
   cover letter. A low-level matching score is a heuristic, not a hiring prediction.
6. Standard **Lever-hosted forms** are supported at `jobs.lever.co` and
   `jobs.eu.lever.co`. The browser fills known contact fields, uploads the CV and
   letter, and uses only exact saved answers for other fields. It verifies that the
   displayed employer and job title match the saved vacancy before submitting.
7. Missing information, unsupported portals, login, declarations and human checks
   are handed back to the owner. It never solves a challenge or invents an answer.
   Narrative questions can be sent for grounded AI answer drafts by preparing the
   application again. Those drafts require explicit review/approval before use.
8. A visible employer confirmation is required before a browser submission is
   marked Submitted and the job status becomes Applied. The receipt records the
   confirmation, timestamp, URL, CV hash and material hash. There is no success
   claim based only on a click, HTTP response or shortlist.

Queue claims are SQLite transactions. Canonical URLs and job IDs are unique.
The worker persists an attempt **before** clicking Submit. A crash or timeout
after that point becomes Unknown; it is never automatically resubmitted. Check
email/employer records and record the confirmation or skip it. Manual status
changes elsewhere on the dashboard are owner records, not browser receipts.

Changing applicant details/CV invalidates prepared material fingerprints. Pausing
automation is rechecked at the final submission boundary. Daily limits include
uncertain outcomes. Browser requests are restricted to the provider and its
known assets. The browser does not inherit ChatGPT tools, logins or accounts.

This version does **not** automate every employer site. Greenhouse, Workday,
councils, NHS, Civil Service and other unsupported portals are manual handoffs.
An AI key and a confirmed complete profile are required before tailoring can
run. No live employer applications were submitted during development tests.

## Deploy / run

Production uses the Dockerfile: installs Chromium and its system dependencies,
runs all tests (including intercepted-browser fixtures), and launches
`python production.py`. That supervisor starts two Gunicorn web workers plus
one persistent application worker. It stops the container if either exits.
Use **one replica** with a persistent volume at `/data` and set
`DATABASE_PATH=/data/careerpilot.db`. SQLite is not shared across replicas.
The worker must run beside the web process to access the same persistent queue.

Required production variables:

- `SECRET_KEY`: strong stable Flask/encryption secret.
- `APP_USERNAME`, `APP_PASSWORD`: both required for private owner access over HTTPS.
- `DATABASE_PATH`: persistent SQLite location.
- `WEB_SEARCH_BACKEND`: optional DDGS engine selection; defaults to `bing,duckduckgo`. No search API key is required.
- `PORT`: assigned by the host (8080 default).

Optional: `OPENAI_API_KEY`, `OPENAI_MODEL` (defaults to `gpt-4.1-mini`).
No API secret, CV or applicant data belongs in the source repository.

Local development (Python 3.12 recommended):

```bash
pip install -r requirements.txt
python -m playwright install --with-deps chromium
export SECRET_KEY='a-local-development-secret'
python production.py
```

Use HTTPS for the application workspace: session cookies are Secure, HttpOnly
and SameSite=Lax. Every browser mutation has a CSRF token. Scheduler endpoints
use their existing separate bearer check. `/health` and installation assets
remain public; CVs, keys, materials and application records are not cached.

Tests:

```bash
python -m pytest -q
```

Browser fixtures intercept all requests and use fictional applicant data.
They check field filling, document upload, missing answers, declarations,
challenges and employer confirmation. Workflow tests cover encrypted secrets,
salary filtering, duplicate claims, pause, profile changes, unknown outcomes,
daily limits, CSRF and private downloads. No test submits a real application.

## Search and legacy integrations

The dashboard and background discovery read official employer vacancy websites directly.
Nottingham searches Nottinghamshire County Council's live Tal.net job board.
United Kingdom also searches relevant categories on myjobscotland. The supported
sources are shown in the dashboard. Other locations have a browser web-search
option until a direct source is connected. Searches include related role titles.
When local sources return no matches, wider UK results are explicitly labelled and
not automatically saved as local vacancies. Select United Kingdom to import them.

General web engines may be unavailable because
engines rejected requests from the hosting network. Optional general discovery can
be disabled with ENABLE_GENERAL_WEB_SEARCH=0; direct employer feeds remain available.
Each advert is read for its published salary and closing date. Expired adverts are
excluded; missing or pro-rata salary data never passes the automatic salary filter.
Provider failures are distinct from a successful search with no matching roles.
At startup, the worker runs read-only sample searches and logs actual role counts.
These probes never save jobs or enqueue applications.

Adzuna is no longer called. Existing Adzuna jobs stay in storage but are hidden from
the active dashboard/queue picker; existing queued applications need a direct URL.

Daily application discovery searches Nottingham and nearby areas only, ranks CV
keyword matches and queues up to ten new jobs. This is a discovery cap, not a
submission promise. Automatic submissions stay local; other roles require
individual review.
Agency/call-centre indicators and senior-role titles block automated submission.
The independent legacy `daily_runner.py` Railway cron service only logs a
shortlist. The web container's application worker owns the new persistent queue;
do not run additional worker replicas or point the old cron at a different DB.

For employer feeds, configure `EMPLOYER_BOARDS_JSON` with verified Greenhouse or
Lever board identifiers (objects containing `name`, `provider`, `board`). Public
feeds use `PUBLIC_JOB_FEEDS_JSON` with verified RSS/Atom URLs and
`PUBLIC_FEED_ALLOWED_HOSTS`. Undisclosed salaries remain unverified and require
manual verification before applying. No universal public-sector feed is claimed.
Official employer search and manual vacancy saving remain available.

Legacy `/tasks/daily` requires `Authorization: Bearer <CRON_SECRET>` and imports
configured public feeds plus optional deadline notifications. SMTP uses
`ALERT_EMAIL_TO`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_FROM`, `SMTP_USER`,
`SMTP_PASSWORD`; none are needed for browser application submission.

## iPhone

Open the HTTPS dashboard in Safari, then Share → Add to Home Screen. The
application workspace works in the Home Screen app. Browsing, downloads and
writes require internet; no personal data or writes are cached offline.


### Personalised search, letters and browser autofill

The default search combines public-sector sources with verified Monzo, GoCardless,
Modulr and HSPG employer feeds and general web discovery. Select **Best matches for
my CV** to choose search terms from saved CV text. Keyword scores are shortlist
signals: confirm essential requirements on the advert. The default £27,000 floor can be changed or removed using 0 in application settings. A positive minimum requires published salary evidence.

Personalised letter downloads use saved applicant details and CV evidence plus the
specific vacancy description, without placeholders or invented company projects.
Existing current AI-prepared letters take precedence. Without an AI key, a local
CV-based draft is available; AI preparation remains optional and requires consent.
Queued preparation works while automatic submission is paused.

**Open & autofill** supplies a private, per-vacancy browser bookmarklet with Safari
on iPhone instructions. It opens the employer link and fills standard contact,
cover-letter and exact saved-answer fields when the bookmark is selected there.
It preserves existing values and leaves declarations, uploads and submission to
the applicant. It checks the saved employer hostname. Custom controls, embedded
cross-origin forms and sites blocking bookmarklets require manual completion.
The existing remote worker still supports automatic submission only on Lever.
No application is marked Submitted based on autofill.

Set `ENABLE_GENERAL_WEB_SEARCH=0` to disable general engines; direct feeds remain
available. `EMPLOYER_BOARDS_JSON` overrides the default boards. Feed results cache
for ten minutes. Source failures appear separately from an empty set of matches.
