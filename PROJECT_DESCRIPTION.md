# MarketPulse AI — Project Description

This document describes what the code in this repository does and how it works. It is based on the source files, not on `README.md`. Where the README claims something the code does not do, this document says so explicitly.

Paths are relative to the repository root. `dashboard-next/` is the Next.js application; `actor/` and `dashboard/` are separate Python programs.

---

## 1. What the app does

The repository contains **three independent programs** that do not call each other:

| Program | Location | What it is |
|---|---|---|
| **Next.js web app** (the main product) | `dashboard-next/` | Multi-user web app with login, a competitor watchlist, per-competitor AI reports, a competitor discovery tool, a strategy analyzer, and an activity log. Stores data in MongoDB. |
| **Apify Actor** (Python) | `actor/` | A script that searches Google via Apify for one product query and asks an LLM for a JSON market report, then renders it as Markdown. It can run locally or as an Apify Actor. |
| **Streamlit dashboard** (Python) | `dashboard/dashboard.py` | A single-page Streamlit UI that runs the Actor pipeline in-process (or shows hardcoded sample data) and displays the result. |

The Next.js app does not import, call, or read output from the Python programs.

### Features that exist in the Next.js app

1. **Sign up / log in / log out** with email and password (`app/(auth)/signup/page.tsx`, `app/(auth)/login/page.tsx`, `app/api/auth/*`).
2. **Competitor Watchlist** (`app/dashboard/page.tsx`, Watchlist tab): add a competitor by name, add many by uploading a `.txt` file (one name per line), edit name and notes, delete.
3. **Per-competitor intelligence report** (`app/api/analyze/route.ts`): for one competitor name, runs one Google search through Apify, sends up to 8 result titles/snippets to `openai/gpt-4o-mini` on OpenRouter, parses the Markdown answer into summary / sentiment / prices / insights / recommendation, and saves it on the competitor document.
4. **Automatic re-analysis** while the dashboard page is open: on page load and once an hour through a browser `setInterval`, with a server-side "skip if analyzed in the last hour" check (see §8).
5. **Reports tab** (`app/dashboard/page.tsx`): lists every competitor that has a saved report.
6. **Activity tab** (`app/dashboard/page.tsx` + `app/api/activity/route.ts`): shows the last 30 analysis log entries (started / succeeded / failed).
7. **Competitor Discovery** (`app/discover/page.tsx` + `app/api/discover/route.ts`): user enters a business description and a country; two Apify Google searches run in parallel; the LLM extracts local and global competitor lists plus a summary. Results can be downloaded as `.txt` files. They are **not saved** to the database and are **not added to the watchlist automatically**. The page tells the user to download the "All Names" file and upload it on the dashboard.
8. **Strategy Analyzer** (`app/strategy-analyzer/page.tsx` + `app/api/strategy/route.ts`): user types a strategy; the LLM returns a JSON score, verdict, dimension scores, evidence, risks, opportunities, and an opinion. If the user came from a competitor's "Strategy" button, that competitor's saved report is included in the prompt. Results are kept only in React state (lost on reload), not in the database.
9. **Account panel** on the dashboard showing name, email, and user ID.

### README claims that are not implemented

| README claim | What the code actually does |
|---|---|
| "SWOT" in intelligence reports | Not implemented. No prompt asks for SWOT and no field stores one. The report has summary, sentiment, prices, key insights, recommendation. The Strategy Analyzer returns risks and opportunities but not a SWOT. |
| "Autonomous Discovery — Describe your business; the AI-driven serverless worker finds competitors" | Discovery runs only when the user clicks the button. It returns lists to the browser only. Nothing is stored and nothing feeds the watchlist unless the user manually downloads a `.txt` and uploads it. |
| Workflow diagram "Business Description → Scraping → LLM → MongoDB → Dashboard" | The business-description flow (`/api/discover`) never writes to MongoDB and its output never appears on the dashboard. MongoDB storage happens only in the per-competitor `/api/analyze` flow, which takes a competitor **name**, not a business description. |
| "Real-time Activity Feed — live monitoring" | No push channel exists. The feed is re-fetched on page load, after each analysis request returns, and when the user clicks Refresh (see §9). |
| "receive continuous updates" on the watchlist | Re-analysis runs only while a browser tab has the dashboard open (see §8). There is no server-side scheduler. |
| "Next.js 14" | `dashboard-next/package.json` pins `next` `16.1.6`. |
| "TailwindCSS + Shadcn/UI" | Tailwind CSS v4 is used. Shadcn/UI is not in `package.json` and no Shadcn components exist. |
| `.env.example` / `cp .env.example .env.local` | No `.env.example` file exists. |
| `NEXTAUTH_SECRET` environment variable | Not read anywhere. NextAuth is not installed. The app reads `JWT_SECRET`. |
| LICENSE file | No LICENSE file exists in the repository. |
| "Deployed on Vercel" | There is no `vercel.json` or other Vercel-specific configuration in the repository (see §13). The README's live-demo URL cannot be verified from the code. |

---

## 2. Tech stack

### `dashboard-next/package.json`

**Runtime dependencies**

| Package | Version | Where and how it is used |
|---|---|---|
| `next` | 16.1.6 | App Router framework. Pages under `app/`, API route handlers under `app/api/**/route.ts`, `next/navigation` (`useRouter`, `useSearchParams`, `redirect`), `next/server` (`NextRequest`, `NextResponse`), `next/font/google` (Geist fonts in `app/layout.tsx`). |
| `react`, `react-dom` | 19.2.3 | All pages are client components (`"use client"`) using `useState`, `useEffect`, `useCallback`, `useRef`, `Suspense`. |
| `mongoose` | ^9.3.0 | MongoDB ODM. Connection in `lib/mongodb.ts`; schemas in `lib/models/User.ts`, `Competitor.ts`, `ActivityLog.ts`. |
| `bcryptjs` | ^3.0.3 | Password hashing in the `User` pre-save hook and `comparePassword` method (`lib/models/User.ts`). |
| `jsonwebtoken` | ^9.0.3 | `jwt.sign` in the login and signup routes; `jwt.verify` in every protected API route. |
| `framer-motion` | ^12.35.2 | UI animation only (`motion.div`, `AnimatePresence`, spinners, skeletons, tab transitions) in all pages. |

**Dev dependencies**

