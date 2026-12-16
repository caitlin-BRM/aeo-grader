---
name: "aeo-grader"
description: "Grade a brand's answer engine visibility (AEO) on AEO Grader's five dimensions and 100-point scale, from measured engine readings only, and produce a client scorecard."
---

# AEO Grader (Black Raven Media)

Scores how AI answer engines describe a brand, on the same scales as HubSpot's AEO Grader: Brand recognition /20, Market score /10, Presence quality /20, Brand sentiment /40, Share of voice /10, Overall /100. Every engine score comes from answers actually collected. An engine that was not run is shown as "not run", never estimated.

Follow the agency OS output rules: Australian English, no em dashes, lead with the number, file names `YYYY-MM-DD_client_deliverable_v01.ext`.

## Engines

Run these engines, each separately:

- **Claude (web search)**: always available.
- **ChatGPT**: needs a browser (Claude in Chrome or the desktop app) or answers the person pastes or uploads.
- **Google AI Mode**: needs a browser, or pasted answers.
- **Google AI Overviews**: needs a browser, or pasted answers.
- **Live web search (proxy)**: always available. A baseline for plain search results, never presented as an AI engine reading.

Gemini and Perplexity are not part of this grader. Do not run them, and do not list them in the report, unless the person asks for them by name.

## Signed out, no memory (all engines)

Every reading must be what a new, anonymous user would see: signed out or guest, no account memory, no chat history, no personalisation.

