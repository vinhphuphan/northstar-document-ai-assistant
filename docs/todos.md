# MVP checklist

This project is also a learning project. Build one small, working piece at a time. First make the simplest version work locally, then connect it to the next piece. Do not start optional improvements until the MVP works end-to-end.

## What counts as the MVP

- [ ] A user can sign in, ask a question in Vietnamese about the report collection, and see an answer with the source report, page, and supporting passage.
- [ ] The assistant says when the reports do not contain enough evidence instead of guessing.
- [ ] The user can see their previous conversations.
- [ ] The initial collection stays limited to FPT, VCB, MWG, and VIC, years 2021–2025, using the available BCTN and consolidated BCTC reports.
- [ ] The app does not show real-time prices or give personalized investment advice.
- [ ] Keep the existing stack: FastAPI, React/Vite, Supabase, Gemini, and Railway.

**Build rule:** finish and check the current step before moving on. If a step feels too large, split it into smaller tasks; do not add another library or service just to avoid learning a small piece.

## 1. Get the existing project running

- [ ] Read the root, backend, and frontend `AGENTS.md` instructions before changing code.
- [ ] Set up the backend using the documented `uv` workflow; run the existing health endpoint and tests.
- [ ] Set up the frontend with pnpm and confirm the starter app runs.
- [ ] Create local environment files from the examples; keep real credentials out of git and out of frontend variables unless they are explicitly public.
- [ ] Write down the exact commands to run the backend, frontend, and tests locally.

**Done when:** both services run locally and the backend health endpoint responds successfully.

## 2. Learn how one report becomes text

- [ ] Pick one report, for example FPT's 2024 annual report, and use the existing PDF extraction script to inspect it.
- [ ] Check a few extracted pages against the PDF, including one page with a table.
- [ ] Keep each page's extracted text associated with its PDF page number.
- [ ] Note extraction problems; use OCR only for pages where normal text extraction is insufficient.
- [ ] Make the script accept a file path instead of relying on one hard-coded report.

**Done when:** one report can be extracted from the command line and its text can be matched back to the correct PDF pages.

## 3. Save and retrieve passages

- [ ] Create the minimum Supabase schema needed for source documents and page-aware text chunks.
- [ ] Add the schema through an Alembic migration and confirm it can be applied locally/development.
- [ ] Split the sample report text into small chunks without losing its document and page information.
- [ ] Generate Gemini embeddings for those chunks and save them in Supabase `pgvector`.
- [ ] Add a simple ingestion command that can be run again without creating duplicate copies of the same report/chunks.
- [ ] Search by meaning with vector similarity and return a small number of matching chunks with their source metadata.

**Done when:** a test question can retrieve a relevant passage from the sample report and show its correct report/page information.

## 4. Answer one question with evidence

- [ ] Add a simple FastAPI endpoint that accepts a question and retrieves matching passages.
- [ ] Send the question and retrieved passages to Gemini; tell it to answer only from those passages.
- [ ] Return the answer, source passage, report, and page as structured JSON.
- [ ] If retrieval returns no useful evidence, return a clear "not enough information in the documents" response.
- [ ] Only accept citations that refer to passages retrieved for this question.
- [ ] Test one answerable question and one question that is not answered in the report.

**Done when:** the API returns a grounded answer with a verifiable citation, or clearly refuses when evidence is missing.

## 5. Show the basic chat in the browser

- [ ] Add a simple page with a question box, send button, answer area, and source passage display.
- [ ] Connect it to the FastAPI endpoint using the shared frontend API client.
- [ ] Show a loading state and a clear message if the request fails.
- [ ] Manually try one supported question and one unsupported question in the browser.

**Done when:** a user can ask a question in the browser and inspect where the answer came from.

## 6. Grow from one report to the full collection

- [ ] Check `data/manifest.json` and confirm each expected report has a local PDF.
- [ ] Run extraction and ingestion for the rest of the 40 reports; show which files succeeded or failed.
- [ ] Keep ticker, year, report type, and page on every stored passage.
- [ ] Add simple filters for ticker and year so results from different companies/periods are not mixed accidentally.
- [ ] Try the example questions in `docs/brief.md`; fix clear extraction or retrieval mistakes before adding more features.

**Done when:** questions about all four companies and available years retrieve passages from the correct reports.

## 7. Add sign-in and conversation history

- [ ] Enable email sign-in in Supabase and connect the frontend Supabase client.
- [ ] Send the signed-in user's access token with requests to FastAPI.
- [ ] Verify the token in FastAPI before accessing chat data or calling Gemini.
- [ ] Save each user's conversation and messages in Supabase.
- [ ] Check that a user can only read their own conversations.
- [ ] Show the user's previous conversations and let them reopen one.

**Done when:** a signed-in user can ask a question, leave the page, return, and see their own conversation without accessing another user's data.

## 8. Add only the required analysis and retrieval improvements

- [ ] Add full-text search alongside vector search, then combine the ranked results using the planned Reciprocal Rank Fusion approach.
- [ ] Choose one useful financial calculation for the MVP (for example, year-over-year revenue growth) and define its inputs and formula.
- [ ] Keep that calculation in ordinary backend code, not in the language model; show its source figures and citations.
- [ ] If the source figures cannot be verified or are missing, explain that the calculation cannot be made.
- [ ] Try the calculation and a few normal questions end-to-end; correct issues before considering more metrics.

**Done when:** hybrid search improves relevant results, and the chosen calculation is reproducible and traceable to report pages.

## 9. Finish and deploy the MVP

- [ ] Run backend tests and frontend type-check/lint commands documented in the project.
- [ ] Manually verify sign-in, asking a question, citations, insufficient-evidence behavior, and conversation history.
- [ ] Add the minimum Railway configuration needed to run the frontend and backend.
- [ ] Configure production credentials in Railway/Supabase settings, not in source files or the frontend bundle.
- [ ] Deploy and repeat the basic user flow against the deployed services.
- [ ] Update the README with the setup, ingestion, run, and deployment commands that actually work.

**MVP complete when:** the deployed app supports the "What counts as the MVP" checklist above, and users can verify answers in the original reports.

## Later, after the MVP works

- [ ] Add more financial metrics and multi-company comparisons.
- [ ] Add CANSLIM evidence summaries without presenting them as investment recommendations.
- [ ] Improve extraction of complex tables and scanned reports.
- [ ] Improve retrieval using evaluation examples and measured results.
- [ ] Add streaming responses, richer chat UI, and other polish.
- [ ] Add production monitoring, backups, and operational procedures as usage grows.