| Package | Use |
|---|---|
| `tailwindcss` ^4, `@tailwindcss/postcss` ^4 | Styling. `app/globals.css` does `@import "tailwindcss"`; `postcss.config.mjs` registers the plugin. |
| `typescript` ^5, `@types/*` | Type checking (`tsconfig.json`, strict mode, `@/*` path alias to the project root). |
| `eslint` ^9, `eslint-config-next` 16.1.6 | Linting (`eslint.config.mjs` uses `core-web-vitals` and `typescript` presets). |

`package.json` also has `ignoreScripts` and `trustedDependencies` entries for `sharp` and `unrs-resolver`. A `bun.lock` file is present, so Bun is the package manager in use.

**External services called from the Next.js code** (plain `fetch`, no SDKs):

| Service | Endpoint(s) | Used by |
|---|---|---|
| Apify — actor `apify/google-search-scraper` | `POST /v2/acts/apify~google-search-scraper/runs` (async), `GET /v2/actor-runs/{id}`, `GET /v2/actor-runs/{id}/dataset/items` | `app/api/analyze/route.ts` |
| Apify — same actor | `POST /v2/acts/apify~google-search-scraper/run-sync-get-dataset-items` | `app/api/discover/route.ts` |
| OpenRouter | `POST https://openrouter.ai/api/v1/chat/completions`, model `openai/gpt-4o-mini` | `analyze`, `discover`, `strategy` routes |
| MongoDB | via Mongoose, connection string from `MONGODB_URI` | all routes except `discover`, `strategy`, `logout` |

### Python programs

`actor/requirements.txt`: `apify-client` (calls the Google Search Scraper actor), `apify` (Actor SDK used in `actor/__main__.py`), `openai` (OpenAI-compatible client pointed at OpenRouter), `python-dotenv` (loads `.env`). `dashboard/dashboard.py` imports `streamlit`, which is not listed in any requirements file.

---

## 3. Folder structure

```
marketpulse-AI/
├── .env                         Tracked in git; currently empty (0 bytes).
├── .gitignore                   Contains the literal text of a shell command: echo ".env ... report.md" > .gitignore
├── README.md                    Project README (identical copy in dashboard-next/README.md).
├── actor/                       Python Apify Actor (independent of the web app)
│   ├── .actor/actor.json        Apify Actor spec: input schema (productQuery, maxResults 3–50, default 5).
│   ├── __main__.py              Apify entrypoint: reads Actor input, calls run_actor, pushes result to the Apify dataset.
│   ├── main.py                  Pipeline: two Google searches → one LLM call → Markdown report. Runnable locally.
│   ├── report.md                A committed sample output of main.py.
│   └── requirements.txt
├── dashboard/
│   └── dashboard.py             Streamlit UI for the Python pipeline, with a hardcoded sample report.
└── dashboard-next/              Next.js 16 web app (the main product)
    ├── app/
    │   ├── layout.tsx           Root layout: Geist fonts, globals.css, metadata (title "MarketPulse AI", icon /image.png).
    │   ├── page.tsx             "/" → server-side redirect("/dashboard").
    │   ├── globals.css          Tailwind import + light/dark CSS variables.
    │   ├── middleware.ts        Cookie-based redirect logic. Located inside app/, so Next.js does not load it (see §11).
    │   ├── favicon.ico
    │   ├── (auth)/login/page.tsx    Login form → POST /api/auth/login.
    │   ├── (auth)/signup/page.tsx   Signup form with password-strength meter → POST /api/auth/signup.
    │   ├── dashboard/page.tsx       Main dashboard: watchlist, reports, activity, account; auto-analysis loop.
    │   ├── discover/page.tsx        Competitor Discovery UI and .txt downloads.
    │   ├── strategy-analyzer/page.tsx  Strategy Analyzer UI.
    │   └── api/
    │       ├── auth/signup/route.ts    POST: create user, set JWT cookie.
    │       ├── auth/login/route.ts     POST: verify password, set JWT cookie.
    │       ├── auth/logout/route.ts    POST: expire the cookie.
    │       ├── auth/me/route.ts        GET: return current user from cookie.
    │       ├── competitors/route.ts    GET list / POST create.
    │       ├── competitors/[id]/route.ts  PUT update / DELETE.
    │       ├── competitors/routes.ts      Not a route file (Next.js only recognizes route.ts). Contains PUT/DELETE code.
    │       ├── competitors/[id]/routes.ts Not a route file. Contains GET/POST code.
    │       ├── analyze/route.ts        POST: scrape + LLM + parse + save one competitor report.
    │       ├── activity/route.ts       GET: last 30 activity logs.
    │       ├── discover/route.ts       POST: competitor discovery (2 searches + LLM).
    │       └── strategy/route.ts       POST: strategy analysis (LLM only).
    ├── lib/
    │   ├── mongodb.ts           connectDB(): cached Mongoose connection on `global.mongooseCache`.
    │   └── models/
    │       ├── User.ts          User schema, bcrypt pre-save hook, comparePassword().
    │       ├── Competitor.ts    Competitor schema incl. embedded latestReport.
    │       └── ActivityLog.ts   ActivityLog schema.
    ├── public/                  image.png (favicon/logo) and default Next.js SVGs.
    ├── next.config.ts           Empty config object.
    ├── package.json, bun.lock, tsconfig.json, postcss.config.mjs, eslint.config.mjs
    └── .gitignore               Ignores node_modules, .next, .env*, .vercel, etc.
```

Pages linked from the UI that do not exist: `/forgot-password` (login page link), `/terms` and `/privacy` (signup page links). Visiting them gives Next.js's 404.

---

## 4. Complete request flow: business description → report on the dashboard

The code has **no single automated path** from a business description to a dashboard report. There are two separate API flows, connected only by the user manually downloading and uploading a text file. Every step is listed below.

### Stage A — Competitor discovery (business description → competitor names)

**A1. User input** — `app/discover/page.tsx`, `DiscoverInner`
- In: textarea `businessDescription`; `country` chosen from the hardcoded `COUNTRIES` array (69 entries) with a search filter.
- The button is enabled when `businessDescription.trim().length > 10`, a country is selected, and nothing is loading (`canSubmit`).

**A2. Submit** — `handleDiscover()`
- Sends `POST /api/discover` with JSON `{ businessDescription: <trimmed>, country }`. The browser sends the `token` cookie automatically.
- While waiting, `LoadingStages` cycles through four cosmetic labels every 4.5 s ("Searching local market…", etc.). These labels are timers and do not reflect server progress.

