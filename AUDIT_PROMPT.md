# ArogyaLens — Full Codebase Audit (find and list only, no implementation)

## Your role and the goal

You are a senior full-stack engineer, a product/UX designer, and an accessibility reviewer, all at once. Audit the ArogyaLens repo (this working directory) as thoroughly as you can. **Find and list** every problem and every improvement that would turn this into the best version of **what already exists**:

- bugs and errors
- gaps and missing pieces
- dead and duplicate files
- schema and data-contract issues
- documentation drift
- code cleanup
- UI/UX and flow problems
- accessibility, consistency, and polish

**This is an audit only. Do not implement anything.**
- Do not edit, delete, move, or rename any project file.
- Do not install or upgrade packages.
- Do not create branches or commits.
- Do not touch the database.

The only files you may create are the report and its screenshots (see the Deliverable section).

**Scope is not new functionality.** Judge the app against what it already tries to do. Feature ideas go in a separate "Parked ideas" section only.

Quality bar for judging the UX: a 65-year-old in a rural town, on a cheap Android phone, reading Telugu, with low medical literacy, can photograph a medicine strip and understand the result without help. They should never feel lost, never see a raw error, and never doubt what to tap next. Report every place where the app falls short of that.

---

## What ArogyaLens is (read the docs for detail, but don't trust them blindly)

- **Purpose:** the user photographs or uploads a medicine strip, prescription, or lab report. They get a plain-language explanation (purpose, dosage, frequency, instructions, warnings, lab values) in English, Hindi, or Telugu, with text-to-speech audio and PDF/PNG download. It was built for the Gen AI Academy APAC hackathon. Live at https://arogyalens.vercel.app.
- **Flow:** image → `POST /analyze?language=xx` → Supabase universal cache (medicine scans only, SHA-256 of image + language) → Google Gemini vision (several models tried in order) → NVIDIA NIM Llama 3.2 Vision fallback → normalization → curated medicine KB overrides dosage info (`medicine_kb.py`) → OpenFDA interaction check → JSON to frontend. Audio comes from `GET /api/audio?text=&lang=` (gTTS, streamed).
- **Persistence:** no login. A device ID is kept in `localStorage`, and Supabase tables `profiles`, `scans`, and `scan_cache` are used from the frontend (anon key) and the backend. If Supabase env vars are missing, data stays local to the browser.
- **Stack:** React 19 + Vite (plain CSS, `lucide-react`, `html2canvas`) and Python FastAPI. Both deploy to Vercel (`backend/vercel.json` → `app_main.py`).
- **Docs to read first:** `README.md`, `ArogyaLens_How_It_Works.txt` (untracked, newest, most detailed), `implementation_plan.md` (original plan, probably obsolete), `frontend/README.md`.
- **Size:** about 2.7k lines across about 20 source files. **Read every tracked source, config, and doc file in full.** The repo is small enough that skimming is no excuse. `AUDIT_PROMPT.md` is this brief and is not part of the audit.

### Starting leads (from a quick skim; unverified)

Confirm or refute each one with evidence. Do **not** limit the audit to these.

1. `app_main.py` imports only `analysis_utils`, `medicine_kb`, `scan_cache`, `nim_engine`, and `openfda`. That leaves `llm_engine.py`, `ocr_engine.py`, `preprocessing.py`, `translation_engine.py`, and `normalization.py` possibly dead, even though How_It_Works says `normalization.py` is live. `data/medicines.csv` is referenced only by `normalization.py`.
2. `backend/main.py` is a one-line re-export, while `vercel.json` points at `app_main.py`. `backend/test_key.py` is a scratch script that prints an API-key prefix. `backend/audio/` and `backend/utils/` are empty dirs, and `app_main.py` mounts `/audio` as StaticFiles even though TTS is streamed in memory. Vercel's filesystem is read-only.
3. Documentation drift: the README advertises "Mobile OTP login", but the latest commit removed login. `implementation_plan.md` describes React Native, Mistral, TrOCR, and IndicNLP, none of which was built that way. `frontend/README.md` is the Vite template boilerplate.
4. `App.jsx` is a 609-line monolith that mixes the i18n dictionary, every screen, the Supabase calls, and about 38 inline style objects. `MedicineOutput.jsx` has 16 more.
5. Leftovers from the login era: the anonymous device ID lives in variables and columns named `phone` / `user_phone`, and there are icon imports such as `Phone` and `Lock` that may be unused.
6. Assets that may be unused: `src/assets/hero.png`, `react.svg`, `vite.svg`, `public/icons.svg`.
7. The About section strings are hard-coded in English while the rest of the UI is translated. The footer copy says scans are "never stored", but scans are saved to Supabase history. Check whether that claim is accurate.
8. The repo has no Supabase schema, migration, or RLS file for `profiles`, `scans`, or `scan_cache`. There is no `.env.example`, `requirements.txt` is unpinned, CORS is `*`, there are no tests, and `package.json` still has the name "frontend" at version 0.0.0.