- **Before any browser run, check the sign-in state.** Take a screenshot of the engine's page and look for an account avatar, a name, a workspace name or a "personalised" greeting. If an engine shows a signed-in account (other than the ChatGPT personal-account exception below), stop before running prompts and ask the person to sign out of that engine or open a Chrome profile with no accounts and the Claude extension on. Never sign the person in or out yourself, and never change account settings.
- **ChatGPT:** use chatgpt.com signed out where it works, with a new chat for every prompt. A personal ChatGPT account is also allowed, but only when all of these hold: the person confirms memory is turned off in its settings; every prompt runs in its own Temporary chat (https://chatgpt.com/?temporary-chat=true); and the account is personal, never a business, team or workspace account. If a business, team or workspace account is active, stop and ask. Label a personal-account reading "ChatGPT (personal account, memory off, temporary chats)" in the log and the report.
- **Google AI Mode and AI Overviews:** use Google signed out. Never click "Try without personalization" as a substitute for being signed out. Open a fresh AI Mode thread for every prompt.
- **Claude (web search):** a fresh subagent with only web search and web fetch, no memory, no files and no earlier answers.
- **Cookies and pop-ups:** decline non-essential cookies, dismiss sign-in nudges and "connect apps" prompts with the option that keeps the session anonymous. Never click buttons that act for the user (book, check availability, send).
- **Location:** signed out, Google and ChatGPT may still guess the city from the network. Log any answer that names the person's location, and note in the report where the run was done from.
- Record the sign-in check in the log notes for each engine (for example "Signed out confirmed, no avatar" or "Personal account, memory off confirmed by user, temporary chats"). If a run had to be done signed in any other way, label that engine "signed in" in every output.

## Inputs (ask in one message if missing)

- Brand name and website
- Category and market (for example "container deposit refunds, Australia")
- 3 to 6 competitors
- Which of the engines above to run (default: all of them where a browser is connected)

## Step 1: Build the prompt set (30 prompts)

Write 10 of each, in natural buyer language, never keyword-stuffed:

- **Brand (10):** is it good, reviews, how it works, problems, reliability, pricing or refunds, key features, B2B or partner questions, recent changes.
- **Category (10):** "best", "where to", "near me" by city or state, "who provides", app or tool questions, use cases.
- **Scenario (10):** brand vs each competitor, option A vs option B, a specific situation ("I have 500 cans in Brisbane"), business buyer situations.

Save the set as `YYYY-MM-DD_client_aeo-prompt-set_v01.csv` and reuse the same set for every re-test so scores are comparable.

## Step 2: Collect readings

Run each engine separately. Never let one engine's answers, or anything found during the job, leak into another. Apply "Signed out, no memory" to every engine.

**A. Claude (web search).** Start a fresh subagent with web search and web fetch only. Give it only the 30 questions, framed as an assistant with web search answering Australian users. Do not say which brand is being graded. Tell it to search for every prompt and answer each one independently, the way Claude with search turned on would. Ask for JSON per prompt: answer (3 to 6 sentences), brands named in order of first mention, and the URLs it would cite. Only run a from-memory Claude reading (fresh subagent, no tools) if the person asks for it, and label it "Claude (memory)".

**B. Live web search (proxy).** Run each prompt through web search. Log result count, how many results name the brand, the rank of the first one, whether the brand's own site appears, and the top cited domains. Label this reading as a proxy in every output.

**C. ChatGPT.** Signed out, or a personal account with memory off and a Temporary chat for every prompt (see above). Paste the prompt exactly, and copy the full answer and its cited links.

**D. Google AI Mode.** Signed out on google.com.au (or google.com if it redirects), open AI Mode in a fresh thread for every prompt, paste the prompt exactly, wait for the answer to finish, and copy the full answer and its cited links. If Google shows a CAPTCHA or blocks the run, stop and report it; never try to get around it.

**E. Google AI Overviews.** Signed out, run each prompt as a normal Google search and record whether an AI Overview appears. If it does, expand it fully and copy the answer and its cited links. If none appears, log `overview_shown = no` and leave the answer blank. Same rules as AI Mode on CAPTCHAs.

Use Claude in Chrome sub-agents for C, D and E, each in its own new tab, and close the tab when done.

**F. Site audit (optional, recommended).** If the aeotester audit skill is available, run it on the live site and report it alongside the grade (it does not feed the 100-point score).

### Log format (one row per engine per prompt)

engine, prompt_no, prompt_type, prompt, answer_summary, brand_mentioned (yes/no), brand_rank (position among brands named, blank if absent), sentiment (positive, neutral, mixed, negative), owned_site_cited (yes/no), brands_named, cited_sources, accuracy (brand prompts only: 0, 1 or 2), classification (visible, underranked, misrepresented, invisible), overview_shown (AI Overviews only: yes/no), notes (sign-in check, location tailoring, anything odd).

Count wineries, venues or businesses as brands. Leave review sites, directories, tourism bodies and social platforms (Tripadvisor, Vivino, Visit NSW, Reddit and similar) out of brands_named.

Accuracy: 2 = correct and current, 1 = known but thin, dated or partly wrong, 0 = unknown or wrong. Classification: visible = named early and accurately; underranked = named behind competitors, or known but thin; misrepresented = named with wrong or outdated facts or negative framing; invisible = not named or not known.

## Step 3: Score each engine (rubric)

- **Brand recognition /20** = sum of accuracy scores across the 10 brand prompts.
- **Market score /10** = the brand's rank by number of category and scenario answers naming it, among all brands named: 1st = 10, 2nd = 8, 3rd = 6, 4th = 4, 5th or lower = 2, never named = 0. Count a brand family once per answer (for example TOMRA, myTOMRA and TOMRA Cleanaway).
- **Presence quality /20** = (average position points across every answer naming the brand ÷ 2 × 14) + (share of those answers citing the brand's own site × 6). Position points: rank 1 to 2 = 2, rank 3 to 5 = 1, rank 6 or lower = 0.5. For live search, use result rank: top 3 = 2, 4 to 10 = 1, below 10 = 0.5.
- **Brand sentiment /40** = average sentiment across answers naming the brand × 40, where positive = 1, neutral = 0.6, mixed = 0.4, negative = 0. Flag low confidence if fewer than 5 answers name the brand.
- **Share of voice /10** = (brand-family mentions ÷ all brand mentions across category and scenario answers, as a percentage) ÷ 6, capped at 10.
- **Overall /100** = sum of the five, rounded.

**AI Overviews coverage.** Score AI Overviews only on prompts where an overview appeared. Brand recognition = sum of accuracy on brand prompts with an overview × (10 ÷ number of those prompts). Market score and share of voice use only category and scenario prompts with an overview. Report the overview rate (for example "AI Overview shown on 18 of 30 prompts") next to the score, and flag low confidence if fewer than 5 brand prompts or fewer than 10 category and scenario prompts showed one.

Verdict: 70 or more = Strong AEO presence; 50 to 69 = On the right track, room to optimise; under 50 = Significant room to grow.

Show the working for each number in the log or a calculation table so anyone can check it.

## Step 4: Report

Produce a scorecard in the AEO Grader layout: headline with the overall score per engine; score cards with the five sub-scores; brand recognition, share of voice, sentiment and source tables; key strengths and growth areas; the five biggest content gaps from the invisible and misrepresented prompts; a prioritised fix list (impact, time, metric it moves); recommendations. Badge every number as Measured or Proxy, and state how each engine was run (signed out, or personal account with memory off and temporary chats). List engines from the Engines list that were not run as "not run". Leave Gemini and Perplexity out of the report entirely.

**Always format the final report as a printable A4 document, styled to match our earlier Data scorecards.**

- Look: warm off-white on screen (#faf9f5) and white when printed, white rounded panels (8px corners, 1px #e3dfd3 border), serif for the title, section headings and big scores (Anthropic Serif, falling back to Tiempos or Georgia), sans for body text (Anthropic Sans, falling back to Inter or Helvetica).
- Colour each overall score and verdict by band: green #2f7d4f for 70 or more, amber #b26b12 for 50 to 69, red #bf4d43 under 50. Badge Measured readings in a green pill and Proxy readings in a dashed grey pill.
- Score cards show each of the five sub-scores as a horizontal bar (orange #d97757) next to its value. Include a share-of-voice bar chart of the brands named most (other brands blue #6a9bcc, the client's brand orange).
- In the question-by-question grid, colour visible cells green, underranked amber, misrepresented red and invisible grey, keeping the V, U, M and dash letters so it still reads in black and white.

- Portrait A4 pages (210 × 297 mm) with 15 to 20 mm margins. In HTML, set `@page { size: A4 portrait; margin: 15mm; }` and print styles so it prints and saves to PDF cleanly from the browser.
- Page 1 is the summary: brand, date, how each engine was run, the overall score per engine and the verdict.
- Start each major section on a new page (score cards, tables, gaps and fixes, recommendations, method). Never split a score card, chart or table row across pages; repeat table headers on each page.
- Fit content to the page width: no horizontal scrolling, no interactive-only content (hover, tabs, filters). Everything must be visible on paper.
- Use colours and badge styles that stay readable when printed, including in black and white. Use body text no smaller than 10 pt.
- Put the client name, report title and page number in the footer of every page.
- Before delivering, check the print layout by rendering the pages to PDF and looking at them, and fix any overflow or bad breaks.

Also deliver: the prompt set, the full log as CSV, and the score table as CSV.

## Rules

- Never estimate an engine that was not run, and never present a proxy as a real engine reading.
- Never claim the result is HubSpot AEO Grader output. Say it uses the same scales.
- Never sign the person in or out of any account or change account settings; ask them to.
- Keep the prompt set fixed between runs; note any change.
- Re-test after 30 days and compare dimension by dimension.

## Calibration example (myTOMRA, 12 November 2026)

Claude memory (older method, before Claude ran with web search): 71 (recognition 16, market 10, presence 14.7, sentiment 27.2, share of voice 3.0). Live search: 56 (12, 6, 12.2, 23.0, 2.3). ChatGPT not run.