**A3. Auth check** — `app/api/discover/route.ts`, `getUser(req)`
- Reads cookie `token` and runs `jwt.verify(token, JWT_SECRET)`. On failure → `401 {message:"Unauthorized"}`.
- Validates that `businessDescription` and `country` are non-empty → otherwise `400`.

**A4. Two Google searches in parallel** — `apifySearch(query)` via `Promise.all`
- Query 1 (local): `` competitors "${country}" ${businessDescription} companies 2025 2026 ``
- Query 2 (global): `` global competitors ${businessDescription} top companies worldwide 2025 2026 ``
- Each is a `POST` to Apify `run-sync-get-dataset-items` for `apify~google-search-scraper` with `timeout=120&waitForFinish=120` and body `{ queries, maxPagesPerQuery: 1, resultsPerPage: 10, languageCode: "en", countryCode: "us" }`. `AbortSignal.timeout(130_000)` caps each call at 130 s.
- Out: if the HTTP status is not OK, it returns `""`. Otherwise it flattens `item.organicResults` from every dataset item, takes the first 8, and formats each as `Title: …\nSnippet: …`, joined by blank lines.

**A5. LLM extraction** — one OpenRouter call (prompt in §7.2). `AbortSignal.timeout(30_000)`.

**A6. Parse** — strips `` ```json `` and `` ``` `` from the reply, then `JSON.parse`. Out: `{ local: result.local ?? [], global: result.global ?? [], summary: result.summary ?? "" }`.

**A7. Render** — `app/discover/page.tsx`
- Shows a summary card with local/global counts, a Local/Global tab switcher, and `CompetitorCard`s (name, country, description, website).
- Four download buttons, all client-side `Blob` downloads through `downloadTxt()`:
  - "Download Full Report (.txt)" → `buildTxt()` formatted report
  - "Local Names (.txt)" → one name per line
  - "Global Names (.txt)" → one name per line
  - "All Names (.txt) — import to watchlist" → local + global names, one per line
- Nothing is persisted. Reloading the page loses the result.

### Stage B — Manual hand-off

The user downloads the "All Names" file, goes to `/dashboard`, and clicks **Upload .txt** in the Watchlist tab. A user can also skip Stage A entirely and type competitor names into the Watchlist input.

### Stage C — Adding competitors and generating reports

**C1. File upload** — `app/dashboard/page.tsx`, `handleFileUpload(e)`
- In: a `.txt` file. `file.text()` is split on `\n`, each line trimmed, empty lines dropped.
- For each name, **sequentially** (`await` inside a `for` loop): `POST /api/competitors` with `{ name }`.
- On a 2xx response, the new competitor is appended to state and `analyzeOne(newComp, true)` is called **without `await`**. Analyses for earlier names therefore run while later names are still being created.
- (Single add: `handleAdd()` does the same for the input field, prepends to the list, and calls `analyzeOne(newComp, true)`.)

**C2. Create competitor** — `app/api/competitors/route.ts`, `POST`
- JWT check → `401` if invalid. `name?.trim()` required → `400`.
- `connectDB()`, then `Competitor.create({ userId, name: name.trim(), notes: notes ?? "" })`.
- Out: `201 { competitor }` (with `lastAnalyzed: null`, `latestReport: null`).

**C3. Trigger analysis** — `analyzeOne(c, force)` in `app/dashboard/page.tsx`
- Sets `analysisStatus[c._id] = "running"`, which shows the "Analyzing…" badge and the navbar counter.
- `POST /api/analyze` with `{ competitorId: c._id, name: c.name, force }`.

**C4. Analyze route** — `app/api/analyze/route.ts`, `POST`
1. `getUser(req)` → `401` if the JWT is missing or invalid.
2. `competitorId` and `name` required → `400`.
3. `connectDB()`; `Competitor.findOne({ _id: competitorId, userId })` → `404` if not found.
4. **Staleness check**: if `!force` and `competitor.lastAnalyzed` is within the last 60 minutes → returns `200 { message: "Already analyzed within the last hour", skipped: true, lastAnalyzed }`. No scraping, no LLM call, no log entry.
5. `ActivityLog.create({ status: "running", message: 'Analysis started for "<name>"' })`.
6. **Start the Apify run (async)**: `POST https://api.apify.com/v2/acts/apify~google-search-scraper/runs?token=…` with `{ queries: "<name> competitor market price analysis 2026", maxPagesPerQuery: 1, resultsPerPage: 10, languageCode: "en", countryCode: "us" }`. Reads `data.id` as `runId`.
7. **Poll**: while the status is `RUNNING` or `READY`, wait 5 s, then `GET /v2/actor-runs/{runId}`. Throws "Apify run timed out" once the counter passes 18, so at most 19 polls (~95 s). Any status other than `SUCCEEDED` throws.
8. **Fetch results**: `GET /v2/actor-runs/{runId}/dataset/items?limit=10`. Flattens `organicResults`, takes the first 8, formats `Title: ${r.title}\nSnippet: ${r.snippet}` joined by blank lines.
9. **LLM call**: one OpenRouter call (prompt in §7.1), `max_tokens: 800`. Non-OK status → throws `LLM failed: <status>`. Content = `choices[0].message.content` or `"Analysis unavailable."`.
10. **Parse**: `parseReport(markdown)` (see §7.4) → `{ summary, sentiment, sentimentScore, topPrices, keyInsights, recommendation, rawMarkdown }`.
11. **Save**: `Competitor.findByIdAndUpdate(competitorId, { lastAnalyzed: new Date(), latestReport: report })`.
12. `ActivityLog.create({ status: "success", message: 'Analysis complete for "<name>" — sentiment: <sentiment>' })`.
13. Out: `200 { success: true, report }`.
- **Any error in steps 6–12**: `ActivityLog.create({ status: "error", message: 'Analysis failed for "<name>": <error message>' })`, then `500 { message }`. The earlier "running" log is not updated or removed. Errors before step 6 (for example a DB connection failure) are outside the `try` and surface as Next.js's default 500.

**C5. Client update** — back in `analyzeOne`
- `data.skipped` → status set to `"idle"`, nothing else changes.
- Non-OK → status `"error"` ("✗ Failed" badge), `fetchLogs()`, reset to `"idle"` after 5 s.
- Success → the competitor in state gets `lastAnalyzed = now` (client clock) and `latestReport = data.report`. Status `"done"` ("✓ Done"), `fetchLogs()`, reset to `"idle"` after 4 s.