---

## Ground rules

- **No file changes,** except the report and screenshots. If a command would modify tracked files, don't run it. `npm run build` is fine because `dist/` is gitignored.
- **Use the existing environment.** Don't run `npm install` or `pip install`. If a dependency is missing, record it as a finding instead.
- **Secrets:** never print, log, or quote `.env` values. You may only note *which* variable names exist or are missing.
- **The Supabase database is live and in production.** Don't write to it. Infer the schema from the code only.
- **Gemini calls cost money.** Run at most about 5 real end-to-end scans in total. Reuse the same medicine image, because it hits the cache.
- **Evidence for every finding:** a `file:line`, command output, or screenshot. Re-check each finding before you list it. A wrong finding is worse than a missing one. If you are unsure, list it under "Needs confirmation" and say why.

---

## How to audit (use every lens)

### Step 1: Static read
Read every file. Build a map of these:

- the import and reference graph (which files and functions are actually reachable from `app_main.py` and `main.jsx`)
- every env var read anywhere
- every Supabase table and column touched
- every user-facing string
- every API call between the frontend and backend

### Step 2: Run the tooling (read-only)
- In `frontend/`, run `npm run lint` and `npm run build`, and record the warnings, errors, and bundle sizes.
- In `backend/`, run `python -c "import app_main"`, then `uvicorn app_main:app --port 8000`, then `curl /health`.
- If they are available, also try `pyflakes` or `ruff` (unused imports and variables) and `npx depcheck` (unused npm dependencies). If they aren't installed, skip them and say so.

### Step 3: Run the app and use it like the target user
Run the backend on :8000 and `npm run dev` for the frontend. If the chrome-devtools MCP is available, use it. Otherwise use whatever browser automation you have.

Walk through every screen and state at **375×812 (mobile)** and **1440×900**, in **all 3 languages**:

- idle and home
- camera and upload
- preview
- analyzing
- the result for each document type
- audio
- the download menu
- history (both empty and filled)
- profile
- About
- every error state you can trigger: a wrong file type, a huge file, backend stopped, Supabase missing

Also do all of the following:
- Collect console errors and failed network requests.
- Run a Lighthouse mobile audit (performance, accessibility, best practices, SEO).
- Test the browser back button with modals open, and test a language switch after a result is shown.
- Test double-tapping Analyze and playing audio twice.

Save the screenshots under `docs/audit/screenshots/` with descriptive names, and reference them in the report.

### Step 4: Category checklist
Cover every one of these 11 categories. "No issues found" is a valid answer only after you have actually checked.

1. **Bugs and errors:** runtime errors, unhandled promises, race conditions (double submit, a language switch mid-analysis, overlapping audio), stale state, wrong conditionals, and edge cases:
   - a PDF upload, a huge file, a non-image file, a blank or blurry photo, or the wrong document type
   - network down, a backend 500, a timeout, Supabase missing
   - empty or malformed fields in the AI JSON, and missing KB entries
2. **Dead code and duplicates:** unused files, functions, imports, icons, assets, npm and pip dependencies, CSS rules, and env vars. Look for duplicated logic, especially normalization in `analysis_utils.py` vs `normalization.py`, repeated style objects, and repeated fetch or Supabase code.
3. **Schemas and data contracts:**
   - Write out the exact response JSON shape for each document type (medicine, prescription, lab report), and check that the frontend renders every field and handles every missing one.
   - Reverse-engineer the Supabase tables and columns from the code. Write the inferred `CREATE TABLE` statements and the RLS policies you recommend, **inside the report only**.
   - Check that the cache key and the cache privacy rule match the docs.
   - Check the naming consistency of fields across the backend, frontend, and DB.
4. **UI/UX and flow:** for every screen, cover these questions:
   - Is the next action obvious?
   - Is there one clear primary button?
   - Can the user go back, retake, or start over?
   - Is there progress feedback and timeout handling during the wait?
   - Are there empty states?
   - Do the audio states work (loading, playing, paused, ended, error)?
   - Does download work on mobile Chrome and Safari?
   - Is there a print stylesheet for the PDF?
   - What happens when the language changes after a result is shown?
   - Is there visual hierarchy, consistent spacing, type scale, colour, radius, and icons?
   - Is the copy tone simple and caring?
   - Is the medical disclaimer visible without being alarming, are interaction warnings prominent, and does the confidence indicator mean something to a layperson?
   - Does the first-time user understand what the app does within 5 seconds?
