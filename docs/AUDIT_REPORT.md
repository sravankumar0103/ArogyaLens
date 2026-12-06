# ArogyaLens: full codebase audit

**Date:** 2026-11-27 · **Commit audited:** `5fb71a8` on `main` (working tree clean apart from the untracked `AUDIT_PROMPT.md` and `ArogyaLens_How_It_Works.txt`).

**Scope:** this audit only finds and lists problems. Nothing in the project was changed. The only new files are this report and `docs/audit/screenshots/*`.

**How it was done:**
- I read every tracked source, config and doc file in full, plus the untracked `ArogyaLens_How_It_Works.txt`.
- I ran ESLint, the Vite build, an import check and a stdlib AST unused-import checker, because pyflakes and ruff are not installed.
- I used the app in headless Chrome at 375×812 (mobile) and 1440×900, in English, Hindi and Telugu.
- I ran a Lighthouse mobile audit and a performance trace against a production build on localhost.
- Two independent reviewer subagents (backend and frontend) did a second pass. I re-checked every claim of theirs before including it here.

**Safety:**
- Supabase was disabled in both servers, and no request to `*.supabase.co` was made. Appendix A.2 has the proof.
- The live site was not touched.
- Gemini was called **5 times** with a valid key (the budget was 5).
- No secrets appear in this report.

Severity scale:
- **P0**: crash, data loss, privacy, or wrong medical display.
- **P1**: broken flow.
- **P2**: friction or inconsistency.
- **P3**: polish.

---

## 1. Executive summary

### 1.1 Overall verdict

1. **The core idea works.** On clear photos, Gemini 2.5 Flash returned well-structured, kindly worded explanations in English, Hindi and Telugu in about 5–10 seconds. The backend normalises defensively, and the medicine cache works.
2. **The layer meant to make answers "verified" is the most dangerous part.**
   - The medicine knowledge base (KB) uses first-substring matching, so it attaches the wrong drug's dosing to combination and look-alike products. It also ignores the dosage form: a children's syrup is shown as "Take one tablet".
   - The OpenFDA check missed Warfarin + Aspirin and flagged a false interaction.
   - The OpenFDA result is never shown to the user anyway.
3. **On the target device (a 375 px phone) the app is visibly broken.**
   - Half of the Upload button, and the prescription and lab values, are off-screen.
   - Side-effect warnings and the Telugu dose frequency are clipped.
   - The loading spinner is invisible.
   - "Download as PDF" prints only the first screen.
   - Errors appear as raw English text.
4. **The privacy story is wrong.**
   - The UI says documents are "never stored". In fact the full extracted results, including patient names, go to Supabase through a public anon key with no authentication. Making that work requires row-level security (RLS) that is open to everyone.
   - Health text is sent in GET URLs and appears in server access logs.
5. **Hygiene.**
   - There are 5 dead backend modules and leftover template files.
   - Both NVIDIA NIM fallback models have reached end of life.
   - The whole API crashes at import if `NVAPI_KEY` is missing.
   - There are no tests and lint fails.
   - The README advertises a login that no longer exists.
   - The app is demo-ready on desktop in English. It is **not** safe for the stated target user until the P0 items are fixed.

### 1.2 Top 15 issues by user impact

| # | ID | Sev | Issue |
|---|---|---|---|
| 1 | BUG-01 | P0 | The KB matches the first substring it finds, so combination or look-alike medicines get another drug's purpose, frequency and warnings. Live: Sinarest was shown with paracetamol's "Three times a day", and its high-blood-pressure warning was lost. Dolonex (piroxicam) gets paracetamol facts. |
| 2 | BUG-02 | P0 | The KB override ignores dosage form and printed directions. A children's paracetamol suspension becomes "Take one tablet, three times a day", a diclofenac gel becomes "Take one tablet twice a day", and lozenges become "10 ml". |
| 3 | BUG-05 | P0 | `safety_ok` / `safety_message` (the drug-interaction and "see a doctor" message) are never rendered on prescription or lab results. |
| 4 | BUG-06 | P0 | The OpenFDA interaction check missed Warfarin + Aspirin ("Ecosprin (Aspirin)" returns 404) and flagged Pantoprazole + Amlodipine. It runs only for English prescriptions. |
| 5 | BUG-07 | P0 | On phones, the medicine card clips the side-effect warnings and the Telugu frequency ("how many times a day") because of `overflow:hidden` combined with `minWidth`. |
| 6 | BUG-08 | P0 | Prescription and lab results use a fixed two-column grid on phones, so the summary, the actions and every lab value sit off-screen. |
| 7 | UX-01 | P1 | The home screen at 375 px: the "Upload File" action is half off-screen and the "Prescription" chip cannot be reached. |
| 8 | SEC-02 | P0 | Supabase is used with the public anon key and no authentication. For history to work, RLS must let anyone read and write every user's scans and profiles (inferred from the code). |
| 9 | SEC-01 | P0 | The UI says "Encrypted · Documents are never stored", but full results, including patient name and age, are saved to Supabase. |
| 10 | BUG-03 | P0 | The same medicine shows different warnings in English and Telugu, because the KB applies its curated text only for `en`. |
| 11 | BUG-09 | P0 | Opening a history item keeps the previous document's audio player, so Play plays the wrong medicine's explanation. |
| 12 | BUG-10 / BUG-11 | P0 / P1 | A missing `NVAPI_KEY` crashes the API at import. Both NIM fallback models return HTTP 410 (end of life), so there is no fallback. |
| 13 | CFG-01 / PERF-02 | P1 | Phone photos are uploaded uncompressed. Vercel's 4.5 MB body limit (MAX_UPLOAD_BYTES is 10 MB) means many camera photos fail with a generic error. Rural data plans pay for multi-MB uploads. |
| 14 | UX-02, BUG-14, BUG-15, I18N-03 | P1 | The language choice is hidden inside Profile and resets to English on reload when Supabase is off. Errors show as raw English ("Failed to fetch"). |
| 15 | UX-05 | P1 | There is no medical disclaimer anywhere. Generic "standard adult guidance" is shown exactly like label facts. |

### 1.3 Counts

| Category | P0 | P1 | P2 | P3 | Total |
|---|---|---|---|---|---|
| Bugs and errors (BUG) | 10 | 17 | 5 | 5 | 37 |
| Dead code and duplicates (DEAD) | 0 | 0 | 3 | 8 | 11 |
| Schemas and data contracts (DATA) | 0 | 1 | 6 | 1 | 8 |
| UI/UX and flow (UX) | 0 | 9 | 8 | 2 | 19 |
| Accessibility (A11Y) | 0 | 5 | 4 | 3 | 12 |
| i18n (I18N) | 0 | 4 | 6 | 1 | 11 |
| Code structure (CODE) | 0 | 0 | 5 | 4 | 9 |
| Config, build, deploy (CFG) | 0 | 2 | 3 | 4 | 9 |
| Security and privacy (SEC) | 2 | 1 | 4 | 2 | 9 |
| Performance (PERF) | 0 | 1 | 4 | 1 | 6 |
| Repo and docs (DOCS) | 0 | 1 | 4 | 1 | 6 |
| **Total** | **12** | **41** | **52** | **32** | **137** |

Lighthouse (mobile, production build, localhost):
- Accessibility 74 · Best Practices 100 · SEO 82.
- Performance trace (Slow 4G, 4× CPU): LCP 4.59 s, of which 4.02 s is render delay; CLS 0.00.

---

## 2. Verdicts on the eight starting leads