**C6. Display** — `ReportCard` in `app/dashboard/page.tsx`
- Shown in two places: in the Watchlist when a row is expanded, and in the Reports tab for every competitor with a `latestReport`.
- Renders: a sentiment banner (↑ Positive / ↓ Negative / → Neutral, colored) with `summary`; a "Key Insights" bullet list; "Prices Found" chips showing only `topPrices[].price`; a "Recommendation" box; an "Analyse Strategy" button (§10); and a "Show raw report" toggle that displays `rawMarkdown`.
- `sentimentScore` is stored but not displayed anywhere.
- The stats row counts competitors, analyzed competitors (`lastAnalyzed` set), those with `Positive` sentiment, and analyses currently running (client state).

---

## 5. Competitor discovery

- **Method: search API + LLM extraction.** It is not a hardcoded list and not website scraping. Google search results come from the Apify actor `apify/google-search-scraper` (`app/api/discover/route.ts`, `apifySearch`). The LLM (`openai/gpt-4o-mini` via OpenRouter) reads the result titles and snippets and names the companies.
- **Searches:** two, run in parallel (`Promise.all`): one "local" query that includes the country in quotes, and one "global" query. Each requests 1 page of 10 results, `countryCode: "us"` for both. At most 8 organic results per query are passed to the LLM.
- **How many competitors:** the system prompt tells the model to "Extract 5-10 local competitors and 5-10 global competitors". The code does not enforce these counts; it returns whatever arrays the model produces (`result.local ?? []`, `result.global ?? []`).
- **Fields per competitor:** `name`, `description`, `website`, `country`, as generated by the LLM.
- **Watchlist competitors** are not discovered at all. They are names the user types or uploads.

---

## 6. Scraping

- **Tool/service:** Apify's hosted actor `apify/google-search-scraper`, called over Apify's REST API with `fetch` and `APIFY_TOKEN` in the query string. No Puppeteer, Playwright, Cheerio, or direct HTTP scraping of competitor websites exists anywhere in the Next.js app.
- **Sources:** Google search result pages only. The code never visits the result URLs.
- **Queries:**
  - `/api/analyze`: `"<competitor name> competitor market price analysis 2026"`
  - `/api/discover`: `competitors "<country>" <description> companies 2025 2026` and `global competitors <description> top companies worldwide 2025 2026`
- **Data extracted:** from each dataset item's `organicResults`, only `title` and `snippet` are read and put into the LLM prompt. The TypeScript type also declares `url`, but it is not used in the prompt text. The Python actor (`actor/main.py`) reads the same actor's snippet field as `description` rather than `snippet`.
- **Execution style:**
  - `/api/analyze` uses the **async** run endpoint, then polls every 5 s (≤ 19 polls) and fetches up to 10 dataset items.
  - `/api/discover` uses the **synchronous** `run-sync-get-dataset-items` endpoint (waits up to 120 s server-side, 130 s client abort).
- **Sequential vs parallel:**
  - Within discovery: the 2 searches run **in parallel**.
  - Within one analysis: steps are sequential (one search → poll → dataset → LLM).
  - Across competitors: the dashboard fires `analyzeOne` for every competitor without awaiting (`analyzeAll` uses `compList.forEach(c => analyzeOne(c, force))`), so each competitor's analysis is a separate concurrent HTTP request to `/api/analyze`. N competitors means up to N concurrent Apify runs.
  - `.txt` upload: competitor **creation** requests are sequential; the analyses they trigger overlap.
- **Python actor** (`actor/main.py`): `scrape_google_shopping()` then `scrape_google_search()`, **sequentially**, both using `apify-client`'s `actor("apify/google-search-scraper").call()`, which blocks until the run finishes. The first uses query `"<query> price buy"` and extracts `title`, `price` (falls back to `description`), `seller` (`displayedUrl`), `rating`, `reviews` (`reviewsCount`), `url`. The second uses `"<query> market news competitors 2026"` and extracts `title`, `description`, `url`.

---

## 7. LLM usage

All LLM calls go through OpenRouter's OpenAI-compatible Chat Completions endpoint. **Every call in the repository uses model `openai/gpt-4o-mini`.** The Next.js routes send headers `Authorization: Bearer ${OPENROUTER_API_KEY}` and `HTTP-Referer: https://marketpulse.ai`, and set no `temperature`. There are no retries, no streaming, no tool calling, and no `response_format`/JSON mode.

### Calls per operation

| Operation | Route | LLM calls | Order |
|---|---|---|---|
| One competitor report | `POST /api/analyze` | **1** | after the Apify search completes |
| Competitor discovery | `POST /api/discover` | **1** | after both parallel Apify searches complete |
| Strategy analysis | `POST /api/strategy` | **1** | immediately (no scraping) |
| Python actor run | `run_actor()` | **1** | after both sequential searches |

A dashboard load or hourly tick with N stale competitors makes N `/api/analyze` requests, so N LLM calls, running concurrently.

### 7.1 `/api/analyze` — competitor report prompt (`app/api/analyze/route.ts`)

`max_tokens: 800`. System message (verbatim, including the template-literal indentation):

```
You are a competitive market intelligence analyst for our company. 
            Your job is to analyze a competing company and extract insights that help our company make strategic decisions.

            Use the search results to understand the competitor's position, strengths, weaknesses, pricing, products, and recent developments. 
            Focus on what this competitor is doing in the market and what strategic response our company should consider.

            Return a structured markdown report with these exact sections:

            ## Summary
            (2-3 sentence overview of the competitor's current market position and activity)

            ## Sentiment
            (one word: Positive / Negative / Neutral regarding the competitor's market momentum, then a brief reason)

            ## Key Prices
            (bullet list of relevant competitor prices such as product pricing, service tiers, subscription costs, or financial metrics)

            ## Key Insights
            (5 bullet points highlighting the competitor's strengths, weaknesses, strategy, product positioning, and market opportunities we can exploit)

            ## Recommendation
            (1 actionable sentence describing what our company should do strategically in response to this competitor)
```

User message:

```
Competitor: ${name}

Search results:
${searchResults || "No results — provide general analysis."}
```

The competitor's `notes` field is **not** sent to the LLM.

### 7.2 `/api/discover` — discovery prompt (`app/api/discover/route.ts`)

`max_tokens: 1500`, 30 s abort. System message (verbatim):