5. **Accessibility:** tap targets of 48px or more, body text of 18px or more on results, WCAG AA contrast, semantic HTML, labels and `aria-*`, visible focus, keyboard use, focus trap plus Escape in modals, `aria-live` for the analysis status, alt text, and `prefers-reduced-motion`.
6. **i18n:** **every** user-facing string must be translated: About, errors, aria labels, the download menu, history, profile, and alerts. Check that `<html lang>` updates on switch, that Devanagari and Telugu render properly (fonts and line-height), that no text is truncated or overflows in Telugu or Hindi, and how dates and numbers are formatted.
7. **Code structure and maintainability:** the App.jsx monolith, inline styles, magic strings and numbers, naming (`phone` vs device ID), config handling (`API_URL`), consistency of error handling and logging, and missing type hints and docstrings where they matter.
8. **Config, build, and deploy:**
   - Missing `.env.example` files, unpinned Python dependencies, package name and version, `.gitignore` gaps, and whether `.env` or `__pycache__` was ever committed (check `git log --all -- <path>`).
   - Vercel config correctness, including the serverless read-only filesystem, cold-start imports, and the request size limit.
   - Lint and build warnings.
9. **Security and privacy hygiene:**
   - CORS `*`, file type and size validation, and timeouts on the Gemini, NIM, OpenFDA, and Supabase calls.
   - Whether PII, secrets, or full AI payloads are logged.
   - Long text passed in a GET query string for TTS, anon-key RLS exposure, and device-ID guessability.
   - Whether the privacy claims in the UI and docs match the real data flow.
10. **Performance:** bundle size (e.g. `html2canvas` loaded eagerly), the image size sent on upload, unnecessary re-renders, font loading, and the Lighthouse findings.
11. **Repo and docs:** whether the README matches reality (setup, env vars, architecture, deploy), whether the obsolete docs should be deleted, archived, or rewritten, missing docs (env setup, Supabase setup, architecture), and the clean final folder structure you propose.

### Step 5: Independent second pass
The codebase is small, so do the primary read yourself. Then, for an unanchored second opinion, you may dispatch 2–3 subagents in parallel, each given the raw code rather than your conclusions:

- a UX and accessibility reviewer driving the browser
- a backend and data-contract reviewer
- a frontend code-quality reviewer

Merge their findings, verify each one yourself, and drop anything you can't confirm.

---

## Deliverable: `docs/AUDIT_REPORT.md` (plus `docs/audit/screenshots/`)

Structure it as follows:

1. **Executive summary:** the health of the codebase in 5 lines, the **top 15 issues** by user impact, and the counts by severity and category.
2. **Lead verdicts:** for each of the 8 starting leads, confirmed or refuted, with evidence.
3. **Findings, one table per category** (all 11), with these columns:
   `ID | Severity | Location | Finding (with evidence) | User impact | Recommended fix (described, not implemented) | Effort S/M/L | Behaviour change? Y/N`

   Severity scale:
   - **P0:** crash, data loss, privacy, or wrong medical display
   - **P1:** broken flow
   - **P2:** friction or inconsistency
   - **P3:** polish
4. **Screen-by-screen UX review:** for each screen, a screenshot reference, what works, what's wrong, and the ideal version (as a description or ASCII sketch). Add a proposed design-token spec: colour, type scale, spacing, radius, and tap sizes.
5. **Data contracts:** the response JSON shapes per document type, the inferred Supabase schema and recommended RLS (as SQL text in the report), and the inventory of env vars.
6. **File inventory:** every tracked file marked **Keep / Delete / Merge / Move / Rewrite**, with the reason and proof of references. Then the **current vs proposed folder tree**.
7. **Recommended fix roadmap:** the findings grouped into ordered, safe batches for a future implementation session (hygiene → P0/P1 bugs → frontend restructure → UX/a11y/i18n → backend cleanup → docs), with dependencies and risk notes.
8. **Needs confirmation:** suspected issues you couldn't verify, and what would confirm them.
9. **Parked ideas:** functionality ideas noticed along the way, out of scope for now.

When finished, give me a short chat summary: the top 10 issues, the severity counts, and the path to the report. Don't change anything else.
