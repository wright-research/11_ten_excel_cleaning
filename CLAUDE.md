# CLAUDE.md

## What this is
A Streamlit app ("11 Ten Leadership Cleaning App") for drag-and-drop cleaning of SurveyMonkey
Excel reporting templates. Users upload one or more `.xlsx` files and download cleaned,
categorized and summarized workbooks.

**This repo is public.** Never commit survey files, respondent data, names or credentials.

## Layout
- `main.py` — the whole app (UI, custom CSS, processing)
- `requirements.txt` — streamlit, pandas, openpyxl (pinned)
- `.streamlit/config.toml` — theme
- `.github/workflows/caffeine.yml` — commits `Assets/timestamp.txt` three times a day

## How processing works
- Only `.xlsx` is accepted. A file whose cell D23 is filled is rejected as already processed.
- Question rows are read from row 24 down; headers are on row 23.
- The template type is detected from the data: 38 questions = Review (peer), 47 = No Leader,
  first question starting "Q7" = Leader, 80 = Team. Anything else is an error.
- Questions are mapped to categories (THRIVE / Just Leader and their sub-categories) by
  position, so a changed question count or order needs code changes.
- Uploading both a Leader and a Team file also produces a comparison workbook in the zip.

## Working notes
- The timestamp workflow pushes to `main` daily, so **`git pull` before any work or push**.
- Run locally: `streamlit run main.py` (use the conda `research` env, never base Python).