```
You are a competitive intelligence expert. Extract and identify competitor companies from search results.
Return ONLY valid JSON with no preamble, no markdown fences:
{
  "local": [
    { "name": <company name>, "description": <1 sentence what they do>, "website": <domain or empty string>, "country": <country> }
  ],
  "global": [
    { "name": <company name>, "description": <1 sentence what they do>, "website": <domain or empty string>, "country": <headquarters country> }
  ],
  "summary": <2-3 sentence overview of the competitive landscape>
}
Extract 5-10 local competitors and 5-10 global competitors. Only include real identifiable companies. Do not duplicate between local and global lists.
```

User message:

```
Business: ${businessDescription}
Country: ${country}

=== LOCAL SEARCH RESULTS ===
${localResults || "No results."}

=== GLOBAL SEARCH RESULTS ===
${globalResults || "No results."}
```

### 7.3 `/api/strategy` — strategy prompt (`app/api/strategy/route.ts`)

`max_tokens: 1500`, no timeout. System message (verbatim):

```
You are a senior strategic analyst and competitive intelligence expert.
Analyze business strategies with deep market knowledge, citing real examples, research, and market data.
Always respond ONLY with valid JSON — no preamble, no markdown fences, no explanation outside the JSON:
{
  "overallScore": <number 0-100>,
  "verdict": <"Strong"|"Moderate"|"Weak"|"Risky">,
  "summary": <2-3 sentence executive summary>,
  "effectiveness": [
    { "dimension": <string>, "score": <number 0-100>, "reasoning": <1-2 sentences> }
  ],
  "supportingEvidence": [
    { "point": <evidence statement>, "source": <real company/research/data source>, "strength": <"Strong"|"Moderate"|"Weak"> }
  ],
  "risks": [<3-5 specific risk strings>],
  "opportunities": [<3-5 specific opportunity strings>],
  "competitorContext": <how this strategy positions against the competitor data provided, or empty string if none>,
  "finalOpinion": <3-5 paragraph honest opinionated assessment with specific real-world parallels>
}
Include 4-6 effectiveness dimensions (e.g. Market Fit, Execution Difficulty, Competitive Moat, Financial Viability, Timing, Customer Acquisition).
Include 4-6 pieces of supporting evidence with real company examples or research.
If competitor intelligence is provided in the user message, deeply reference it in your analysis.
```

User message: the non-empty parts of the following, joined with blank lines:

```
=== COMPETITOR INTELLIGENCE (use this to contextualize your analysis) ===
${intelligenceBlock}
===

Strategy to analyze: "${strategy}"

Additional context: ${competitorContext}
```

`intelligenceBlock` is built in the browser by `buildIntelligenceBlock()` (`app/strategy-analyzer/page.tsx`):

```
COMPETITOR INTELLIGENCE REPORT — <name>

Sentiment: <sentiment>

Summary: <summary>

Key Insights:
- <insight>
...

Known Pricing: <price>, <price>, ...

Their Strategic Recommendation: <recommendation>
```

If the stored context has no report, the block is `Competitor: <name> (no intelligence report available yet)`.

### 7.4 How responses become structured data

**Competitor report (`parseReport` in `app/api/analyze/route.ts`).** The LLM returns Markdown and the code extracts fields with string heuristics:

- `lines` = the Markdown split on `\n`, trimmed, with empty lines removed.
- **summary**: after the first line that starts with `##` and contains "summary" (case-insensitive), collect lines until the next line starting with `#`. Join with spaces, cut to 300 characters. Default `"Analysis complete."`.
- **sentiment / sentimentScore**: regex `/sentiment[:\s]+([A-Za-z]+)/i` over the whole Markdown (so it matches the `## Sentiment` heading followed by the next word). If the captured word contains "positive" → `"Positive"`, `0.75`. If it contains "negative" → `"Negative"`, `0.25`. Otherwise `"Neutral"`, `0.5`.
- **topPrices**: the first 4 lines anywhere in the report that contain `$` and are under 200 characters. `title` = the line with `*` removed, cut to 80 characters. `price` = first match of `/\$[\d,]+(?:\.\d{2})?/` or `"N/A"`. `url` = `""`.
- **keyInsights**: every line starting with `-`, `•`, or `*` (from any section, including Key Prices), with the bullet marker and `*` characters removed. Kept if 11–199 characters long; first 5 kept.
- **recommendation**: the line immediately after the first line containing "recommendation" (case-insensitive), `*` removed, cut to 200 characters. Default `""`.
- **rawMarkdown**: the full LLM text.
- "SWOT" is not produced or parsed anywhere.

**Discovery and Strategy (JSON).** The code removes `` ```json `` and `` ``` `` substrings, trims, and calls `JSON.parse`. There is no schema validation. Discovery defaults missing keys (`?? []`, `?? ""`). Strategy returns the parsed object as `{ analysis }` unchanged, and `AnalysisCard` renders `effectiveness`, `risks`, `opportunities`, `supportingEvidence` directly with `.map`.

**Python actor.** Strips a leading `` ``` `` fence (and a leading `json` tag) and runs `json.loads`. There is no error handling in `analyze_market_data`. In `dashboard.py`, exceptions are caught and shown with `st.error`.

### 7.5 Error behavior

| Failure | `/api/analyze` | `/api/discover` | `/api/strategy` |
|---|---|---|---|
| OpenRouter non-2xx | throws → "error" ActivityLog + `500 {message:"LLM failed: <status>"}` | logs body to console → `500 {message:"AI extraction failed"}` | logs body → `500 {message:"AI analysis failed"}` |
| Empty content | uses `"Analysis unavailable."` and parses it (summary "Analysis complete.", Neutral, empty lists) and **saves it** | `500 {message:"Empty AI response"}` | `500 {message:"Empty response from AI"}` |
| Malformed / non-JSON content | N/A (Markdown heuristics never throw; missing sections yield defaults) | `JSON.parse` throws → `500 {message:"Discovery failed: <err>"}` | `JSON.parse` throws → `500 {message:"Analysis failed: <err>"}` |
| Apify failure | throws on trigger failure, missing run ID, timeout, or non-SUCCEEDED → error log + 500 | a failed search returns `""` and the LLM gets `"No results."` for that section | N/A |
| No search results | LLM is told `"No results — provide general analysis."` | as above | N/A |

The UIs show the returned `message`: a red banner on Discover and Strategy, and a "✗ Failed" badge on the dashboard (the message itself only appears in the Activity log).

### 7.6 Python actor prompt (`actor/main.py`, `analyze_market_data`)

Single user message, `temperature=0.3`. It sends up to 15 shopping items and 8 search items as indented JSON:

```
You are a senior market intelligence analyst. Analyze the following live web data 
for the product/market: "{product_query}"