| # | Lead | Verdict | Evidence |
|---|---|---|---|
| 1 | `app_main.py` imports only 5 modules, so `llm_engine`, `ocr_engine`, `preprocessing`, `translation_engine` and `normalization` are dead. `How_It_Works` says `normalization.py` is live. `medicines.csv` is used only by `normalization.py`. | **Confirmed**, and the doc claim is **refuted** | My AST import-graph check: the modules reachable from `app_main` are `analysis_utils`, `medicine_kb`, `nim_engine`, `openfda` and `scan_cache`. Unreachable: `llm_engine`, `main`, `normalization`, `ocr_engine`, `preprocessing`, `test_key`, `translation_engine`. Live normalisation is `analysis_utils.py:132-237`. `How_It_Works.txt:216-218` is wrong. `medicines.csv` is referenced only at `normalization.py:8`. The dead modules' dependencies (rapidfuzz, transformers, torch, cv2, googletrans) are not in `requirements.txt`, so they could not even be imported on Vercel. |
| 2 | `main.py` is a re-export; `vercel.json` points at `app_main.py`; `test_key.py` prints a key prefix; `audio/` and `utils/` are empty; the `/audio` StaticFiles mount is dead; Vercel's filesystem is read-only. | **Confirmed, with one nuance** | `main.py:1` is unused: `vercel.json:2-3` points at `app_main.py`, and README:47 uses `app_main:app`. `test_key.py:7` prints the first 10 characters of `GEMINI_API_KEY` (read, not run). `backend/audio/` is empty. `backend/utils/` holds only a stale `__pycache__` from the deleted `utils/medicine_formatter.py`. Both folders are untracked. The `/audio` mount at `app_main.py:61-62` is dead because nothing writes there. Nuance: the read-only filesystem is already handled by `try/except OSError` at `app_main.py:43-47`, so it does not crash. |
| 3 | Doc drift: README "Mobile OTP login", an obsolete `implementation_plan.md`, a boilerplate `frontend/README.md`. | **Confirmed**, and there is more | README.md:19 advertises OTP login, which commit `5fb71a8` removed. README:20 promises "share", which does not exist. README:26 promises an NIM fallback whose models are end of life. `implementation_plan.md:32-38` describes React Native, TrOCR, Mistral/Ollama and IndicNLP. `frontend/README.md` is the Vite template. |
| 4 | `App.jsx` is a 609-line monolith with about 38 inline style objects; `MedicineOutput` has 16 more. | **Confirmed** (my counts) | 609 lines (`wc -l`). It holds the i18n dictionary (23-135), constants, every screen, the Supabase calls (200-228) and the audio logic. It has **42** inline `style={{…}}` literals plus an `S` object with **88** keys. `MedicineOutput.jsx` has **16** inline literals plus an `M` object with **30** keys. |
| 5 | Login leftovers: `phone` / `user_phone` names, unused `Phone` and `Lock` icons. | **Partly confirmed** | The `phone` / `user_phone` naming is real (App.jsx:174, 203, 205, 213, 222, 224). `Phone` is unused (ESLint `2:145`). **`Lock` is used** (App.jsx:317), so that part is refuted. Also unused: RotateCcw, MapPin, Scale, Ruler, ArrowLeft, Trash2 and Globe2, plus 10 dead OTP-era translation keys (DEAD-08). |
| 6 | Unused assets: `hero.png`, `react.svg`, `vite.svg`, `public/icons.svg`. | **Confirmed**, and there is more | grep finds no references. `public/icons.svg` is the Vite template's social-icon sprite (ids `bluesky-icon`, `discord-icon`, `github-icon`…). `src/App.css` is also never imported. `favicon.svg` is referenced but is the stock Vite logo (`fill="#863bff"`). |
| 7 | The About text is hard-coded English; the footer "never stored" claim may be false. | **Confirmed** | `App.jsx:327-373` is English-only; screenshots 05 and 24 show it untranslated in te and hi. The claim is inaccurate. The image itself is not stored, but the extracted content (`result_data`, which held the patient's name and age in scan 3) is inserted into Supabase `scans` (App.jsx:224-225), and medicine results go into the shared `scan_cache` (app_main.py:297). "Encrypted" means only TLS in transit. |
| 8 | No Supabase schema or RLS, no `.env.example`, unpinned requirements, `CORS *`, no tests, package named "frontend" 0.0.0. | **Confirmed** (one nuance) | The only schema text is the `scan_cache` SQL inside a docstring (scan_cache.py:9-15); there is none for `profiles` or `scans`. `git ls-files` shows no `*.example`. `requirements.txt` has no versions. CORS `*` with credentials echoes any Origin (curl with `Origin: https://evil.example` received `access-control-allow-origin: https://evil.example` and `allow-credentials: true`). The only file named "test" is the scratch `test_key.py`. `package.json:2-4` has `"frontend"` / `"0.0.0"`. |

---

## 3. Findings by category

The table columns are: ID · Severity · Location · Finding (with evidence) · User impact · Recommended fix (described, not implemented) · Effort S/M/L · Behaviour change? (Y/N).

Screenshot references use the form `ss-NN`, meaning `docs/audit/screenshots/NN-*.png`.

### 3.1 Bugs and errors

| ID | Sev | Location | Finding (evidence) | User impact | Recommended fix | Effort | Beh. |
|---|---|---|---|---|---|---|---|
| BUG-01 | P0 | backend/medicine_kb.py:201-211 (KB order 12-152) | `enrich_medicine` takes the **first** KB key found anywhere in `name + composition`. Offline checks: Sinarest, Saridon and Combiflam all resolve to `paracetamol`; "Dolonex (Piroxicam)" resolves to `dolo`; "Montair-LC (Montelukast + Levocetirizine)" to `cetirizine`; "Nexpro (Esomeprazole)" to `omeprazole`. Live scan 1 (ss-11) showed Sinarest as "For fever and body pain · Three times a day · Do not exceed 3 tablets a day". The KB's own `sinarest` entry ("Twice a day · May cause sleepiness; Do not take if you have high blood pressure") is never used. | Wrong dose frequency, and missing warnings (high blood pressure, drowsiness, ulcers) for common Indian combination products, shown as "verified" facts to an elderly user. | Match on whole tokens against parsed active ingredients and the brand name; prefer an exact brand match, then the most specific key. Skip the override for multi-ingredient products unless there is a dedicated entry. Add unit tests for every KB key and known look-alikes. Have a pharmacist review the KB. | M | Y |
| BUG-02 | P0 | medicine_kb.py:204-206; contradicts prompt rule at app_main.py:95 | Dosage and frequency are overwritten whatever the dosage form, the printed directions or the patient. Offline: "Calpol 120mg/5ml Paediatric Suspension" becomes "Take one tablet · Three times a day"; "Volini Gel (Diclofenac)" becomes "Take one tablet · Twice a day"; "Strepsils Cough Lozenges" becomes "10 ml"; "Augmentin 625 … Tablets" becomes "Take one capsule"; a label printed "Take two tablets / Four times a day" is overwritten. | A child's syrup or a topical gel gets tablet instructions. This is a wrong medical display. | Override only for oral tablets or capsules, when confidence is high and the model found no printed directions. Never override paediatric, syrup, drops, gel, injection or lozenge forms. Show "From the label" versus "General guidance" provenance. | M | Y |
| BUG-03 | P0 | medicine_kb.py:207-210 | The curated `purpose`, `instructions` and `side_effects` are applied only when `lang == "en"`. Live scans 1 and 2 used the same Sinarest image. In en: "Do not exceed 3 tablets a day; Overdose may damage the liver". In te: "నిద్రమత్తు కలిగించవచ్చు; వాహనాలు నడపవద్దు" (sleepiness; do not drive). Neither shows the high-blood-pressure warning. | The same strip gets different safety warnings depending on language. | Translate every KB field (or store it per language) and apply it the same way in all languages, or apply nothing. | M | Y |
| BUG-04 | P0 | app_main.py:288-289 | After the KB override only `medicines[]` changes; `summary`, `key_points` and `audio_text` keep the model's wording. The mechanism is verified in code. In the 5 scans the audio frequency happened to match. | The spoken explanation (the main channel for a low-literacy user) can say a different dose from the card. | Rebuild `audio_text` (and the key dose sentences) on the server from the final `medicines[]`, or re-generate them after enrichment. | M | Y |
| BUG-05 | P0 | frontend/src/App.jsx:397-475 | `safety_ok`, `safety_message` (and `positive_note`) are never rendered; grep finds no reference in `frontend/src`. In scan 3, `safety_ok:false` came with "Caution: Warfarin and Pantoprazole might interact…", and in scan 4, `safety_ok:false` came with "कुछ परिणाम सामान्य सीमा से बाहर हैं… डॉक्टर से सलाह लेना ज़रूरी है". Neither appeared in the DOM (`anySafetyMessageInDom:false`). | Interaction warnings and "see a doctor" alerts are silently dropped. | Render `safety_message` as a prominent, translated alert near the top when `safety_ok === false`, and include it in the audio. | S | Y |
| BUG-06 | P0 | backend/openfda.py:17-38; app_main.py:240-256 | The check looks for US labels whose `drug_interactions` text mentions both names. Replaying the exact query: "Warfarin"+"Aspirin" matches 7,928 labels, but the model's name "Ecosprin (Aspirin)" returns HTTP 404, so the real interaction was missed. "Pantoprazole"+"Amlodipine" co-occur on 9 labels and were flagged. It runs only for `language=="en"` prescriptions and never for medicine strips. It makes n·(n-1)/2 sequential requests at 5 s each. Names are not URL-encoded. Any non-200 response, including 429, counts as "no interaction". | False reassurance about dangerous combinations, and false alarms about safe ones. | Normalise to generic ingredient names first; use a curated interaction or duplicate-ingredient table (or RxNav); run it for every language and document type; fail "unknown", not "safe". Otherwise remove the feature and the claim. | L | Y |
| BUG-07 | P0 | frontend/src/components/MedicineOutput.jsx:27, 36, 125 | `medCard` is `overflow:hidden`, `medCol` has `minWidth:240` and the name block `minWidth:200`, but the card is only 237 px wide at 375 px. Measured: every side-effect line loses 28 px (ss-11). The Telugu frequency "రోజుకు మూడుసార్లు" loses 35 of 87 px (ss-20). | Dose frequency and warnings are partly unreadable on phones. | Remove the min-widths; use `minWidth:0`, stack the columns under 480 px and drop `overflow:hidden`. Long-term, move to CSS (CODE-01). | S | N |
| BUG-08 | P0 | App.jsx:591 (`resultLayout: '1fr 1.2fr'`, gap 48) | Prescription and lab results keep two columns on phones. Measured: `main` is 472–524 px wide in a 375 px viewport, and the right column (summary, actions, details) starts off-screen. ss-23 and ss-25 show it; ss-26 shows the lab values (9.4 g/dL…) cut off. | The user cannot see their medicines or test values without sideways scrolling, which they will not discover. | One column below 768 px, with the summary and details first. | S | N |
| BUG-09 | P0 | App.jsx:501 (history click) with 249-262 | The history click handler calls `setResult(item.result_data)` but never pauses or clears `audioRef`. Previously loaded audio keeps playing, and Play then resumes the **previous** document's audio. Verified by reading the code; it cannot be reproduced in local mode because of BUG-13. | The audio describes a different medicine from the one on screen. | Tear down audio on every `result` change (an effect keyed on the result id), the same way `reset()` does. | S | Y |
| BUG-10 | P0 | backend/nim_engine.py:12-15 (imported at app_main.py:21) | `OpenAI(api_key=os.getenv("NVAPI_KEY"))` runs at import time. With the key absent, openai 2.38 raises `OpenAIError: Missing credentials` and the whole app fails to load, `/health` included (traceback in the `nokeys` run). | Any deployment without `NVAPI_KEY` is fully down, although Gemini is meant to be primary. | Create the client lazily inside `run_pipeline`, after the key check. | S | Y |
| BUG-11 | P1 | nim_engine.py:17-20 | Both fallback models return **HTTP 410 Gone**: "meta/llama-3.2-90b-vision-instruct has reached its end of life on 2026-11-16" and "…11b… on 2026-11-05" (from the run with deliberately invalid keys). | Any Gemini outage now always ends in "Medical Image Review Needed". The resilience claim is false. | Move to a supported NIM vision model (or drop the fallback), make model names configurable, and add a startup or health check for provider reachability. | S | Y |
| BUG-12 | P1 | App.jsx:380 (`style={S.spinnerLarge}`); `S` has no such key; CSS class at 510 is never applied | The spinner element measures 0×0 (`spinnerInnerStyle:null`); ss-09. | The analysing screen looks frozen. Users may leave or reload. | Use `className="spinnerLarge"`, or define the style, and respect reduced motion. | S | N |
| BUG-13 | P1 | App.jsx:218 (local history item has no `result_data`) with 501 | In local (no Supabase) mode, opening a history item sets `result` to `undefined` and `phase` to `'done'`, so nothing renders (`mainChildCount:0`, ss-18). The logo is not a link, so the only way out is reloading, which also wipes history. | Dead end, and lost history. | Store local items in the same shape (`{result_data, …}`), fall back with `item.result_data ?? item`, and always render a fallback state with a Home action. | S | Y |
| BUG-14 | P1 | App.jsx:167 | `lang` always starts as `'en'`, even though `profile.language` is saved in localStorage. Only a Supabase fetch restores it (204). Verified: chose Telugu, reloaded, the UI was English while `savedLang` was `'te'`. | A Telugu user is sent back to English every visit. | Initialise from `profile.language` (or a dedicated `arogya_lang` key), then from `navigator.language`. | S | Y |
| BUG-15 | P1 | App.jsx:241, 246, 387-389 | `throw new Error('Analysis failed')` discards the server's `detail` (400 "Please upload a valid image file.", 413 "…smaller than 10 MB"). Network errors show the raw "Failed to fetch". The title and body are both English (ss-07, ss-08, ss-29). "Try Again" calls `reset()`, which goes home instead of retrying. | The user cannot tell what went wrong or how to fix it. | Map errors to friendly, translated messages (wrong file type, too large, no internet, server busy). Keep the file, offer "Try again" and "Choose another photo". | M | Y |
| BUG-16 | P1 | App.jsx:240; app_main.py:206-210; nim_engine.py:32-49 | No timeouts at any layer. The frontend `fetch` has no AbortController. google-genai has no `HttpOptions.timeout`. The OpenAI client defaults to a 600 s timeout with retries. The chain is up to 3 Gemini models, then 2 NIM models, then OpenFDA, then 2×6 s of Supabase. | An endless "Analyzing…" screen, or a platform 504 shown as "Analysis failed". | Per-call timeouts, an overall budget of about 25 s, fewer models, and a client timeout of about 45 s with a cancel button. | M | Y |
| BUG-17 | P1 | MedicineOutput.jsx:64 (`window.print()`); App.jsx:520, 530 | There is no `@media print` CSS. The root is `height:100vh; overflow:hidden` and content sits in a fixed-height scroller. A headless Chrome print-to-PDF of the app produced **1 page**, and everything below the first screen was missing (ss-14; About text absent from the PDF). | "Download as PDF" gives a one-screen, cut-off document, which matters for showing a doctor. | Print stylesheet: `height:auto; overflow:visible`; hide the nav and buttons; add the app name, date and disclaimer. | M | Y |
| BUG-18 | P1 | MedicineOutput.jsx:66-73 | The exported PNG (ss-16) includes the **open download menu covering the title**, the Play and Download buttons, and the clipped warnings (BUG-07). There is no try/catch or busy state. The filename regex `/[^\w\s-]/` strips non-ASCII, so a Telugu title produces `".png"` (node check). | The saved image is messy or unreadable, and the file has no name. | Close the menu and wait a frame before capture; hide controls during capture; use a Unicode-safe filename with a fallback; add an error state; prefer `toBlob`. | S | Y |
| BUG-19 | P1 | App.jsx:230-247, 277-279, 501 | History and Profile remain usable while analysis runs. On Slow 3G with a cached image, I switched to Telugu during analysis: an English result appeared under Telugu labels and no re-request was made. A history item opened mid-scan is overwritten when the late result arrives. There is no request id or AbortController. | Confusing mixed-language or wrong-document results. | Track a request id or AbortController and ignore stale responses; disable or close History and Profile while processing, or cancel on navigation. | M | Y |
| BUG-20 | P1 | App.jsx:257 | Audio uses the current UI `lang`, not the language of the result. Verified: the request was `/api/audio?text=Hello%20there!…&lang=te`, English text with a Telugu voice. History items and post-result language switches have the same problem. | Garbled speech for the users who depend on audio. | Store `language` in the result (DATA-01) and use it for TTS. | S | Y |
| BUG-21 | P1 | App.jsx:249-262, 404 | Audio state problems. (a) No loading state: measured about 6 s before playback while the label stays "Play Audio". (b) If `play()` rejects, `audioRef` keeps the broken element, the next tap calls `play()` with no `.catch` (an unhandled rejection) and sets `isPlaying(true)`, so "Pause Audio" shows while nothing plays. (c) No `onerror`. (d) The prescription and lab view's button never changes to Pause. | Users tap repeatedly and get silence or the wrong label. | One audio hook with idle, loading, playing, paused, ended and error states driven by media events, used by both result views. | S | Y |
| BUG-22 | P1 | MedicineOutput.jsx:121 | `split(/[;.]\s*/)` also splits on decimal points and abbreviations. Node check: "Do not take more than 2.5 ml a day; e.g. after food" gives `["Do not take more than 2","5 ml a day","e","g","after food"]`. | A dose limit can be shown wrong ("more than 2"). | Split only on `;`, which is the separator the prompt specifies. | S | Y |
| BUG-23 | P1 | backend/analysis_utils.py:377-385 | `_normalize_status` uses substring tests. Offline: "abnormal", "not normal" and "unsafe" become **normal** (green); "not high" becomes high; "follow-up" becomes low ("fol**low**"); "H", "L" and "elevated" become info. This is latent: the observed scans used the exact enum. | An abnormal lab value could show as normal (green). | Exact enum match first, then explicit synonyms (H, L, elevated, abnormal), and `info` otherwise. | S | Y |
| BUG-24 | P1 | analysis_utils.py:190-200; app_main.py:76-78 | Any `safety_checks[].status` without "warn" or "danger" becomes `"safe"`: "unsafe" and "caution" were both classified safe. A string `safety_checks` is iterated character by character ("S","a","f","e" as green checks). `safety_checks.status` is not in the prompt's "keep in English" rule, so in hi and te the model may translate it. | Warnings can show as green ticks. | Add the status to the English-enum rule; default unknown values to `warning`; run string input through `_normalize_string_list`. | S | Y |
| BUG-25 | P1 | analysis_utils.py:220-237 | `_normalize_frequency` cuts at English markers and then truncates to 5 words. Offline: "Take 1 tablet every 8 hours" becomes "Take 1 tablet every 8"; "Twice a day for 5 days, then once a day" becomes "Twice a day for 5"; "Once in the morning or evening" becomes "Once in the morning"; Hindi and Telugu phrases are cut mid-phrase ("…భోజనం తర్వాత ఒక"). | Incomplete or wrong frequencies for medicines not in the KB. | Map to the allowed enum through a lookup table; never truncate free text. If nothing matches, keep the full text and label it "as written". | S | Y |
| BUG-26 | P1 | app_main.py:287, 297 | Routing tests the **raw** `document_type == "medicine"` before normalisation. "Medicine" or "medicine_strip", or an empty or all-unnamed `medicines` list, goes to `normalize_result_payload`. That drops the medicines, fills in fallback text, still ends up with `document_type:"medicine"`, and is cached globally. With an empty list the UI showed a generic view with an empty "Care" panel. | The medicine card is lost, and the bad result is cached for every user. | Normalise the type before routing; cache only when `medicines` is non-empty and confidence is high. | S | Y |
| BUG-27 | P1 | App.jsx:264-268, 530 | The scroll container's `scrollTop` is never reset. After scrolling to the end of a result and tapping "Scan Another Document", `scrollTop` was 1741 and the Upload action sat 1,179 px above the viewport (ss-31). | "Scan another" lands the user in the middle of the About section, lost. | Reset scroll and move focus to the screen heading on every phase change. | S | N |
| BUG-28 | P2 | analysis_utils.py:137-159, 207 | Failure fallback strings fill in any field the model leaves out of a **successful** result: `confidence_note` becomes "The AI analysis service was temporarily unavailable or the image was unclear."; lab `key_points` becomes "Avoid guessing medicine names from an unclear image." | Misleading text on good results. | Use neutral per-field defaults; keep the failure copy for real failures only. | S | Y |
| BUG-29 | P2 | App.jsx:181-182; main.jsx | `JSON.parse(localStorage…)` has no try/catch and there is no ErrorBoundary. `.map` on non-array fields from old history rows would throw. | Corrupt storage or an odd row means a permanent white screen. | try/catch with a reset; a translated ErrorBoundary with "Start again"; `Array.isArray` guards. | S | Y |
| BUG-30 | P2 | App.jsx:210-214, 222, 489 | Every keystroke fires an unawaited `profiles` upsert, so responses can arrive out of order and errors are ignored. `saveScan` upserts the `profile` captured when the scan started, overwriting edits made during analysis. "Save Profile" only closes the modal. Read in code; the Supabase path was not exercised. | Stale profile data, and a needless write per keystroke. | Keep a local draft and save once (debounced), with feedback; do not upsert the profile inside `saveScan`. | S | Y |
| BUG-31 | P2 | Gemini output (no validation) | Scan 2 (te) contained Korean characters in the Telugu advice: "충 충분ంగా విశ్రాంతి తీసుకోండి". Nothing checks that output is in the expected script. | Garbled text for Telugu readers. | Validate the script per field; on mismatch, retry once or strip the foreign-script tokens. | S | Y |
| BUG-32 | P2 | analysis_utils.py:287-293 | A numeric confidence of 30 (meaning 30 %) becomes `"high"` (offline). Latent. | Wrong green "high confidence". | Treat values above 1 as percentages. | S | Y |
| BUG-33 | P3 | app_main.py:232; analysis_utils.py:240-246 | Non-JSON NIM output (for example truncated at `max_tokens=1600`) is put verbatim into `summary` and `audio_text`, which are displayed and spoken. Latent, because NIM is dead. | Raw JSON shown and read aloud. | Never surface raw model text; return the "unavailable" result instead. | S | Y |
| BUG-34 | P3 | App.jsx:144-148, 404 | `TYPE_META` has no `unknown` entry, so an empty purple pill renders (ss-28). | A visual glitch on failure screens. | Add an `unknown` entry with a label. | S | N |
| BUG-35 | P3 | App.jsx:586-587 | `langOpt` uses the `border` shorthand and `langOptActive` uses `borderColor`. React logs "Removing borderColor border…" (console), and the deselected "English" button keeps a dark border (ss-04). | Wrong selected-state styling. | Use the same longhand properties in both styles. | S | N |
| BUG-36 | P3 | app_main.py:185-195 | `/api/audio?text=` returns HTTP 500 `{"detail":"No text to speak"}`; every exception becomes `detail=str(e)`. | Raw internals; the wrong status code. | Return 422 for empty text and a generic message for 500s. | S | Y |
| BUG-37 | P3 | App.jsx:171, 233 | `URL.createObjectURL(file)` is never revoked and `preview` is never rendered. | Leaks multi-MB photos on low-RAM phones. | Either show the preview (UX-03) and revoke it on reset, or remove it. | S | N |

### 3.2 Dead code and duplicates

| ID | Sev | Location | Finding (evidence) | User impact | Recommended fix | Effort | Beh. |
|---|---|---|---|---|---|---|---|
| DEAD-01 | P2 | backend/llm_engine.py, ocr_engine.py, preprocessing.py, translation_engine.py, normalization.py | Unreachable from `app_main` (import graph). They need packages absent from `requirements.txt` (transformers, torch, cv2, rapidfuzz, googletrans), so they would fail to import on Vercel. They still ship in the deployment bundle. | Confuses maintainers and misleads docs. | Delete them (git history keeps them), or move them to `archive/`. | S | N |
| DEAD-02 | P3 | data/medicines.csv | Referenced only by the dead `normalization.py:8`. It has data errors: "Cetaphil,Cetirizine" (Cetaphil is a skin-care brand) and "Crocine" (should be Crocin). | None today. | Delete it, or fix it and merge the brand→generic map into a KB data file. | S | N |
| DEAD-03 | P3 | backend/main.py:1 | One-line re-export; nothing uses it (vercel.json points at `app_main.py`). | None. | Delete. | S | N |
| DEAD-04 | P2 | backend/test_key.py:5-7 | A scratch script that prints the first 10 characters of `GEMINI_API_KEY` and crashes when the key is unset. It is deployed with the backend. | Risk of leaking a key prefix in logs. | Delete it. If a key check is needed, use a script that prints only "configured: yes/no". | S | N |
| DEAD-05 | P3 | app_main.py:9, 40-47, 61-62; backend/audio/; backend/utils/__pycache__/ | The `/audio` StaticFiles mount and the `AUDIO_DIR.mkdir` are unused (TTS is streamed). Local-only leftovers: the empty `backend/audio/` and `backend/utils/__pycache__/medicine_formatter.*.pyc` from a deleted module. | None. | Remove the mount and the mkdir; delete the local folders. | S | N |
| DEAD-06 | P3 | app_main.py:3, 266, 294 | `uuid`/`file_id` are unused. `audio_url` is built from the unencoded `summary` (raw spaces and `&`, as seen in the captured responses) and is ignored by the frontend, but cached and persisted. | Wasted bytes; a malformed URL in stored data. | Remove both. | S | N |
| DEAD-07 | P3 | App.jsx:2, 15, 171; MedicineOutput.jsx:1 | ESLint: unused imports RotateCcw, MapPin, Scale, Ruler, Phone, ArrowLeft, Trash2 and Globe2; unused `MAX_FILE_SIZE` and `preview`; unused `React` in MedicineOutput. | None. | Remove them (or use `MAX_FILE_SIZE`, see CFG-01). | S | N |
| DEAD-08 | P3 | App.jsx:25-31, 33, 46, 54 and the hi/te equivalents; 17-21; 182 | Dead OTP-era translation keys: `signIn`, `enterMobile`, `getOtp`, `verifyOtp`, `verifyContinue`, `sentCode`, `back`, `resend`, `signOut`, `profile`. `LANGS[].short` is unused. `profile.height` is never editable but is always sent. | Bloat and confusion. | Remove them. | S | N |
| DEAD-09 | P3 | frontend/src/App.css; src/assets/hero.png, react.svg, vite.svg; public/icons.svg; public/favicon.svg | Unreferenced Vite template files (grep). The favicon is the Vite logo. | The browser tab shows Vite's logo. | Delete the unused files; replace the favicon with an ArogyaLens icon. | S | N |
| DEAD-10 | P3 | frontend/src/index.css:1-30, 55-72; App.jsx:509-511 | The CSS variables are defined but no component uses them (all colours are inline hex). `.fade-rise`/`fadeRise` are unused. `@keyframes spin` and the body font are defined in both files. | None. | Make index.css the single source of tokens (CODE-01). | S | N |
| DEAD-11 | P2 | App.jsx:157-164 vs MedicineOutput.jsx:46-53; App.jsx:150-155 vs MO:5-11 vs index.css; App.jsx:201/212/217 vs supabase.js:6; analysis_utils.py:34-85 | Duplicates: two section components; three palettes holding the same hex values; the "cloud enabled" check copied three times and inconsistent with `isMock` (a URL without a key means writes go out with a `'placeholder'` key and fail silently); the hi and te message tables are byte-identical copies of en; normalisation exists in both `analysis_utils` (live) and `normalization.py` (dead). | Inconsistent behaviour and styling. | One `Section`, one token set, `export const cloudEnabled` from supabase.js, real translations. | M | N |

Checked and clean: every npm dependency (`@supabase/supabase-js`, `html2canvas`, `lucide-react`, `react`, `react-dom`) is imported (grep). Every pip requirement is imported by reachable code; `uvicorn` is needed only for local runs. `npx depcheck` was **not** run because it would have to download a package.

### 3.3 Schemas and data contracts

The full shapes, inferred SQL and env-var inventory are in §5.

| ID | Sev | Location | Finding (evidence) | User impact | Recommended fix | Effort | Beh. |
|---|---|---|---|---|---|---|---|
| DATA-01 | P1 | app_main.py:259-299; App.jsx:224 | The response carries no `language` (only inside the unused `audio_url`) and no schema or prompt version. History rows cannot tell which language they are in. | Wrong-voice audio (BUG-20); no way to migrate old rows. | Add `language`, `schema_version` and `kb_version` to every response and scan row. | S | Y |
| DATA-02 | P2 | app_main.py:287-292; App.jsx:393-397 | There are two unrelated shapes (medicine format A, and format B for the rest). The UI tells them apart by `document_type==='medicine' && medicines.length>0`. There are no Pydantic response models, and `/openapi.json` shows no response schema. | Brittle; caused BUG-26. | One discriminated-union Pydantic model with `response_model=`, and a generated TS/JSDoc type. | M | N |
| DATA-03 | P2 | MedicineOutput.jsx; App.jsx | Emitted but never rendered: `positive_note`, `medicines[].composition`, `analysis_source` (persisted to `scans`) and `audio_url`. (`safety_*` is covered in BUG-05.) | Lost information (composition reveals duplicate paracetamol). | Render composition and `positive_note`; drop `audio_url`; keep `analysis_source` internal. | S | Y |
| DATA-04 | P2 | app_main.py:268, 297; scan_cache.py | The cache key is `sha256(image_bytes + language)`: no separator, no prompt, KB or model version, no TTL. `language` is not validated ("fr" or "EN" create separate keys holding English output). Low-confidence and NIM results are cached. The key and the "medicines only" privacy rule **match the docs** (How_It_Works:76-84, app_main.py:295-298). But the type is decided by the model, so a misclassified prescription would be cached; the risk is low because the key is the exact bytes. | After a KB fix, old wrong answers (BUG-01) keep being served from the cache. | Key = `v{schema}:{kb}:{lang}:{sha256}`; validate the language against `LANG_MAP`; add a TTL; cache only high-confidence Gemini medicine results; purge after any KB change. | S | Y |
| DATA-05 | P2 | App.jsx:174-178, 203, 205, 213, 222, 224 | The anonymous device id is stored in the `profiles.phone` and `scans.user_phone` columns. `created_at` is set by the client. | Misleading schema; timestamps can be wrong or spoofed. | Rename to `device_id`/`user_id` (with the auth migration, SEC-02); use the server default `now()`. | M | Y |
| DATA-06 | P2 | App.jsx:182, 222, 484 | `age` and `weight` come from `<input type=number>` as strings, `''` by default, and are sent with every upsert, along with an always-empty `height`. If the database columns are numeric, the upsert fails and `saveScan` returns early, so **no scan is ever saved** (see Needs confirmation NC-02). | Possibly broken history in production. | Send `null` for empty values and cast to numbers; validate ranges. | S | Y |
| DATA-07 | P2 | repo | There are no schema, migration or RLS files for `profiles` and `scans`. The only DDL is the `scan_cache` SQL in a docstring (scan_cache.py:9-15). | The database cannot be reproduced or reviewed. | Add `supabase/migrations/0001_init.sql` (§5.2). | S | N |
| DATA-08 | P3 | app_main.py:51, 306, 216-217 vs 291 | The API version is "4.0" in FastAPI but "4.1-medicine-format" in `/health`. `analysis_source` survives only for medicine results. | Debugging confusion. | Use one version constant; handle `analysis_source` the same way everywhere. | S | N |

### 3.4 UI/UX and flow

| ID | Sev | Location | Finding (evidence) | User impact | Recommended fix | Effort | Beh. |
|---|---|---|---|---|---|---|---|
| UX-01 | P1 | App.jsx:292-320, 536-546, 555, 562 | The mobile home screen overflows. Measured at 375 px: `main.scrollWidth` 517; the "Prescription" chip starts at x = -18 (off-screen and not reachable by scrolling); the "Upload File" action is at x 331–398, half off-screen; the About grids use three columns (ss-01, ss-02, ss-05). | The primary action is half hidden for the target user. | Mobile-first layout: stacked full-width "Take photo" and "Choose photo" buttons (56 px+), chips wrap, About grids `auto-fit minmax(240px,1fr)`, 16 px gutters. | M | N |
| UX-02 | P1 | App.jsx:167, 486-488 | The only language control is the third field inside the Profile modal, opened through an unlabelled person icon. The default is English whatever the device language. | A Telugu-only user cannot find their language. | A visible EN / हिं / తె switch on the first screen and in the nav, initialised from the device language, remembered (BUG-14). | S | Y |
| UX-03 | P1 | App.jsx:230-234 | Choosing a photo starts analysis immediately, with no preview, rotate or retake step (the `preview` state exists but is never shown). | A blurry or wrong photo costs a full wait (and a paid call). | A preview screen with "Use this photo" (primary) and "Retake"; a simple blur or darkness hint. | M | Y |
| UX-04 | P1 | App.jsx:378-383 | The waiting screen has no visible spinner (BUG-12), no photo thumbnail, no elapsed or progress hint, no cancel and no timeout message. The nav stays active (BUG-19). | The user cannot tell whether the app is working. | Thumbnail, animated indicator with reduced-motion fallback, staged messages ("Reading…", "Explaining…"), Cancel, and a timeout state after about 30 s. | M | Y |
| UX-05 | P1 | MedicineOutput.jsx (whole); App.jsx:336, 359 | There is no medical disclaimer anywhere. The prompt tells the model to supply "standard commonly-recommended adult guidance" (app_main.py:96), which is shown under DOSAGE and FREQUENCY exactly like printed facts. Copy says "Act with confidence" and "explained the way a doctor would". | Over-trust in guidance that may not apply to this patient. | A calm, persistent, translated line on every result: "This explains your document. Always follow your doctor or pharmacist." Mark general guidance as such. | S | Y |
| UX-06 | P1 | App.jsx:397-475 | Only `MedicineOutput` has Download. Prescription and lab results, the ones most worth taking to a doctor, have no download or print. | A promised feature is missing for two of the three document types. | A shared result toolbar (Listen, Save, Print) in both views. | S | Y |
| UX-07 | P1 | App.jsx (no History API); logo at 275 | No routing. Verified: pressing browser back with the Profile modal open left the app (went to `about:blank`). The logo is not a link, and a result has no "Back" or "Home" except the CTA at the bottom. | Android back exits the app and loses the result (local mode). | `pushState` for preview, result and modals; `popstate` closes the modal or steps back; logo goes Home. | M | Y |
| UX-08 | P1 | App.jsx:397-475 | Unclear or unknown results look like normal results: title, Care, AI Summary, Timeline, Key Points, Play Audio (ss-28, ss-30). The timeline repeats the actions word for word (`_normalize_timeline` fallback), and the only CTA is "Scan Another Document". | The user does not realise the photo failed and should retake it. | A dedicated "We could not read this photo" screen with tips and a primary "Retake photo" button. | S | Y |
| UX-09 | P1 | MedicineOutput.jsx:171-180 | "Important Warnings" (overdose, dangerous combinations) is placed after the summary **and every medicine card**, two or three screens down on a phone. | Critical warnings are missed. | Put warnings directly under the title, with an icon and the first line read aloud. | S | N |
| UX-10 | P2 | App.jsx:399-401; MedicineOutput.jsx:56-80 | The first thing on a result is the banner "high Confidence • The image is very clear…": a raw lowercase English enum and jargon. Colours differ between views (pink vs yellow for non-high). | Meaningless or alarming to a layperson. | Show this only when there is a problem: "Photo is a little unclear – check with your pharmacist", translated. | S | Y |
| UX-11 | P2 | App.jsx:422-437 | Lab status is shown only by tint. "low" uses a calm sky blue (Hb 9.4 looks benign, ss-27). Values are drawn in a pastel at 2.2–2.5:1 contrast. | Abnormal values do not stand out. | A text badge ("LOW ↓" / "HIGH ↑" / "Normal ✓", translated), dark text colours and a plain-language sentence. | S | N |
| UX-12 | P2 | MedicineOutput.jsx:205-211 | Every key point gets a green check, including cautions ("Be careful as it may cause drowsiness", ss-12). The model also flagged a valid expiry date ("Do not use after February 2027") as a yellow warning. | Mixed signals. | A neutral bullet for key points; only real problems get warning styling; adjust the prompt for expiry. | S | N |
| UX-13 | P2 | App.jsx:478-493, 568-569, 584-585 | The Profile modal is 520 px tall with no scrolling. At 360×400 (keyboard open) its top was at -60 and the Save button out of reach (ss-32). The select has no chevron and 40 px of empty left padding; Weight has no unit; "Save Profile" only closes because saving happens per keystroke; age, weight and location are never used. | Form errors; doubt about whether data was saved. | Scrollable sheet (`max-height: 90dvh`), real Save with confirmation, units, collect only fields that are used. | M | Y |
| UX-14 | P2 | App.jsx:495-505 | History: the empty state has low-contrast text and no CTA (ss-06). Items show title and date only, with no type label, time, language or delete. In local mode history vanishes on reload while About says "saved… anytime". | Hard to find past scans. | A "Scan your first document" CTA, a type chip, date and time in the app locale, delete, and accurate copy. | M | Y |
| UX-15 | P2 | MedicineOutput.jsx:91-102 | The download menu does not close on an outside tap or Escape. The "Download as Image" label wraps and centres (ss-15). "Download as PDF" opens the print dialog, which confuses elderly users. | Friction. | Two plainly labelled buttons ("Save as picture", "Print / Save PDF") without a dropdown. | S | N |
| UX-16 | P2 | App.jsx:292-302 | The Prescription / Lab Report / Medicine chips look like buttons but do nothing. | False affordance. | Restyle them as an illustration with a "Works with:" caption, or make them examples. | S | N |
| UX-17 | P2 | App.jsx:288-290, 316-320, 324-375 | Copy and tone: an English uppercase tagline; an italic quote; jargon labels ("AI Summary", "Care", "Confidence"); an "Encrypted" claim; a long English marketing About section. On mobile the first screen is all headline, and the action sits below the fold. | The 5-second test fails: purpose and action are not obvious. | Lead with one sentence and one big "Take a photo of your medicine" button; move About behind a link. | M | N |
| UX-18 | P3 | MedicineOutput.jsx:87-103; App.jsx:404 | Play Audio is a small, two-line button next to Download with the same visual weight (ss-10). Audio is not offered as the primary experience. | Low-literacy users may miss audio. | A large "Listen" button (with icon) as the first action on every result. | S | N |
| UX-19 | P3 | App.jsx:520, 530, 605 | A `100vh` root plus an inner scroller: on Android the URL bar never collapses and the bottom content sits under browser chrome. This also causes BUG-17 and BUG-27. | Cramped viewport. | Let the document scroll; use `min-height:100dvh`. | S | N |

### 3.5 Accessibility

| ID | Sev | Location | Finding (evidence) | User impact | Recommended fix | Effort | Beh. |
|---|---|---|---|---|---|---|---|
| A11Y-01 | P1 | App.jsx:304, 310, 501 | The upload actions and history rows are `<div onClick>` (`tabIndex -1`, no role). The a11y snapshot shows "Open Camera" and "Upload File" as plain text, and the file inputs are `display:none`. | Keyboard, switch and screen-reader users cannot scan or open history (WCAG 2.1.1, 4.1.2). | Use `<button>` or `<label for>` tied to visually hidden inputs; make history rows buttons. | S | N |
| A11Y-02 | P1 | App.jsx:279, 481, 498 | The profile button (with no name saved) and both close buttons are icon-only with no `aria-label`. Lighthouse flags "button-name"; the snapshot shows them as unnamed "button". | Screen readers announce just "button". | Add `aria-label`s (translated). | S | N |
| A11Y-03 | P1 | App.jsx:483-487 | No `<label>` has `htmlFor` and no input has an `id` (`labelsFor: ["(no for)"×5]`). The snapshot shows an unnamed textbox and spinbuttons. | The form cannot be used with a screen reader (1.3.1). | Pair the labels and inputs. | S | N |
| A11Y-04 | P1 | App.jsx:478-505 | The modals have no `role="dialog"`, `aria-modal` or `aria-labelledby`. Escape does nothing (verified). Focus stays on the button behind the modal and is not trapped or returned; the background stays in the tab order. Back exits the app (UX-07). | Disorienting for screen-reader and keyboard users. | Native `<dialog>` with `showModal()`, or a focus-trap hook; Escape; return focus; history integration. | M | N |
| A11Y-05 | P1 | colours across App.jsx and MedicineOutput.jsx | Lighthouse color-contrast fails on 8 nodes. Computed ratios: body text `#7A7490` on white 4.44 and on page background 4.17; white on the primary `#7C6FCD` button 4.19; badges 3.55; mint labels `#4CBFA4` 2.26; pink `#E986A8` 2.49 (including "Analysis Failed"); sky `#72B4E8` 2.23 (including low lab values); footer and dates `#B0AACC` 2.08–2.22; step numbers 1.78; input borders 1.17 (1.4.11). | Hard to read for older eyes on cheap screens. | Use the AA tokens in §4.14 (for example secondary text `#5A5470` at 7.15:1, primary `#5B4EC2` at 6.34:1 with white). | S | N |
| A11Y-06 | P2 | App.jsx:525, 528, 572; MO:21-22 | Measured tap targets: History 77×20, profile 46×38, close 36×36, Download 130×39, language options about 38 px tall. | Missed taps for elderly users. | At least 48×48 for everything, 56 px for primary actions. | S | N |
| A11Y-07 | P2 | index.css:43; App.jsx S.*; MO M.* | The body is 14 px. Result text measured 14.5–16 px; labels 9–12 px (`miniCodeStatic` 9 px, tagline 10 px, `dLabel` 11 px). | Below the 18 px target for results. | Body 18 px on results (Indic scripts 18–20 px), 16 px minimum elsewhere, 13 px minimum for labels. | S | N |
| A11Y-08 | P2 | index.html:2 | `<html lang="en">` stays "en" after switching to Telugu (verified). The language buttons have no `lang` attribute or `aria-pressed`. | Screen readers and TTS use English rules for Telugu. | An effect that sets `document.documentElement.lang`, plus `lang` and `aria-pressed` on each option. | S | N |
| A11Y-09 | P2 | App.jsx:378-475 | No `aria-live`/`role=status` for analysing, result or error (`ariaLive:false`), and no focus moves to the result heading. | Blind users are not told that analysis finished. | A polite live region; focus the heading on each phase. | S | N |
| A11Y-10 | P3 | App.jsx:284, 405, 433-434; MO:49, 106, 126 | No `<main>` landmark (Lighthouse). The generic result has no h1; MedicineOutput jumps from h1 to h3; section labels are `<div>`s; the 🕒 and 📅 emoji are read aloud. | Harder navigation. | Landmarks, a proper heading order, `aria-hidden` on decorative emoji. | S | N |
| A11Y-11 | P3 | index.css:47-53, 90-94; App.jsx:510, 541, 568 | `button { transition: all }` applies regardless of reduced motion; the spinner animation is not gated; `backdrop-filter` blur is heavy on cheap GPUs. | Motion sensitivity; jank. | Gate the animations; drop the blur on low-end devices. | S | N |
| A11Y-12 | P3 | MedicineOutput.jsx:92 | The download toggle has no `aria-expanded` or `aria-haspopup`. | A minor screen-reader issue. | Add them, or remove the dropdown (UX-15). | S | N |

### 3.6 i18n

| ID | Sev | Location | Finding (evidence) | User impact | Recommended fix | Effort | Beh. |
|---|---|---|---|---|---|---|---|
| I18N-01 | P1 | App.jsx and MedicineOutput.jsx (lines below) | About 50 hard-coded English strings. **App.jsx:** 145-147 (type labels and codes), 288 (tagline), 327-373 (whole About), 387 "Analysis Failed", 389 "Try Again", 241 "Analysis failed", 404 "Play Audio", 412 "What To Do", 420 "Details", 445 "Timeline", 464 "Key Points", 485 "Select State", 137-142 state names. **MedicineOutput.jsx:** 85 "Medicine", 89 "Play/Pause Audio", 92 "Download", 96, 99, 111 fallback, 118 "Medicines Detected", 133 "Dosage", 139 "Frequency", 150 "Instructions", 156 "Side Effects / Warnings", 173, 184, 197, 206. See ss-13, ss-19, ss-24. | The Telugu and Hindi experience is half English. | Move every string into per-language files; add a lint check for raw JSX text. | M | N |
| I18N-02 | P1 | analysis_utils.py:34-85, 327; app_main.py:174, 176, 180 | The backend `hi` and `te` message tables are byte-identical English copies, so a Telugu user with a failed scan gets an all-English "Medical Image Review Needed" screen (ss-28, confirmed via the real fallback path). The "Item" default and all `HTTPException` details are English. | Failure screens in a foreign language. | Translate the tables; return error codes and let the frontend localise them. | S | N |
| I18N-03 | P1 | App.jsx:385-391 | Every error state is English regardless of language (ss-08 te: "Analysis Failed / Analysis failed"; ss-29 te: "Failed to fetch"). | The user is stuck. | Translated error copy (see BUG-15). | S | N |
| I18N-04 | P1 | App.jsx:393-475, 487 | Switching language after a result relabels the chrome but leaves the content in the old language ("high నమ్మక స్థాయి" plus English content, ss-13). There is no "Show in Telugu?" option. | A confusing mixed-language page. | Store the result language; when the UI language differs, offer "Explain again in Telugu" (re-request; free for cached medicines). | M | Y |
| I18N-05 | P2 | App.jsx:400; MO:78 | The confidence enum is printed raw in English ("high", "low"). | A stray English word. | Map it through translations. | S | N |
| I18N-06 | P2 | App.jsx:534 (`lineHeight 1.1`, `letterSpacing -1px`), 596; MO:19 | In Telugu the h1 vowel signs collide between lines (ss-05). | Hard-to-read headings. | Line-height of 1.4 or more for Indic scripts, no negative letter-spacing, `:lang()` overrides. | S | N |
| I18N-07 | P2 | index.html:10 | Only Inter (Latin) is loaded, at weights 400–700, while the UI uses 800/900 (synthesised). No Noto Sans Telugu or Devanagari, so the app depends on system fonts (fine on Windows and most Android; untested on older phones). | Inconsistent glyphs; faux-bold. | Load Noto Sans Telugu and Devanagari subsets with `display=swap`; match the weights; self-host. | S | N |
| I18N-08 | P2 | App.jsx:501 | `toLocaleDateString()` follows the device locale, not the app language (ss-17 shows "11/27/2026"). | An ambiguous US date format. | `toLocaleDateString(lang + '-IN', {day:'numeric', month:'long', year:'numeric'})`. | S | N |
| I18N-09 | P2 | App.jsx:137-142, 485 | The State list is English-only and has no union territories (Delhi, J&K, Ladakh, Puducherry, Chandigarh…). | Some users cannot pick their region. | Translated list including UTs, or drop the field (UX-13). | S | N |
| I18N-10 | P2 | app_main.py:241 | The OpenFDA check runs only for English. | No safety check at all for hi and te users. | See BUG-06; normalise names to English generics first. | M | Y |
| I18N-11 | P3 | MedicineOutput.jsx:70 | The PNG filename strips non-ASCII, so a Telugu title gives ".png". | A nameless file. | Unicode-safe slug with a dated fallback name. | S | N |

### 3.7 Code structure and maintainability

| ID | Sev | Location | Finding (evidence) | User impact | Recommended fix | Effort | Beh. |
|---|---|---|---|---|---|---|---|
| CODE-01 | P2 | App.jsx (609 lines); MedicineOutput.jsx | One component holds the i18n dictionary, every screen, Supabase, audio and 88+42 style objects; MedicineOutput has 30+16. With inline styles media queries are impossible, which is the root cause of BUG-07, BUG-08 and UX-01. | Slow, risky changes. | Split into screens, hooks and i18n files; CSS (modules or plain) built on tokens (§6.2). | L | N |
| CODE-02 | P2 | App.jsx:174, 286-321 | Naming left over from earlier designs: `phone` holds a device id; `*Static`, `staticLayoutPC` and `DesktopSection` are used on mobile too. | Misleading code. | Rename (`deviceId`, `HomeScreen`, `Section`). | S | N |
| CODE-03 | P2 | App.jsx:6-12; vite.config.js | The API base falls back silently to `window.location.origin` when `VITE_API_URL` is unset in production, and to `localhost:8000` locally. There is no dev proxy, so testing from a phone on the LAN fails. | Misconfigured deployments fail silently (NC-06). | Require `VITE_API_URL` in production builds (fail the build); add a `server.proxy` for dev. | S | N |
| CODE-04 | P2 | openfda.py:33; llm_engine.py:51; App.jsx:207, 223, 226, 261 | Inconsistent error handling: `print` vs `logger`; frontend errors only go to `console.error`; Supabase errors are swallowed; there is no error reporting. | Silent failures in production. | One logger with redaction; surface sync failures to the user; optional error reporting. | M | N |
| CODE-05 | P2 | app_main.py:185-299; nim_engine.py:23-49 | Handlers are `async def` but call blocking I/O: the sync Gemini client, `requests` (cache and OpenFDA), the sync OpenAI client and gTTS. Each request blocks the event loop. | Concurrent requests queue up under uvicorn. | Plain `def` handlers (threadpool), `asyncio.to_thread`, or async clients. | M | N |
| CODE-06 | P3 | frontend (ESLint) | `npm run lint` exits 1 with 12 errors and 1 warning, including `react-hooks/immutability` (`fetchCloudData` used before it is declared, App.jsx:197) and `exhaustive-deps` (198). | Lint cannot gate CI. | Fix them, and run lint in CI. | S | N |
| CODE-07 | P3 | app_main.py:37, 190; App.jsx:15; scan_cache.py:62; analysis_utils caps; MO:68 | Magic numbers and strings: 10 MB in two places, 3500 TTS characters, 6 s and 5 s timeouts, list caps [:5]/[:6]/[:8]/[:10], `'#F7F6FC'` vs `'#F8F7FF'`. No type hints or docstrings on the endpoints; no Pydantic models. | Drift between layers. | One config module; shared constants; typed models. | S | N |
| CODE-08 | P3 | repo | There are no automated tests anywhere (no pytest or vitest; `test_key.py` is not a test). The pure functions in `medicine_kb` and `analysis_utils` are easy to unit-test and caused most of the P0/P1 issues. | Regressions in medical logic go unnoticed. | Add pytest for KB matching and the normalisers (table-driven, from this report's examples) and vitest for the render logic. | M | N |
| CODE-09 | P3 | app_main.py:26; nim_engine.py:10 | `load_dotenv` is called in two modules; config is read at import in some places and lazily in others (scan_cache.py:33-39). | Import-order surprises (BUG-10). | A single settings object loaded once. | S | N |

### 3.8 Config, build and deploy

| ID | Sev | Location | Finding (evidence) | User impact | Recommended fix | Effort | Beh. |
|---|---|---|---|---|---|---|---|
| CFG-01 | P1 | app_main.py:37; App.jsx:15, 237-240; backend/vercel.json | `MAX_UPLOAD_BYTES` is 10 MB, the frontend constant is unused and there is no client-side downscaling. Vercel Functions limit request bodies to 4.5 MB (a documented platform limit; not tested on production). Many 12 MP phone photos are 3–8 MB. Locally, a 14.5 MB file was uploaded in full before a 413 was returned (ss-08). | Many camera photos fail in production with "Analysis failed". | Resize on a canvas to about 1600 px longest side, JPEG quality around 0.8 (under 1 MB) before upload; enforce the limit with a friendly message; set the server limit to 4 MB. | M | Y |
| CFG-02 | P1 | backend/vercel.json:1-4 | Uses the legacy `builds` format, with no `functions` or `maxDuration` settings. The worst-case pipeline is sequential (3 Gemini + 2 NIM + OpenFDA pairs + 2×6 s Supabase) and can exceed any plan limit (NC-04). | Timeouts in production show up as generic failures. | Move to a `functions` config (or `api/` layout) with an explicit `maxDuration`, plus the budget in BUG-16. | S | Y |
| CFG-03 | P2 | backend/requirements.txt | Unpinned: an openai 2.x upgrade is exactly what makes BUG-10 crash. google-genai is 1.2.0 locally. No Python version is pinned (local is 3.14). | Non-reproducible deployments. | Pin exact versions (or use pip-tools); add `.python-version` or Vercel runtime config. | S | N |
| CFG-04 | P2 | backend/, frontend/ | No `.env.example` anywhere. Seven env vars are read in code (§5.4). `VITE_API_URL` is required in production but missing from `frontend/.env` and from the docs. | New developers and deployments guess. | Add `backend/.env.example` and `frontend/.env.example` (names and comments only). | S | N |
| CFG-05 | P2 | .gitignore:4, 10; frontend/.gitignore:13 | `git check-ignore`: `.env.production`, `backend/.env.local` and `frontend/.env.production` are **not** ignored (only `.env`, `*.env` and `frontend/*.local` are). `.vercel/` is not ignored. The `backend/uploads` rules are obsolete. Good news: `git log --all` shows no `.env`, `__pycache__` or `scan_cache.json` was ever committed, and a pattern scan of the full history found no Google, NVIDIA or JWT key strings. | Risk of committing secrets. | Add `.env*` with an exception for `!.env.example`, and `.vercel/`; drop the stale rules. | S | N |
| CFG-06 | P3 | frontend/package.json:2-4 | `"name": "frontend"`, `"version": "0.0.0"`, no `engines` field. | Cosmetic and tooling. | `"arogyalens-frontend"`, a real version, `engines.node`. | S | N |
| CFG-07 | P3 | build output | `vite build`: `dist/assets/index-*.js` is 634.95 kB (170.77 kB gzip), triggering the "chunks larger than 500 kB" warning. Lint fails. There is no CI. | Slower loads (PERF-01). | Code-split (PERF-01) and add a CI workflow (lint, build, pytest). | M | N |
| CFG-08 | P3 | app_main.py:51 | FastAPI `/docs`, `/redoc` and `/openapi.json` are public (`/docs` returned 200). | Information exposure; invites abuse. | `docs_url=None` in production. | S | N |
| CFG-09 | P3 | frontend/index.html; public/ | No meta description (Lighthouse SEO), no `robots.txt` (the SPA fallback serves HTML, so Lighthouse reports "robots.txt is not valid"), no manifest or theme-color; the favicon is Vite's. | Poor share and search presence (SEO 82). | Add the meta tags, `robots.txt`, a manifest and a real icon. | S | N |

### 3.9 Security and privacy

| ID | Sev | Location | Finding (evidence) | User impact | Recommended fix | Effort | Beh. |
|---|---|---|---|---|---|---|---|
| SEC-01 | P0 | App.jsx:41, 78, 115 (footer), 357 (About); How_It_Works.txt:274-276 | The UI says "Encrypted · Documents are never stored" and "Documents are processed, never stored. Your data stays yours." In reality `saveScan` inserts `result_data` (the full extracted content; scan 3's summary read "This prescription is for Sample Patient, who is 67 years old…") into Supabase `scans` (App.jsx:224-225). Medicine results go to the shared `scan_cache`. Profiles hold name, age, weight and location. | Users share health documents on the strength of a false promise. | Change the copy immediately to describe the real flow; add a short privacy notice and consent on first use; add a delete-my-data option (SEC-07). | S | Y |
| SEC-02 | P0 | App.jsx:200-228; supabase.js:3-13 | The frontend reads and writes `profiles` and `scans` with the **public anon key and no Supabase Auth session**, filtering only client-side with `.eq('phone'/'user_phone', deviceId)`. For history to work at all, RLS must grant `anon` SELECT, INSERT and UPDATE with `using (true)`. Anyone holding the bundled key can then run `GET /rest/v1/scans?select=*` and read every user's prescriptions and lab results, and overwrite profiles. If RLS denies instead, every write silently fails. This is inferred from code; the live policy state was deliberately not queried (NC-01). | A likely exposure of every user's health records. | Supabase anonymous sign-in (`signInAnonymously`) with a `user_id uuid default auth.uid()` column and `auth.uid()` policies (§5.2), or route all database access through the backend. Audit and rotate after the fix. | L | Y |
| SEC-03 | P1 | App.jsx:257; app_main.py:185-193 | The full `audio_text` (health information) is sent as a GET query string. Verified in the server access log: `GET /api/audio?text=Hello%20there!%20This%20is%20Sinarest…`. The URL ends up in platform logs, browser history and proxies; 729 Telugu characters produced a URL of about 5.9 KB. gTTS then forwards the text to Google's translate TTS endpoint. | Health data in logs; possible URL-length failures (NC-07). | POST with a JSON body, or have `/analyze` return a short-lived audio token; document the third-party processing. | M | Y |
| SEC-04 | P2 | app_main.py:53-59 | `allow_origins=["*"]` with `allow_credentials=True`: Starlette echoed `Origin: https://evil.example` with `allow-credentials: true` (curl). There is no rate limiting on `/analyze` (paid Gemini calls) or `/api/audio` (an open TTS proxy). | Any site can spend the Gemini quota or proxy TTS. | An explicit origin allow-list, `allow_credentials=False`, per-IP rate limits and a daily quota. | S | Y |
| SEC-05 | P2 | app_main.py:172-182, 264 | Validation trusts the client's `content_type` (any `image/*`, including SVG) with no magic-byte check. The whole body is read into memory before the size check. An empty content type is treated as JPEG and sent to Gemini. | Wasted cost; a memory DoS locally. | Sniff magic bytes (JPEG, PNG, WebP, HEIC); stream with a cap; reject the rest before any provider call. | S | Y |
| SEC-06 | P2 | App.jsx:174-178 | The identity is `device_${Math.random()…}${Date.now()}` in localStorage, which is neither cryptographically random nor bound to any authentication. | Weak identity (made moot by SEC-02). | `crypto.randomUUID()` in the interim; real anonymous auth with SEC-02. | S | Y |
| SEC-07 | P2 | App.jsx:495-505; scan_cache.py | There is no way to delete history (`Trash2` is imported but unused), no retention or TTL on `scans` or `scan_cache`, and profile health fields are collected without a stated purpose. | Users cannot remove their health data (and India's DPDP Act requires user rights). | Delete per item and delete everything; a retention policy; collect only needed fields. | M | Y |
| SEC-08 | P3 | openfda.py:33; app_main.py:195, 217, 236; test_key.py:7 | Medicine names (prescription content) are printed to stdout on errors; raw exception text goes to clients and logs; `test_key.py` prints a key prefix. | Minor data leakage. | Redacting logger; generic client errors; delete `test_key.py`. | S | N |
| SEC-09 | P3 | app_main.py:302-313 | `/health` discloses which providers are configured and the upload limit. | Reconnaissance aid. | Return minimal health information publicly; put the details behind an admin token. | S | N |

### 3.10 Performance

| ID | Sev | Location | Finding (evidence) | User impact | Recommended fix | Effort | Beh. |
|---|---|---|---|---|---|---|---|
| PERF-01 | P2 | frontend bundle; MedicineOutput.jsx:2; supabase.js | A single 635 kB JS chunk (171 kB gzip), with html2canvas and supabase-js loaded eagerly. Trace (Slow 4G, 4× CPU): **LCP 4,589 ms, render delay 4,024 ms**; DOM-size and third-party insights flagged. | Slow first paint on cheap phones. | Dynamically `import()` html2canvas when "Save picture" is tapped; lazy-load supabase-js and result screens; trim lucide imports. | S | N |
| PERF-02 | P1 | App.jsx:237-240 | The original camera file is uploaded as-is (and base64-encoded again for NIM, nim_engine.py:27). | Slow and expensive uploads on rural networks; failures on Vercel (CFG-01). | Client-side downscale and compression (CFG-01). | M | Y |
| PERF-03 | P2 | index.html:8-10 | The Google Fonts stylesheet is render-blocking (trace estimates **935 ms** of FCP/LCP savings), and weights 800/900 are requested in CSS but not loaded. | Slower first paint. | Self-host the subset fonts with `font-display: swap` and preload them; or use the system font stack. | S | N |
| PERF-04 | P2 | app_main.py:185-193 | TTS took about 6 s before playback for 830 characters of English (measured). gTTS makes many sequential calls to Google; there is no caching; `StreamingResponse(BytesIO)` iterates line by line; there is no `Cache-Control`. | A long silent wait after tapping Listen. | Generate audio once per result (cache by hash of text and language), return it as a `Response`, start generating on result arrival, consider a faster TTS. | M | Y |
| PERF-05 | P2 | openfda.py:17-34 | O(n²) sequential HTTP calls (up to 28 for 8 medicines), 5 s timeout each, inside the request path. | Up to two minutes extra latency. | Batch the lookup or use a local table, in parallel with a timeout (BUG-06). | S | Y |
| PERF-06 | P3 | index.css:90-94; App.jsx:541, 568 | `* { transition … }` on every element, `backdrop-filter: blur()` on the upload panel and overlay, large shadows. | Jank on low-end GPUs. | Limit transitions to interactive elements; remove the blur. | S | N |

### 3.11 Repo and docs

| ID | Sev | Location | Finding (evidence) | User impact | Recommended fix | Effort | Beh. |
|---|---|---|---|---|---|---|---|
| DOCS-01 | P1 | README.md:17-20, 26 | The README claims OTP login (removed in `5fb71a8`), "Download or **share** … as PDF or image" (no share; download only for medicines), drug-interaction warnings (never displayed), "no hallucinated dosages" and "same scan… same trusted answer" (BUG-01/02), and an NVIDIA NIM fallback (end of life). | Judges, users and contributors are misled. | Rewrite the feature list to match reality, with known limitations listed. | S | N |
| DOCS-02 | P2 | README.md:41-53 | Setup omits the env vars, Supabase setup, `VITE_API_URL`, deploy steps (two Vercel projects), Python and Node versions, and an architecture diagram. | Hard to run or deploy. | `docs/SETUP.md` plus `.env.example` files. | S | N |
| DOCS-03 | P2 | implementation_plan.md | The original plan (React Native/Expo, TrOCR, Mistral via Ollama, IndicNLP, RapidFuzz, voice autoplay) no longer matches the code. | Confusing source of truth. | Move it to `docs/archive/` with a note, or delete it. | S | N |
| DOCS-04 | P3 | frontend/README.md | The stock Vite README. | Noise. | Delete, or replace with frontend-specific notes. | S | N |
| DOCS-05 | P2 | ArogyaLens_How_It_Works.txt (untracked) | The most detailed doc, but wrong in places: it says `normalization.py` is live (216-218); says "photo/PDF" upload (32-33, 261); describes a graceful "Please retake" message on total failure (118-119; it is actually a full fallback result screen); describes the NIM 90B/11B fallback (110-116, now end of life); repeats the privacy and interaction claims (151-158, 274-276); omits that OpenFDA output is never shown. | The team will answer judges' questions wrongly. | Correct it and commit it as `docs/ARCHITECTURE.md`. | S | N |
| DOCS-06 | P2 | repo | Missing: env setup, the Supabase schema and RLS (§5.2), a privacy notice, a medical disclaimer policy, testing instructions, and an outline of KB provenance and review. | Gaps for maintainers and for compliance. | Add the docs listed in §6.2. | M | N |

---

## 4. Screen-by-screen UX review

The quality bar: a 65-year-old Telugu reader on a cheap Android phone, with low medical literacy, who must never feel lost, never see a raw error and never doubt what to tap next.

### 4.1 Home (idle) and About
- **Screenshots:** ss-01 (375 en), ss-02 (About 375), ss-05 (375 te), ss-24 (375 hi), ss-21 (1440 en).
- **What works:**
  - On desktop the layout is clean and calm, with a clear headline and two actions.
  - Hindi and Telugu headline translations exist.
- **What's wrong:**
  - The mobile layout overflows (UX-01): Upload is half off-screen and a chip cannot be reached.
  - There is no visible language switch (UX-02).
  - The tagline and About are English (I18N-01).
  - Telugu headline glyphs collide (I18N-06).
  - The privacy claim is false (SEC-01).
  - The footer text is 2.08:1 contrast (A11Y-05).
  - The chips look tappable but are not (UX-16).
  - Both actions are non-focusable divs (A11Y-01).
- **Ideal (375 px):**
```
┌───────────────────────────────┐
│ ArogyaLens        [EN|हिं|తె] │  ← language always visible, 48px targets
├───────────────────────────────┤
│  Understand your medicine     │  18–28px, line-height ≥1.4
│  Take a photo. We explain it  │
│  in simple words and speak it.│
│ ┌───────────────────────────┐ │
│ │  📷  Take a photo          │ │  primary, full width, 56px
│ └───────────────────────────┘ │
│ ┌───────────────────────────┐ │
│ │  🖼  Choose from gallery   │ │  secondary, full width, 56px
│ └───────────────────────────┘ │
│  Works with: medicine strip · │
│  prescription · lab report    │
│  ⓘ We save your results on    │
│    this phone/our server.     │  ← honest privacy line + link
│  [ My past scans ]            │
└───────────────────────────────┘
```

### 4.2 Camera and upload (native file picker)
- **What works:** `capture="environment"` opens the rear camera on Android; "Choose from gallery" is a separate path.
- **What's wrong:**
  - The UI promises "Any photo or PDF", but PDFs are rejected (ss-07; BUG-15, DOCS-01).
  - There is no client-side size or type check (CFG-01).
  - There is no compression (PERF-02).

### 4.3 Preview (missing)
- **What's wrong:** there is no preview at all. Analysis starts as soon as a file is chosen (UX-03).
- **Ideal:** the photo, a "Use this photo" button (primary, 56 px), "Retake" (secondary), and a hint if the photo is dark or blurry.

### 4.4 Analysing
- **Screenshot:** ss-09.
- **What works:** the copy is translated.
- **What's wrong:**
  - The spinner is invisible (BUG-12).
  - No thumbnail, progress, cancel or timeout (UX-04, BUG-16).
  - No `aria-live` (A11Y-09).
  - The nav stays active, which allows races (BUG-19).
- **Ideal:** the thumbnail, an animated indicator (static under reduced motion), staged messages, and a Cancel button. After about 30 s: "This is taking longer than usual. Keep waiting / Try again".

### 4.5 Result: medicine
- **Screenshots:** ss-10, ss-11, ss-12 (en 375); ss-19, ss-20 (te 375); ss-13 (language switched after the result).
- **What works:**
  - The card structure (name, purpose, dose box, instructions, warnings, safety, advice, key points) is sensible.
  - The model's language is warm and simple.
- **What's wrong:**
  - **Wrong KB facts** (BUG-01, BUG-02, BUG-03).
  - Warnings and the Telugu frequency are clipped (BUG-07).
  - Important warnings come last (UX-09).
  - The confidence banner is jargon (UX-10).
  - There is no disclaimer (UX-05).
  - Cautions carry green ticks (UX-12).
  - Labels are English (I18N-01).
  - The side-effect split bug (BUG-22).
- **Ideal (375 px, top to bottom):**
```
[ ◀ Back ]                         [EN|हिं|తె]
⚠ Do not take with other paracetamol medicines   ← important warnings first (red, icon)
SINAREST (Paracetamol + …)        Tablets
For cold and flu
┌─────────────┬──────────────────┐
│ HOW MUCH    │ HOW OFTEN        │  ← stacks on narrow screens, never clipped
│ 1 tablet    │ 2 times a day    │
└─────────────┴──────────────────┘
After food · with water
May cause sleepiness — do not drive
[ 🔊  Listen ]   [ 💾 Save ]   [ 🖨 Print ]       ← Listen is the biggest
ⓘ General guidance from the label. Always follow your doctor or pharmacist.
[ Scan another ]
```

### 4.6 Result: prescription
- **Screenshots:** ss-22 (1440), ss-23 (375).
- **What works:** each medicine is a card with dose, when and duration, and the timeline is clear on desktop.
- **What's wrong:**
  - The two-column layout runs off-screen on a phone (BUG-08).
  - The interaction warning is never shown (BUG-05) and is unreliable (BUG-06).
  - There is no download (UX-06).
  - The "Play Audio" button never toggles (BUG-21).
  - The patient's name is in the summary and saved to the cloud (SEC-01).
- **Ideal:** one column; a red interaction banner at the top when relevant; a per-medicine "morning / afternoon / night" row with sun and moon icons (parked idea for the visual, but the layout fix is in scope).

### 4.7 Result: lab report
- **Screenshots:** ss-25, ss-26 (375 hi), ss-27 (1440 hi).
- **What works:** the plain-language "this is lower than normal; normal is 13–17" sentences are excellent.
- **What's wrong:**
  - The values are off-screen on a phone (BUG-08).
  - Status is colour-only, and low values look calm (UX-11).
  - "See a doctor" (`safety_message`) is not shown (BUG-05).
  - The section labels are English (I18N-01).
- **Ideal:** a summary line ("2 results need attention") above a list of rows like `Haemoglobin  9.4 g/dL  LOW ↓` with the explanation beneath; normal results collapsed under "4 results are normal".

### 4.8 Result: unclear or unknown, and total failure
- **Screenshots:** ss-30 (real Gemini on a blurry photo, te), ss-28 (all-providers-failed fallback, te).
- **What works:** Gemini's Telugu "unclear photo" text is kind and clear.
- **What's wrong:**
  - It is presented like a normal result (UX-08).
  - The fallback is English for te and hi (I18N-02).
  - The type badge is empty (BUG-34).
  - The CTA is "Scan another" instead of "Retake".
  - The timeline duplicates the actions.
- **Ideal:** an illustration, "We could not read this photo", three picture tips (light, flat, whole label), and a primary "Retake photo" button.

### 4.9 Audio
- **Evidence:** network logs; the sequence of button-label samples.
- **What works:** playback, pause and resume within one result; a double tap toggles cleanly; only one request per result.
- **What's wrong:**
  - About 6 s of silence with no loading state (BUG-21, PERF-04).
  - The voice language is wrong after a switch (BUG-20).
  - The audio is stale after opening history (BUG-09).
  - Health text in the URL (SEC-03).
  - The prescription and lab view never shows Pause.
- **Ideal:** a Listen button with loading, playing, paused and error states; the audio language follows the result; a "Listen again" option; the first warning is spoken first.

### 4.10 Download menu
- **Screenshots:** ss-15 (menu), ss-16 (resulting PNG), ss-14 (print output: 1 page).
- **What's wrong:**
  - The PDF output is clipped (BUG-17).
  - The PNG includes the open menu and buttons (BUG-18).
  - The menu does not close on an outside tap (UX-15).
  - Prescriptions and lab reports have no download (UX-06).
- **Ideal:** two plain buttons. The print/PDF output is a clean one-column document with the logo, date, language and disclaimer.

### 4.11 History
- **Screenshots:** ss-06 (empty), ss-17 (filled), ss-18 (blank screen after opening an item).
- **What's wrong:**
  - The blank dead end in local mode (BUG-13).
  - Stale audio (BUG-09).
  - No delete (SEC-07).
  - Date format (I18N-08).
  - Low-contrast empty state with no CTA (UX-14).
  - Lost on reload in local mode.
- **Ideal:** a full-screen list grouped by date, with a type chip, title, time and language, swipe or tap to delete, and an empty state with a "Scan your first document" button.

### 4.12 Profile
- **Screenshots:** ss-03 (en), ss-04 (te), ss-32 (360×400 clipped).
- **What's wrong:**
  - The language setting lives here only (UX-02).
  - No scrolling on short screens (UX-13).
  - Unlabelled fields (A11Y-03).
  - Save does not save (BUG-30).
  - States English and incomplete (I18N-09).
  - The data is not used anywhere.
- **Ideal:** a scrollable sheet with only Name and Language (plus age if analysis will use it), a real Save with a "Saved ✓" toast, and translated, complete options.

### 4.13 Error states
- **Screenshots:** ss-07 (PDF), ss-08 (14.5 MB, te), ss-29 (backend down, te).
- **What's wrong:** generic or raw English text; Try Again resets (BUG-15, I18N-03); the 2.49:1 pink title (A11Y-05).
- **Ideal:**

| Cause | Message (translated) | Actions |
|---|---|---|
| Wrong type | "Please choose a photo (JPG or PNG)." | [Choose another photo] |
| Too big | Not shown: the photo is compressed automatically. | (none) |
| Offline | "No internet. Check your connection." | [Try again] keeps the same photo |
| Server busy | "Our helper is busy. Please try again in a minute." | [Try again] |

### 4.14 Proposed design tokens

All pairs below were checked for WCAG AA with the same formula as A11Y-05.

| Token | Value | Notes |
|---|---|---|
| `--color-bg` | `#F8F7FF` | page |
| `--color-surface` | `#FFFFFF` | cards |
| `--color-text` | `#1C1A35` | 16.8:1 on white |
| `--color-text-secondary` | `#5A5470` | 7.15:1 on white, 6.72:1 on bg (replaces `#7A7490`) |
| `--color-text-muted` | `#6E6888` | 4.94:1 on bg; use only for 16 px+ (replaces `#B0AACC`) |
| `--color-primary` | `#5B4EC2` | white text 6.34:1 (replaces `#7C6FCD` for fills) |
| `--color-primary-tint` | `#EDEAFC` | primary text on it 5.36:1 |
| `--color-success-text / bg` | `#1E7A65` / `#E2F7F2` | 4.67:1 |
| `--color-warning-text / bg` | `#8A5A14` / `#FDF3E2` | 5.37:1 |
| `--color-danger-text / bg` | `#B42318` / `#FEF3F2` | 6.05:1 (warnings, HIGH) |
| `--color-info-text / bg` | `#1A5E96` / `#E6F3FC` | 6.03:1 (use for "info", never for LOW) |
| `--color-border` | `#C9C4E0` | at least 3:1 for input borders (1.4.11), against current 1.17:1 |
| Type scale | 14 / 16 / 18 / 20 / 24 / 28 / 32 px | body on results 18 px; UI minimum 16 px; labels minimum 13 px uppercase-free |
| Line-height | 1.5 body · 1.3 headings Latin · **1.6 body / 1.4 headings for `:lang(te)`, `:lang(hi)`** | no negative letter-spacing on Indic scripts |
| Font | Inter (Latin) + Noto Sans Telugu + Noto Sans Devanagari, weights 400/600/700 | self-hosted, `font-display: swap` |
| Spacing | 4, 8, 12, 16, 24, 32, 48 px | 16 px page gutter on mobile, 24–40 px desktop |
| Radius | 8 (inputs) · 12 (buttons) · 16 (cards) · 999 (chips) | currently 8–32 px are mixed |
| Tap size | minimum 48×48; primary 56 px tall, full width on mobile | gap of at least 8 px between targets |
| Breakpoints | 480 · 768 · 1024 px | mobile-first |
| Motion | 150–200 ms ease-out, only on interactive elements | all removed under `prefers-reduced-motion: reduce` |
| Elevation | 0 / 1 (`0 1px 3px rgb(0 0 0 / 8%)`) / 2 (modal) | drop `backdrop-filter` |

---

## 5. Data contracts

### 5.1 Frontend ↔ backend calls

| Call | Where | Request | Response |
|---|---|---|---|
| Analyse | App.jsx:240 | `POST {API}/analyze?language=en\|hi\|te`, multipart field `file`, no timeout | JSON (A or B below), or `{detail}` with 400/413/422 |
| Audio | App.jsx:257 | `GET {API}/api/audio?text=<audio_text or summary>&lang=<current UI lang>` via `new Audio()` | `audio/mpeg` stream, or 500 `{detail:str(e)}` |
| Health | (not used by frontend) | `GET /health` | `{status, version, providers{gemini_configured,nvidia_configured,audio_enabled}, max_upload_bytes}` |
| Supabase | App.jsx:203, 205, 213, 222, 225 | `profiles.select('*').eq('phone',id).single()`; `scans.select('*').eq('user_phone',id).order('created_at',desc)`; `profiles.upsert({phone,...profile})`; `scans.insert({...}).select().single()` | as stored |
| Backend → Supabase | scan_cache.py:58-90 | `GET /rest/v1/scan_cache?key=eq.<sha>&select=result`; `POST ?on_conflict=key` with `Prefer: resolution=merge-duplicates`, service key, 6 s timeout | |

### 5.2 Response JSON shapes, as actually emitted

**A. Medicine.** Emitted only when the raw `document_type == "medicine"` and `medicines` is a non-empty list (app_main.py:287). This is the only shape that gets cached. The example is abridged from live scan 1.

```json
{
  "document_type": "medicine",
  "confidence": "high | medium | low",
  "confidence_note": "string",
  "title": "string",
  "summary": "string",
  "medicines": [
    { "name": "", "purpose": "", "dosage": "", "frequency": "", "instructions": "", "side_effects": "a; b", "composition": "" }
  ],
  "important_warnings": ["string (≤6)"],
  "safety_checks": [{ "status": "safe | warning", "message": "string" }],
  "advice": ["string (≤6)"],
  "key_points": ["string (≤6)"],
  "audio_text": "string",
  "analysis_source": "gemini:<model> | nvidia:<model>[:text] | \"\"",
  "audio_url": "/api/audio?text=<RAW unencoded summary>&lang=<lang>"
}
```

`medicines` is capped at 10 entries.

**B. Prescription, lab report or unknown.** Also emitted for "medicine" results that fail the strict check above (BUG-26), and by `build_unavailable_result`.

```json
{
  "document_type": "prescription | lab_report | medicine | unknown",
  "confidence": "high | medium | low",
  "confidence_note": "", "reassurance": "", "title": "", "summary": "",
  "what_to_do": ["≤5"],
  "details": [{ "name": "", "primary": "", "secondary": "", "when": "", "duration": "", "status": "normal | high | low | info" }],
  "key_points": ["≤5"],
  "safety_ok": true,
  "safety_message": "",
  "timeline": [{ "step": "", "action": "" }],
  "audio_text": "",
  "positive_note": "",
  "audio_url": ""
}
```

`details` is capped at 8 entries and `timeline` at 4. `analysis_source` is dropped from this shape.

**Rendering matrix** (✓ rendered · ✗ ignored · ⚠ mishandled):

| Field | Medicine view (MedicineOutput.jsx) | Rx/Lab view (App.jsx) |
|---|---|---|
| document_type | routing only; badge hard-coded "Medicine" (85) | badge via TYPE_META; empty for `unknown` ⚠ (404) |
| confidence | ⚠ raw English word (78) | ⚠ raw English word (400) |
| confidence_note | ✓ (79) | ✓ (400) |
| title | ✓ h1 (106); ⚠ PNG filename strips non-ASCII (70) | ✓ h2 (405) |
| summary | ✓ (110) | ✓ (409) |
| reassurance | n/a | ✓ (406); empty panel if missing ⚠ |
| medicines[].name / purpose / dosage / frequency / instructions | ✓ (126-151); ⚠ clipped on mobile (BUG-07) | n/a |
| medicines[].side_effects | ⚠ split on "." (121) | n/a |
| medicines[].composition | ✗ | n/a |
| important_warnings | ✓ but last (172) | n/a |
| safety_checks | ✓ (187) | n/a |
| advice | ✓ (196) | n/a |
| key_points | ✓ with green ticks ⚠ (205-211) | ✓ (463-469) |
| what_to_do | n/a | ✓ (411-417) |
| details[] | n/a | ✓; status colour-only ⚠; empty `primary` gives an empty pill |
| timeline | n/a | ✓ (444-461) |
| safety_ok / safety_message | n/a | **✗ (BUG-05)** |
| positive_note | n/a | ✗ |
| audio_text | audio only (255) | audio only |
| analysis_source | ✗ (persisted to scans) | (absent) |
| audio_url | ✗ | ✗ |

**Missing-field handling.** The backend fills every key with defaults: `_stringify`, the list normalisers, and the fallback strings (BUG-28). The frontend guards optional arrays with `?.length`, but has no `Array.isArray` guards and no ErrorBoundary (BUG-29). If an older history row stores a string where an array is expected, `.map` throws.

**Error responses:**

| Case | Response |
|---|---|
| Empty file | 400 "The uploaded file is empty." |
| Non-image or PDF | 400 "Please upload a valid image file." |
| Over 10 MB | 413 "Please upload an image smaller than 10 MB." |
| No `file` field | 422 (FastAPI) |
| All providers fail | 200 with shape B, `unknown`/`low` (English text in every language) |

### 5.3 Inferred Supabase schema and recommended RLS (SQL text only; nothing was run)

```sql
-- ===== Inferred CURRENT schema (from frontend/src/App.jsx:203-225 and backend/scan_cache.py:9-15) =====
create table public.profiles (
  phone      text primary key,             -- actually an anonymous device id "device_<rand><ts>" (App.jsx:174-177)
  name       text,
  age        text,                         -- sent as '' or a numeric string; type unknown (NC-02)
  weight     text,                         -- idem
  height     text,                         -- never editable in UI, always ''
  location   text,
  language   text default 'en',
  created_at timestamptz default now()     -- assumed; select('*') result is spread back into upserts
);

create table public.scans (
  id            bigint generated always as identity primary key,   -- assumed (insert().select().single())
  user_phone    text not null references public.profiles(phone),   -- FK per comment at App.jsx:221
  title         text,
  document_type text,                       -- medicine | prescription | lab_report | unknown
  summary       text,
  result_data   jsonb not null,             -- full analysis incl. patient name/age/values
  created_at    timestamptz not null        -- currently set by the CLIENT (App.jsx:224)
);

create table public.scan_cache (           -- documented in scan_cache.py docstring
  key        text primary key,              -- sha256(image_bytes || language)
  result     jsonb not null,
  created_at timestamptz not null default now()
);
alter table public.scan_cache enable row level security;  -- no policies: service role only (correct)

-- For today's frontend to work with the anon key, policies equivalent to these MUST exist,
-- which expose every row to anyone holding the public anon key (SEC-02):
--   create policy ... on profiles for select/insert/update to anon using (true) with check (true);
--   create policy ... on scans    for select/insert           to anon using (true) with check (true);
```

```sql
-- ===== RECOMMENDED schema + RLS (with Supabase anonymous sign-in: supabase.auth.signInAnonymously()) =====
-- Anonymous users get role "authenticated" and a stable auth.uid(); no phone/OTP needed.
alter table public.profiles add column user_id uuid unique default auth.uid();
alter table public.scans    add column user_id uuid default auth.uid();
-- (backfill/migrate or drop legacy device-id rows, then:)
alter table public.profiles alter column user_id set not null;
alter table public.scans    alter column user_id set not null;
alter table public.scans    alter column created_at set default now();
create index if not exists scans_user_created_idx on public.scans (user_id, created_at desc);

alter table public.profiles enable row level security;
alter table public.scans    enable row level security;
revoke all on public.profiles, public.scans, public.scan_cache from anon;

create policy profiles_select_own on public.profiles for select to authenticated using (user_id = auth.uid());
create policy profiles_insert_own on public.profiles for insert to authenticated with check (user_id = auth.uid());
create policy profiles_update_own on public.profiles for update to authenticated using (user_id = auth.uid()) with check (user_id = auth.uid());
create policy profiles_delete_own on public.profiles for delete to authenticated using (user_id = auth.uid());

create policy scans_select_own on public.scans for select to authenticated using (user_id = auth.uid());
create policy scans_insert_own on public.scans for insert to authenticated with check (user_id = auth.uid());
create policy scans_delete_own on public.scans for delete to authenticated using (user_id = auth.uid());
-- no UPDATE policy on scans (immutable history)

-- scan_cache stays service-role only (no policies). Add a TTL job, e.g. delete where created_at < now() - interval '30 days'.
```

```sql
-- Read-only check the project owner can run to settle NC-01/NC-02 (do NOT run against prod without owner approval):
select c.relname, c.relrowsecurity from pg_class c join pg_namespace n on n.oid=c.relnamespace
 where n.nspname='public' and c.relname in ('profiles','scans','scan_cache');
select tablename, policyname, roles, cmd, qual, with_check from pg_policies where schemaname='public';
select table_name, column_name, data_type, is_nullable, column_default from information_schema.columns
 where table_schema='public' and table_name in ('profiles','scans','scan_cache') order by table_name, ordinal_position;
```

**Cache key and privacy rule versus the docs.**
- The key is `sha256(content + language.encode())` (app_main.py:268). The docs (How_It_Works:76-81) say "SHA-256 of the image + language", which matches.
- The rule "only medicines are cached" (app_main.py:297) matches the docs (How_It_Works:81-84).
- Caveats: the classification is made by the model; there is no versioning or TTL (DATA-04); and the docs' wider claim that personal data is not stored is false for `scans` (SEC-01).

**Field naming across layers:**

| Concept | Backend | Frontend | Database |
|---|---|---|---|
| user identity | n/a | `phone` (state) | `profiles.phone`, `scans.user_phone` |
| result type | `document_type` | `document_type` | `scans.document_type` |
| full result | response body | `result` | `scans.result_data` |
| language | `language` (query) | `lang` | `profiles.language` (missing on scans) |

### 5.4 Environment variables

| Variable | Read at | Side | Present locally (name only) | Required? | Notes |
|---|---|---|---|---|---|
| `GEMINI_API_KEY` | app_main.py:31; test_key.py:6 | backend | yes | yes (primary AI) | |
| `GEMINI_MODELS` | app_main.py:34 | backend | no | optional | defaults to `gemini-2.5-flash,gemini-flash-latest,gemini-2.5-pro` |
| `MAX_UPLOAD_BYTES` | app_main.py:37 | backend | no | optional | defaults to 10 MB, which exceeds Vercel's 4.5 MB (CFG-01) |
| `NVAPI_KEY` | nim_engine.py:14, 24; app_main.py:309 | backend | yes | **effectively mandatory** (BUG-10) | the fallback models are end of life (BUG-11) |
| `SUPABASE_URL` | scan_cache.py:35 | backend | yes | optional | if unset, a local JSON file cache is used (writes fail on Vercel and are logged) |
| `SUPABASE_SERVICE_KEY` | scan_cache.py:39 | backend | yes | optional | the service role bypasses RLS; must never reach the frontend |
| `VITE_API_URL` | App.jsx:7 | frontend | **no** | **yes in production** (NC-06) | otherwise `window.location.origin` is used |
| `VITE_SUPABASE_URL` | supabase.js:3, 6; App.jsx:201, 212, 217 | frontend | yes | optional | the app checks the URL only; supabase.js checks both (DEAD-11) |
| `VITE_SUPABASE_ANON_KEY` | supabase.js:4, 6 | frontend | yes | optional | public by design; only safe with proper RLS (SEC-02) |
| (`OPENAI_API_KEY`) | implicitly by the openai SDK | backend | no | n/a | if set, it would be sent to NVIDIA instead of failing (BUG-10 side effect) |

### 5.5 Reachability map

- **Backend:** `app_main` reaches `analysis_utils`, `medicine_kb`, `scan_cache`, `nim_engine` and `openfda`. Unreachable: `main` (an alias), `llm_engine`, `normalization`, `ocr_engine`, `preprocessing`, `translation_engine` and `test_key`.
- **Frontend:** `main.jsx` imports `index.css` and `App.jsx`, which imports `supabase.js` and `components/MedicineOutput.jsx` (and through it `html2canvas`). Unreachable: `App.css` and every file in `src/assets/*`. `public/icons.svg` is unused; `public/favicon.svg` is used.

---

## 6. File inventory

### 6.1 Every tracked file

| File | Action | Reason / proof of references |
|---|---|---|
| `.gitignore` | Rewrite | Add `.env*` (with `!.env.example`) and `.vercel/`; drop the stale `backend/uploads` rules (CFG-05). |
| `README.md` | Rewrite | Inaccurate features; setup is incomplete (DOCS-01/02). |
| `implementation_plan.md` | Move → `docs/archive/` (or Delete) | Obsolete plan; referenced by no code (DOCS-03). |
| `backend/app_main.py` | Keep (refactor) | Vercel entry point (`vercel.json:2`). Remove the dead mount, `uuid` and `audio_url`; add timeouts and models. |
| `backend/analysis_utils.py` | Keep (fix) | Live normaliser (imported at app_main:18). Fix BUG-23/24/25/28; translate the messages; possibly split into `normalize.py` and `messages.py`. |
| `backend/medicine_kb.py` | Rewrite | Live (app_main:19). Matching and gating logic (BUG-01..03); move the data to a reviewed JSON/CSV file. |
| `backend/scan_cache.py` | Keep (fix) | Live (app_main:20). Versioned key, TTL (DATA-04). |
| `backend/nim_engine.py` | Rewrite or Delete | Live import (app_main:21), but the client is created at import (BUG-10) and the models are end of life (BUG-11). |
| `backend/openfda.py` | Rewrite or Delete | Live (app_main:22) but unreliable and its output is unseen (BUG-05/06). |
| `backend/main.py` | Delete | Not referenced (`vercel.json` and README use `app_main`). |
| `backend/llm_engine.py` | Delete | Unreachable (import graph); Ollama on localhost. |
| `backend/normalization.py` | Delete | Unreachable; superseded by `analysis_utils`. |
| `backend/ocr_engine.py` | Delete | Unreachable; transformers/torch are not in requirements. |
| `backend/preprocessing.py` | Delete | Unreachable; cv2 is not in requirements. |
| `backend/translation_engine.py` | Delete | Unreachable; googletrans is not in requirements. |
| `backend/test_key.py` | Delete | Scratch script; prints a key prefix (DEAD-04). |
| `backend/requirements.txt` | Rewrite | Pin versions (CFG-03). |
| `backend/vercel.json` | Rewrite | `functions` config with `maxDuration` (CFG-02). |
| `data/medicines.csv` | Delete (or Merge into the KB data file after correction) | Used only by the dead `normalization.py:8`; has data errors. |
| `frontend/.gitignore` | Keep | Already ignores `*.local`; the root rules cover `.env*` after CFG-05. |
| `frontend/README.md` | Delete (or Rewrite) | Vite template (DOCS-04). |
| `frontend/eslint.config.js` | Keep | Working config (optionally add jsx-a11y). |
| `frontend/index.html` | Rewrite | Meta description, theme-color, fonts, manifest (CFG-09, I18N-07). |
| `frontend/package.json` | Keep (edit) | Name and version (CFG-06). |
| `frontend/package-lock.json` | Keep | Lockfile. |
| `frontend/vite.config.js` | Keep (edit) | Add the dev proxy and manual chunks (CODE-03, PERF-01). |
| `frontend/public/favicon.svg` | Rewrite | The Vite logo; replace with an ArogyaLens icon (referenced at index.html:5). |
| `frontend/public/icons.svg` | Delete | Unreferenced (grep); Vite social sprite. |
| `frontend/src/main.jsx` | Keep (edit) | Add the ErrorBoundary (BUG-29). |
| `frontend/src/App.jsx` | Rewrite (split) | Monolith (CODE-01). |
| `frontend/src/components/MedicineOutput.jsx` | Keep (split / fix) | Live result view; fix BUG-07/17/18/22. |
| `frontend/src/supabase.js` | Keep (edit) | Export `cloudEnabled`; add anonymous auth (SEC-02). |
| `frontend/src/index.css` | Rewrite | Becomes `tokens.css` plus base styles. |
| `frontend/src/App.css` | Delete | Not imported anywhere (grep). |
| `frontend/src/assets/hero.png` | Delete | Unreferenced (grep). |
| `frontend/src/assets/react.svg` | Delete | Unreferenced. |
| `frontend/src/assets/vite.svg` | Delete | Unreferenced. |
| *(untracked)* `ArogyaLens_How_It_Works.txt` | Rewrite → `docs/ARCHITECTURE.md` (tracked) | Most detailed doc but has errors (DOCS-05). |
| *(untracked)* `AUDIT_PROMPT.md` | Keep untracked or Move → `docs/audit/` | Audit brief; not part of the product. |
| *(local only)* `backend/audio/`, `backend/utils/__pycache__/` | Delete locally | Empty or stale (DEAD-05). |

### 6.2 Current and proposed folder trees

**Current (tracked):**
```
ArogyaLens/
├─ .gitignore  README.md  implementation_plan.md
├─ backend/  analysis_utils.py app_main.py llm_engine.py main.py medicine_kb.py nim_engine.py
│            normalization.py ocr_engine.py openfda.py preprocessing.py requirements.txt
│            scan_cache.py test_key.py translation_engine.py vercel.json
├─ data/     medicines.csv
└─ frontend/ .gitignore README.md eslint.config.js index.html package.json package-lock.json vite.config.js
   ├─ public/ favicon.svg icons.svg
   └─ src/    App.css App.jsx index.css main.jsx supabase.js
      ├─ assets/ hero.png react.svg vite.svg
      └─ components/ MedicineOutput.jsx
```

**Proposed:**
```
ArogyaLens/
├─ README.md                      (accurate features, quick start, links)
├─ .gitignore                     (.env*, !.env.example, .vercel/)
├─ docs/
│  ├─ ARCHITECTURE.md             (from How_It_Works.txt, corrected)
│  ├─ SETUP.md                    (env vars, Supabase, Vercel x2, versions)
│  ├─ PRIVACY.md  MEDICAL-SAFETY.md (disclaimer policy, KB provenance & review log)
│  ├─ AUDIT_REPORT.md  audit/screenshots/
│  └─ archive/implementation_plan.md
├─ supabase/migrations/0001_init.sql   (tables + RLS from §5.3)
├─ backend/
│  ├─ app_main.py                 (FastAPI app + routes only; Vercel entry)
│  ├─ settings.py                 (env, limits, versions)
│  ├─ providers/{gemini.py, nim.py}
│  ├─ pipeline/{normalize.py, messages_{en,hi,te}.py, schema.py (Pydantic)}
│  ├─ safety/{medicine_kb.py, kb_data.json, interactions.py}
│  ├─ cache.py  tts.py
│  ├─ tests/{test_kb.py, test_normalize.py, test_api.py}
│  ├─ requirements.txt (pinned)  .env.example  vercel.json
└─ frontend/
   ├─ index.html  package.json  vite.config.js  eslint.config.js  .env.example
   ├─ public/{favicon.svg, robots.txt, manifest.webmanifest}
   └─ src/
      ├─ main.jsx  App.jsx (state machine + routing only)
      ├─ i18n/{index.js, en.js, hi.js, te.js}
      ├─ api/{analyze.js, audio.js}          (timeouts, error mapping)
      ├─ lib/{supabase.js, storage.js, image.js (resize/compress)}
      ├─ hooks/{useAudio.js, useHistory.js, useProfile.js, useLanguage.js}
      ├─ screens/{Home, Preview, Analyzing, ResultMedicine, ResultDocument, Unreadable, History, Profile, ErrorScreen}.jsx
      ├─ components/{Modal, LanguageSwitch, ResultToolbar, Disclaimer, StatusBadge, Section}.jsx
      └─ styles/{tokens.css, base.css, print.css}
```

---

## 7. Fix roadmap (ordered, safe batches for a future implementation session)

| Batch | Contents (finding IDs) | Depends on | Risk notes |
|---|---|---|---|
| **0 · Hygiene and immediate truth** | Delete dead files (DEAD-01..05, DEAD-09); lint fixes (DEAD-06/07/08/10, CODE-06); `.gitignore` (CFG-05); pin requirements (CFG-03); `.env.example` (CFG-04); package name (CFG-06); **correct the privacy copy now** (SEC-01, text only); hide `/docs` (CFG-08). | none | No behaviour change apart from the copy. Verify Vercel still builds after deleting files. |
| **1 · P0 medical safety and crash** | First write table-driven pytest cases from this report (CODE-08). Then: KB matching and gating plus provenance (BUG-01/02/03); rebuild audio and summary after enrichment (BUG-04); render `safety_message` (BUG-05); fix or remove OpenFDA (BUG-06, I18N-10, PERF-05); lazy NIM client and supported model, or drop it (BUG-10/11); history audio teardown (BUG-09); side-effect split (BUG-22); status and safety normalisers (BUG-23/24); frequency normaliser (BUG-25); routing (BUG-26); quick CSS fix for mobile clipping (BUG-07/08, a temporary class plus media query). **Purge `scan_cache` after the KB change** (DATA-04, NC-14). | Batch 0 | The highest-value batch. KB content needs pharmacist review (NC-11). Changing the KB invalidates cached answers, so a cache purge or key version bump is required. |
| **2 · P0 privacy (backend and database)** | Supabase anonymous auth, `user_id` and RLS migration (SEC-02, DATA-05/06/07); TTS via POST (SEC-03); CORS allow-list and rate limits (SEC-04); input validation (SEC-05); delete history and retention (SEC-07); log redaction (SEC-08). | Batch 1 (shared files) | **Live production database migration.** Back up first, stage on a branch project, plan the backfill of legacy device-id rows (or a clean break with notice), deploy the frontend and RLS together, then verify the anon key can no longer read other users' rows. |
| **3 · P1 flow bugs** | Timeouts, budget and abort (BUG-16, CFG-02); error mapping (BUG-15, I18N-03); spinner (BUG-12); local-mode history (BUG-13); language persistence (BUG-14); race handling (BUG-19); audio state hook and result language (BUG-20/21, DATA-01); scroll reset (BUG-27); print CSS (BUG-17); PNG export (BUG-18); client-side image compression (CFG-01, PERF-02); fallback text (BUG-28); ErrorBoundary (BUG-29); profile save (BUG-30). | Batch 1 | Compression changes the bytes and therefore the cache key; acceptable once batch 1 has purged the cache. |
| **4 · Frontend restructure** | Split App.jsx and move to CSS tokens (CODE-01/02/03/04, DEAD-11); lazy-load html2canvas and supabase (PERF-01); fonts (PERF-03, I18N-07). | Batch 3 | Pure refactor. Snapshot-test or screenshot-diff before and after. |
| **5 · UX, a11y and i18n** | Mobile-first home with a visible language switch (UX-01/02, UX-17); preview step (UX-03); analysing screen (UX-04); disclaimer (UX-05); toolbar for every result type (UX-06, UX-15, UX-18); routing and back (UX-07); "unreadable" screen (UX-08); warnings first (UX-09); confidence copy (UX-10); lab status badges (UX-11, A11Y-10); key-point icons (UX-12); profile sheet (UX-13); history (UX-14); chips (UX-16); dvh (UX-19); all of A11Y-01..12; all of I18N-01..11; design tokens (§4.14). | Batch 4 | Re-test at 360/375/412 px in all three languages; run Lighthouse again (target a11y score of 95 or more). |
| **6 · Backend cleanup** | Async and blocking I/O (CODE-05); Pydantic response models (DATA-02); config module (CODE-07/09); cache TTL and versioning (DATA-04); script validation of model output (BUG-31); misc (BUG-32/33/36, DATA-03/08, SEC-09, PERF-04). | Batch 1 | Response-model changes must stay backwards-compatible with stored `result_data`. |
| **7 · Docs** | README (DOCS-01/02); ARCHITECTURE.md from How_It_Works (DOCS-05); archive the plan (DOCS-03); frontend README (DOCS-04); PRIVACY, MEDICAL-SAFETY and SETUP (DOCS-06); SEO assets (CFG-09). | Batches 1–6 | Docs must describe the shipped behaviour, so write them last. |

---

## 8. Needs confirmation

| ID | Suspected issue | Why it is unverified | What would confirm it |
|---|---|---|---|
| NC-01 | The live RLS on `profiles` and `scans` lets anon read all rows (SEC-02). | The production database must not be touched. | The owner runs the read-only `pg_class`/`pg_policies` query in §5.3, or tries `GET /rest/v1/scans?select=id&limit=1` with the anon key from a fresh browser. |
| NC-02 | `profiles.age/weight` are numeric, so `''` makes the upsert fail and **no scan is ever saved** (DATA-06). | Schema unknown. | The `information_schema.columns` query in §5.3, or checking whether `scans` has rows from recent production use. |
| NC-03 | `select('*')` returns extra columns (id, created_at) that are spread back into upserts. | Schema unknown. | Same column query. |
| NC-04 | The Vercel plan's function duration limit, and whether Fluid compute is on; real p95 of `/analyze` (CFG-02, BUG-16). | Production config is not visible. | The Vercel project settings and function logs. |
| NC-05 | Phone photos over 4.5 MB fail in production (CFG-01). | Not tested against production (no writes allowed). | Upload a 5 MB test image to a staging deployment. |
| NC-06 | Production `VITE_API_URL` is set correctly; if not, every scan goes to the static frontend. | The local `frontend/.env` has no `VITE_API_URL`; the subagent saw `(void 0)` in a local build. | Vercel environment settings, or a network log on a staging copy. |
| NC-07 | Long Telugu `audio_text` exceeds proxy or Vercel URL limits (SEC-03). | URL limits were not exercised; 729 characters made a 5.9 KB URL locally. | Request `/api/audio` on staging with 3,500 Telugu characters (about 30 KB URL). |
| NC-08 | Health images go to Gemini under free-tier terms that allow use for product improvement. | Key tier unknown. | The Google AI Studio or GCP billing settings for the key. |
| NC-09 | html2canvas breaks Telugu conjuncts where `letter-spacing` is set, and long PNGs fail on iOS Safari or in-app browsers (canvas size limit). | Only tested in desktop headless Chrome with English. | A device test on iOS Safari and Android Chrome or WhatsApp's in-app browser with a Telugu result. |
| NC-10 | The print dialog on Android Chrome also captures the open menu. | The headless print test used the home page. | Device test. |
| NC-11 | Clinical accuracy of each KB entry (for example paracetamol "Do not exceed 3 tablets a day", a fixed metformin "Twice a day", ranitidine's regulatory status). | Needs a pharmacist. | Pharmacist review signed off in `docs/MEDICAL-SAFETY.md`. |
| NC-12 | A supported NIM vision model is available on this account (BUG-11). | Only a deliberately invalid key was used. | `GET /v1/models` with the real key on a dev machine. |
| NC-13 | The model translates `safety_checks.status` in hi/te at scale (BUG-24). | 5 scans are too few. | Log enum compliance across a sample of production results. |
| NC-14 | The production `scan_cache` already holds wrong KB-enriched answers (for example Sinarest as paracetamol). | Cache not inspected. | Count cache rows whose medicine name contains "sinarest", "saridon", "combiflam" or "dolonex". |

---

## 9. Parked ideas (out of scope: new functionality)

- PWA install and an offline shell; "Add to home screen" prompt.
- Medicine schedule view (morning, afternoon and night sun/moon icons) and reminders from a prescription.
- Share the result with family on WhatsApp (a text summary plus the image).
- Voice-first mode: auto-play audio, adjustable speed, read the first warning first.
- More languages (Tamil, Kannada, Marathi, Bengali, Odia).
- On-device photo quality check (blur, glare, darkness) before upload.
- Barcode or QR scanning on strips; multi-page prescriptions.
- PDF upload support (Gemini accepts PDFs natively).
- Detect duplicate ingredients across the medicines in a user's history (for example two paracetamol products).
- A "Was this correct?" feedback button that feeds KB review.
- Large-text and high-contrast toggle.
- "Call pharmacist / doctor" quick action; nearby Jan Aushadhi or generic price information.
- An SMS or IVR channel for feature phones.

---

## Appendix A: method, tooling output and limitations

### A.1 Tooling

- **`npm run lint`:** exit 1, 12 errors and 1 warning.
  - App.jsx:2: unused RotateCcw, MapPin, Scale, Ruler, Phone, ArrowLeft, Trash2, Globe2.
  - App.jsx:15: `MAX_FILE_SIZE`; App.jsx:171: `preview`.
  - App.jsx:197: react-hooks/immutability; App.jsx:198: exhaustive-deps (warning).
  - MedicineOutput.jsx:1: `React`.
- **`npm run build`:** OK in 9.3 s. `index.html` 0.72 kB, CSS 1.33 kB, JS **634.95 kB (gzip 170.77 kB)**, with a warning about chunks over 500 kB. Output went to the gitignored `frontend/dist`.
- **`python -c "import app_main"`** (repo, `PYTHONDONTWRITEBYTECODE=1`): OK. Routes: `/openapi.json`, `/docs`, `/docs/oauth2-redirect`, `/redoc`, `/audio` (mount), `/api/audio`, `/analyze`, `/health`.
- **uvicorn and `/health`:** `{"status":"ok","version":"4.1-medicine-format","providers":{"gemini_configured":true,"nvidia_configured":true,"audio_enabled":true},"max_upload_bytes":10485760}`.
- **pyflakes and ruff:** not installed, so skipped. I used a stdlib AST checker instead: unused `app_main.py:266 file_id`, `llm_engine.py:2 json`, `main.py:1 app`, `preprocessing.py:3 Image`; also the import graph in §5.5.
- **`npx depcheck`:** skipped, because it would download a package (counts as installing). Dependencies were checked by grep instead.
- **Zero-cost curl tests:**

| Request | Result |
|---|---|
| empty file | 400 |
| PDF | 400 |
| text/plain | 400 |
| 14.5 MB PNG | 413 |
| no file | 422 |
| `/api/audio?text=` | 500 "No text to speak" |
| missing text | 422 |
| CORS from `evil.example` | origin echoed with credentials |
| `/docs` | 200 |
| `/audio/x.mp3` | 404 |

- **Offline Python checks:** KB matching, normalisers and fallback language, as quoted in the findings.
- **Lighthouse** (mobile, `vite preview` of a build without Supabase env): Accessibility 74, Best Practices 100, SEO 82. Failing audits: button-name, color-contrast (8 nodes), landmark-one-main, meta-description, robots-txt. The tool's "Performance" category is replaced by a trace: Slow 4G with 4× CPU gave LCP 4,589 ms (TTFB 565 ms, render delay 4,024 ms), CLS 0.00, render-blocking Google Fonts (est. 935 ms).

### A.2 Proof that Supabase was disabled

- **Backend.** It ran from a byte-identical copy of the 6 reachable modules in the scratchpad; SHA-256 prefixes were compared, all IDENTICAL. That copy has no `.env`, and a launcher injected only the AI keys. The log line was `scan_cache._supabase_enabled() = False ; local cache file = …scratchpad\backend_run\scan_cache.json`.
- **Frontend.** It ran with a scratchpad Vite config whose `envDir` was an empty directory. The served `import.meta.env` was `{"BASE_URL","DEV","MODE","PROD","SSR"}` only. The console showed "Supabase credentials missing. Cloud sync will be disabled." The network list had **zero** requests to `*.supabase.co`.
- The production site was never loaded.

### A.3 Gemini budget

**5 real scans with the valid key**, all answered by `gemini-2.5-flash` on the first try:
1. medicine (Sinarest), en
2. the same medicine image, te
3. prescription, en
4. lab report, hi
5. blurry photo, te

Every other result view (language switches, races, 1440 px views, edge-case shapes) used either the local medicine cache (free) or an in-browser `fetch` mock that replayed the captured responses. Separately, to exercise the all-providers-failed path, the backend was started with deliberately **invalid** keys. Google rejected those 3 Gemini attempts with `API_KEY_INVALID` (no model call), and NVIDIA answered 410. No subagent made any network or model call (budget 0).

### A.4 Test images

All synthetic and fictional, generated with PIL in the scratchpad:
- a Sinarest strip (composition printed);
- a prescription (Warfarin 5 mg, Ecosprin (Aspirin) 75 mg, Pantoprazole 40 mg, Amlodipine 5 mg; patient "Sample Patient, 67");
- a lab report (Hb 9.4 L, FBS 148 H, HbA1c 7.6 H, …);
- a blurred copy of the strip;
- a 14.5 MB noise PNG, an empty file, a tiny PDF and a text file.

### A.5 Limitations

- Supabase-present behaviour (history and profile sync, cloud cache hits, RLS) was **inferred from code**, by design.
- Device-specific behaviour was not tested on real hardware: iOS Safari, Android in-app browsers, native print dialogs, the real camera capture flow, and whether downloads actually save on mobile.
- Production Vercel limits (body size, duration, URL length) are cited from platform documentation, not measured (NC-04/05/07).
- Lighthouse ran against localhost, not the CDN-served production site.
- Only 5 real model outputs were seen. Model-behaviour findings marked "latent" (BUG-23/24/32/33) come from code paths, not from observed outputs.

### A.6 Screenshots (docs/audit/screenshots/)

- **Home and About:** 01 home 375 en · 02 About 375 en · 05 home 375 te · 21 home 1440 en · 24 home 375 hi
- **Profile:** 03 profile 375 en · 04 profile 375 te · 32 profile at 360×400 (keyboard) clipped
- **History:** 06 history empty · 17 history filled · 18 history item opens a blank screen
- **Errors:** 07 PDF error · 08 huge-file error te · 29 backend-down error te
- **Analysing:** 09 analysing (no spinner)
- **Medicine result:** 10/11/12 medicine result en (top, card, bottom) · 13 after a language switch · 19/20 medicine result te (top, card)
- **Downloads:** 14 print-to-PDF clipped to one page · 15 download menu · 16 "Download as Image" output
- **Prescription and lab results:** 22 prescription 1440 · 23 prescription 375 · 25/26 lab report 375 hi (top, details clipped) · 27 lab report 1440 hi
- **Unknown and fallback:** 28 unknown/fallback 1440 te · 30 blurry-photo result te
- **Navigation:** 31 after "Scan Another Document" (mid-About)

There are 32 screenshots. Raw evidence (captured response JSON, logs, Lighthouse report, mock and check scripts) is in the session scratchpad, not in the repo.