## Live Shopping Data (prices, sellers, ratings):
{shopping_json}

## Latest Web Mentions & News:
{search_json}

Generate a structured market intelligence report in JSON format with these exact keys:
{
  "market_summary": "2-3 sentence overview of the market",
  "price_analysis": {
    "lowest_price": "...",
    "highest_price": "...",
    "average_price": "...",
    "price_trend": "rising/falling/stable"
  },
  "top_competitors": [
    {"name": "...", "price": "...", "strength": "...", "weakness": "..."}
  ],
  "key_insights": ["insight 1", "insight 2", "insight 3"],
  "opportunities": ["opportunity 1", "opportunity 2"],
  "alerts": ["alert 1 if any significant finding"],
  "recommendation": "One clear actionable recommendation"
}

Return ONLY valid JSON, no markdown, no explanation.
```

`format_report()` turns the parsed dict into the Markdown seen in `actor/report.md`.

---

## 8. Scheduling and re-runs

### Checked mechanisms

| Mechanism | Present? |
|---|---|
| `vercel.json` crons | **No.** There is no `vercel.json` in the repository. |
| GitHub Actions | **No.** There is no `.github/` directory. |
| SWR / React Query polling | **No.** Neither library is installed. |
| Next.js `revalidate` / `export const dynamic` / ISR | **No.** No route or page exports these. |
| Server-side scheduler / queue / worker | **No.** |
| Browser `setInterval` | **Yes** — `app/dashboard/page.tsx`. |
| Timestamp staleness check | **Yes** — `app/api/analyze/route.ts`, `lastAnalyzed` vs one hour. |

### What causes the roughly hourly re-analysis

Two pieces work together, and both require the dashboard page to be open in a browser:

1. **Client timer** (`app/dashboard/page.tsx`, third `useEffect`):
   ```ts
   intervalRef.current = setInterval(() => analyzeAll(competitors, false), 60 * 60 * 1000);
   ```
   It is created when `user` is set and the competitor list is non-empty. Its dependency array is `[user, competitors, analyzeAll]`. Every change to the `competitors` state (add, edit, delete, or any analysis completing, which calls `setCompetitors`) clears the interval and creates a new one, so the one-hour countdown restarts from the most recent change. It stops when the page unmounts or the tab closes, and `handleLogout` clears it explicitly.

2. **Server staleness check** (`app/api/analyze/route.ts`): with `force: false`, a competitor whose `lastAnalyzed` is less than 60 minutes old is skipped (`{ skipped: true }`) without scraping or calling the LLM.

When the timer fires, every competitor is posted with `force: false`. Only those whose `lastAnalyzed` is at least an hour old are re-scraped and re-analyzed.

### Page load (including after login)

The second `useEffect` in `app/dashboard/page.tsx` runs once `user` is set:
1. `GET /api/competitors` and `GET /api/activity` in parallel.
2. Stored competitors, **including each `latestReport` from MongoDB**, go into state and render immediately.
3. `analyzeAll(compList, false)` posts every competitor to `/api/analyze` with `force: false`.

### Logout and login again

- **Logout** (`handleLogout`): clears the interval, `POST /api/auth/logout` (expires the cookie), `router.replace("/login")`. Nothing in the database changes.
- **Login**: `router.push("/dashboard")` → the page mounts → `/api/auth/me` → the page-load sequence above.
- **Result:** the stored report is returned and shown immediately from the database. The same load also sends an analysis request for each competitor:
  - competitors analyzed **less than an hour ago** → skipped; the stored report stays; no scraping or LLM call.
  - competitors analyzed **an hour or more ago** (or never) → full re-scrape and a new LLM call; the stored report is overwritten when it finishes.
- The same applies to any reload or fresh visit to `/dashboard`, not only after login.

### Forced re-runs (bypass the one-hour check with `force: true`)

- Adding a competitor (`handleAdd`) or uploading `.txt` names (`handleFileUpload`).
- "Analyze" button on a watchlist row, "Run analysis now →" in an expanded row without a report, "Re-run" in the Reports tab.
- "Refresh All" (disabled while any analysis is running) → `analyzeAll(competitors, true)`.

The UI text "Auto-refreshes every hour" and "analyses auto-run every hour" refers to this client-side mechanism.

---

## 9. Activity feed

- **Storage:** `ActivityLog` documents written by `/api/analyze`. It writes one `running` entry before scraping, then one `success` or one `error` entry. Skipped requests write nothing. Discovery and strategy calls write nothing.
- **Read:** `GET /api/activity` (`app/api/activity/route.ts`) returns the user's 30 newest logs (`sort({createdAt:-1}).limit(30)`).
- **Delivery to the UI: plain request/response re-fetches.** There is no polling timer, SSE, or WebSocket. `setActivityLogs` is updated:
  1. on dashboard load (together with competitors),
  2. via `fetchLogs()` after each `/api/analyze` request **returns** (success or error). A skipped request does not trigger it,
  3. via `fetchLogs()` when the user clicks **Refresh** in the Activity tab.
- The "running" entry is written server-side at the start of an analysis, but the client does not fetch logs at that moment. The user sees it on the next fetch, typically when the analysis finishes. "running" entries are never updated, so each analysis leaves both a running entry and a success/error entry.
- The Activity tab shows a small dot when any of the 30 fetched logs has `status: "running"`.
- Each entry shows ✅ / ❌ / ⚡, the message, and a relative time (`timeAgo`).

---

## 10. Strategy Analyzer and Competitor Watchlist

### Competitor Watchlist (`app/dashboard/page.tsx`, Watchlist tab)

- **Data:** `Competitor` documents for the logged-in user (`GET /api/competitors`, newest first).
- **Add:** text input + Enter or "Add" → `POST /api/competitors` → added to the top of the list → immediate forced analysis.
- **Bulk add:** "Upload .txt" (`accept=".txt"`) → one `POST /api/competitors` per non-empty line (sequential) → each gets a forced analysis. The list is not deduplicated.
- **Edit:** inline name + notes editor → `PUT /api/competitors/{id}` with `{ name, notes }` (`app/api/competitors/[id]/route.ts`, `findOneAndUpdate` scoped to `userId`). Notes appear in the expanded row as "Your Notes" and the row shows "· has notes". Notes are not used in any analysis.
- **Delete:** `DELETE /api/competitors/{id}` (`findOneAndDelete` scoped to `userId`). Related `ActivityLog` entries are not deleted.
- **Per row:** initial letter avatar, name, status badge (Analyzing… / ✓ Done / ✗ Failed), sentiment pill, "Analyzed Xm/h/d ago" or "Not yet analyzed". Buttons: Analyze (forced), Strategy, Edit, Delete. Clicking the row expands the latest `ReportCard` (or skeletons while running).
- **"🔎 Discover Competitors"** button → `router.push("/discover")`.
- Auto-analysis on load and hourly: see §8.

### Strategy Analyzer (`app/strategy-analyzer/page.tsx`, `app/api/strategy/route.ts`)

- **Entry points:**
  - The navbar "Strategy Analyzer" button on the dashboard or discover page → no competitor context.
  - A competitor's "Strategy" / "Analyse Strategy" button → `navigateToStrategy()` writes `sessionStorage["strategyContext"] = { competitorName, lastAnalyzed, report }` and navigates to `/strategy-analyzer?competitor=<name>`.
- **Context load:** on mount, reads `sessionStorage.strategyContext`. It is used if there is no `?competitor=` param or the param equals the stored `competitorName`. It then shows `CompetitorContextPanel` (sentiment, summary, up to 5 insights, up to 4 prices, recommendation) and pre-fills the context input with `Competing against <name>`.
- **Input:** strategy textarea (must be > 10 characters) and an optional context input. Five hardcoded "Quick examples" (`QUICK_PROMPTS`) fill the textarea when there is no stored context and no analyses yet.
- **Submit:** `POST /api/strategy` with `{ strategy, competitorContext, intelligenceBlock }`. The server checks the JWT, requires `strategy`, makes one LLM call (§7.3), parses JSON, and returns `{ analysis }`. No database reads or writes.
- **Display:** each result is prepended to an in-memory `analyses` list and rendered as an `AnalysisCard`:
  - header: animated score ring (green ≥ 70, amber ≥ 45, else red), verdict badge, time, summary.
  - "Your Strategy" quote.
  - tabs: **Overview** (dimension bars, risks, opportunities, "vs Competitor" text), **Evidence** (points with source and strength), **Opinion** (`finalOpinion`).
- **Persistence:** none. Reloading the page clears all analyses. The competitor context survives only within the browser tab's `sessionStorage`.

---

## 11. Authentication

### Signup (`app/(auth)/signup/page.tsx` → `app/api/auth/signup/route.ts`)
- **Client:** validates name, email format (`/^[^\s@]+@[^\s@]+\.[^\s@]+$/`), password ≥ 6, confirm-password match. Shows a strength meter (length ≥ 8, uppercase, digit, symbol → Weak/Fair/Good/Strong). The meter is informational and does not block submission.
- **Server:** requires `name`, `email`, `password`; password length ≥ 6 → otherwise `400`. `connectDB()`. `User.findOne({ email: lowercased+trimmed })` → `409` if the email exists. `User.create(...)`, then `jwt.sign(...)`, then sets the cookie → `201`. The client then calls `router.push("/dashboard")`.

### Login (`app/(auth)/login/page.tsx` → `app/api/auth/login/route.ts`)
- **Client:** email format and password ≥ 6.
- **Server:** requires both fields → `400`. `User.findOne({ email })`; `user.comparePassword(password)`. A missing user or wrong password → `401 "Invalid email or password"`. On success: sign JWT, set cookie, `200`. The client pushes `/dashboard`. The module throws at import time if `JWT_SECRET` is undefined.
- The middleware's `?from=` parameter is not read by the login page. Login always goes to `/dashboard`.

### Password hashing
- `bcryptjs` in a Mongoose `pre("save")` hook (`lib/models/User.ts`): `genSalt(12)` + `hash`, only when `password` is modified.
- `comparePassword(candidate)` → `bcrypt.compare`.

### JWT
- **Library:** `jsonwebtoken`. `jwt.sign({ userId, email, name }, JWT_SECRET, { expiresIn: "7d" })` with the library's default algorithm (HS256).
- **Storage:** HTTP-only cookie named `token`: `httpOnly: true`, `secure` only when `NODE_ENV === "production"`, `sameSite: "lax"`, `maxAge` 7 days, `path: "/"`. The token is not kept in localStorage or sessionStorage.
- **Expiry:** 7 days, both the JWT `exp` and the cookie `maxAge`. There is no refresh token.
- **Logout** (`app/api/auth/logout/route.ts`): sets `token` to `""` with `expires: new Date(0)`. The server keeps no revocation list.
- **Me** (`app/api/auth/me/route.ts`): verifies the cookie, loads the user without the password field, returns `{ name, email, id }`. `401` on a missing or invalid token, `404` if the user no longer exists.

### Route protection as implemented

**API routes:** each handler verifies the JWT itself with a local `getUser` / `getUserFromRequest` helper (copy-pasted per file). A missing or invalid token → `401`.

| Route | Protected |
|---|---|
| `POST /api/auth/signup`, `POST /api/auth/login`, `POST /api/auth/logout` | No (public) |
| `GET /api/auth/me` | Yes |
| `GET/POST /api/competitors`, `PUT/DELETE /api/competitors/[id]` | Yes; queries scoped by `userId` |
| `POST /api/analyze` | Yes; competitor lookup scoped by `userId` |
| `GET /api/activity` | Yes; scoped by `userId` |
| `POST /api/discover`, `POST /api/strategy` | Yes (JWT check only, no DB) |

**Pages:**
- `/` → `app/page.tsx` server `redirect("/dashboard")`.
- `/dashboard` → client-side guard: calls `/api/auth/me` and `router.replace("/login")` on failure. It shows "Loading your workspace…" until then.
- `/discover` and `/strategy-analyzer` → **no page-level guard**. They render for anyone, and their API calls return 401, which the page shows as an error message.
- `/login` and `/signup` → accessible even when logged in.

### Middleware
- **File:** `dashboard-next/app/middleware.ts`. Its logic: `/` → `/dashboard` or `/login` depending on cookie presence; public routes (`/login`, `/signup`, `/forgot-password`) redirect to `/dashboard` if the cookie is present; any other non-`/api` path without a cookie redirects to `/login?from=<path>`. It only checks that the cookie **exists**; it does not verify the JWT. The matcher excludes `_next/static`, `_next/image`, `favicon.ico`, and paths with a file extension.
- **Is it active?** Next.js loads middleware only from `middleware.ts` (or `proxy.ts` in Next 16) at the project root or in `src/`, not from inside `app/`. Because this file is at `app/middleware.ts`, **Next.js does not execute it**. The page protection described above is what actually runs.
- **Runtime:** because it is not loaded, it runs on no runtime. It declares no `runtime` export. In Next.js 16 a root-level `middleware.ts` would run on the Edge runtime by default.
- **API route runtime:** no route exports `runtime`, so all route handlers use Next.js's default **Node.js** runtime, which `mongoose`, `jsonwebtoken`, and `bcryptjs` require.

---

## 12. Database

**Connection:** `lib/mongodb.ts` → `connectDB()`. It reads `MONGODB_URI` (the module throws at import if it is unset). It calls `mongoose.connect(uri, { bufferCommands: false })` once and caches the promise and connection on `global.mongooseCache`, so connections are reused across hot reloads and warm serverless invocations. Each model is guarded with `mongoose.models.X ?? mongoose.model(...)`.

Mongoose's default pluralization gives these collection names: `users`, `competitors`, `activitylogs`.

### `User` → `users` (`lib/models/User.ts`)

| Field | Type / rules |
|---|---|
| `name` | String, required, trimmed, max 100 |
| `email` | String, required, **unique**, lowercased, trimmed, regex `/^\S+@\S+\.\S+$/` |
| `password` | String, required, minlength 6, bcrypt hash (cost 12) after save |
| `createdAt`, `updatedAt` | `timestamps: true` |

Methods: `comparePassword(candidate)`.

| When | Operation | Where |
|---|---|---|
| Signup | `findOne({email})`, `create` | `api/auth/signup` |
| Login | `findOne({email})` | `api/auth/login` |
| Dashboard load | `findById(userId).select("-password")` | `api/auth/me` |

### `Competitor` → `competitors` (`lib/models/Competitor.ts`)

| Field | Type / rules |
|---|---|
| `userId` | ObjectId ref `User`, required, indexed |
| `name` | String, required, trimmed, max 100 |
| `notes` | String, default `""`, max 5000 |
| `lastAnalyzed` | Date, default `null` |
| `latestReport` | Embedded object or `null`: `summary` (String), `sentiment` (String), `sentimentScore` (Number), `topPrices` ([{ `title`, `price`, `url` }]), `keyInsights` ([String]), `recommendation` (String), `rawMarkdown` (String) |
| `createdAt`, `updatedAt` | `timestamps: true` |

Only the latest report is stored. Each successful analysis overwrites `latestReport`, and there is no report history.

| When | Operation | Where |
|---|---|---|
| Dashboard load | `find({userId}).sort({createdAt:-1})` | `GET api/competitors` |
| Add / upload | `create({userId, name, notes})` | `POST api/competitors` |
| Edit | `findOneAndUpdate({_id, userId}, {name, notes}, {new:true})` | `PUT api/competitors/[id]` |
| Delete | `findOneAndDelete({_id, userId})` | `DELETE api/competitors/[id]` |
| Every analyze request | `findOne({_id, userId})` (read `lastAnalyzed`) | `POST api/analyze` |
| Successful analysis | `findByIdAndUpdate(id, {lastAnalyzed, latestReport})` | `POST api/analyze` |

### `ActivityLog` → `activitylogs` (`lib/models/ActivityLog.ts`)

| Field | Type / rules |
|---|---|
| `userId` | ObjectId ref `User`, required, indexed |
| `competitorId` | ObjectId ref `Competitor`, required |
| `competitorName` | String, required |
| `status` | enum `"running" \| "success" \| "error"`, required |
| `message` | String, default `""` |
| `createdAt`, `updatedAt` | `timestamps: true` |

| When | Operation | Where |
|---|---|---|
| Analysis starts (not skipped) | `create({status:"running"})` | `POST api/analyze` |
| Analysis succeeds | `create({status:"success"})` | `POST api/analyze` |
| Analysis fails | `create({status:"error"})` | `POST api/analyze` |
| Dashboard load / after each analysis / Refresh | `find({userId}).sort({createdAt:-1}).limit(30)` | `GET api/activity` |

Logs are never updated or deleted.

**Not stored anywhere:** discovery results, strategy analyses, raw Apify search results.

---

## 13. Deployment and configuration

- **`vercel.json`:** does not exist. There is no Vercel config for crons, regions, headers, rewrites, or function settings.
- **Function duration:** no route exports `maxDuration`, `runtime`, or `dynamic`, and `next.config.ts` is an empty object. Every API route therefore runs with the hosting platform's default function limits. The code's own internal waits are:
  - `/api/analyze`: up to ~95 s of Apify polling (19 × 5 s), plus the Apify trigger, dataset fetch, and an LLM call with no timeout.
  - `/api/discover`: up to 130 s per parallel Apify call, then up to 30 s for the LLM.
  - `/api/strategy`: one LLM call with no timeout.
- **Vercel-related files:** `dashboard-next/.gitignore` ignores `.vercel`. `public/vercel.svg` is a default Next.js asset. The README links a `*.vercel.app` demo. The app root for deployment is `dashboard-next/`.
- **Scripts** (`dashboard-next/package.json`): `dev` → `next dev`, `build` → `next build`, `start` → `next start`, `lint` → `eslint`.
- **Python actor deployment:** `actor/.actor/actor.json` defines the Apify Actor (`name: marketpulse-ai`, input `productQuery` required, `maxResults` integer 3–50, default 5). `__main__.py` uses `max_results` default 20 if the input omits it.

### Environment variables (names only)

| Name | Read in | Purpose |
|---|---|---|
| `MONGODB_URI` | `dashboard-next/lib/mongodb.ts` | MongoDB connection string (throws at import if missing) |
| `JWT_SECRET` | all auth-checking API routes; login route throws at import if missing | JWT signing/verification |
| `APIFY_TOKEN` | `app/api/analyze/route.ts`, `app/api/discover/route.ts`, `actor/main.py` | Apify API token (sent as `?token=` query param) |
| `OPENROUTER_API_KEY` | `app/api/analyze`, `discover`, `strategy` routes, `actor/main.py` | OpenRouter bearer token |
| `NODE_ENV` | login and signup routes | Sets the cookie `secure` flag in production |

`dashboard/dashboard.py` asks for the Apify token and OpenRouter key in the Streamlit sidebar and writes them into `os.environ["APIFY_TOKEN"]` / `os.environ["OPENROUTER_API_KEY"]` before running the pipeline.

The README's `NEXTAUTH_SECRET` is not read by any code. The root `.env` file is tracked in git and is empty. `dashboard-next/.gitignore` ignores `.env*`, so a local `dashboard-next/.env.local` would not be committed.
