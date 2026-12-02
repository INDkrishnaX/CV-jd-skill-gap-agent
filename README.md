# CV-to-JD Skill Gap Agent

A small Python tool that compares a **job description (JD)** with a **CV** and returns:

- a weighted **match score**
- the **matched** and **missing** skills
- a day-by-day **study plan** with a free learning link and a practice task for each gap

It works offline with keyword matching, and can optionally call an LLM through a REST API to find extra skills the keyword list does not know. If the API fails, it falls back to keyword matching automatically.

<!-- Add a screenshot here: ![App screenshot](docs/screenshot.png) -->

## How it works

1. `matcher.py` finds known skills in text using whole-word regular expressions (so `Java` does not match `JavaScript`). Sentences containing words like "preferably" mark a skill as *preferred* (half weight).
2. `llm_client.py` (optional) sends the JD to an OpenAI-compatible `/chat/completions` REST endpoint and asks for a JSON list of skills.
3. `analyzer.py` merges both lists, compares them with the skills found in the CV, and calculates
   `score = weighted matched skills / weighted required skills x 100`.
4. Missing skills are sorted (required first, then priority, then shortest) into a study plan.
5. `app.py` shows everything in a Streamlit web page; `cli.py` does the same in the terminal.

## Setup

```bash
python -m venv venv
venv\Scripts\activate          # Windows (macOS/Linux: source venv/bin/activate)
pip install -r requirements.txt
copy .env.example .env         # optional: add your API key inside .env
streamlit run app.py
```

Terminal version:

```bash
python cli.py --jd sample_data/ibm_ase_jd.txt --cv sample_data/cv_sample.txt
```

## Run the tests

```bash
python -m pytest
```

## Measure accuracy

Put real JDs in `eval_data/` with a matching `name.expected.txt` (skills you expect, one per line), then run `python evaluate.py` (add `--ai` for AI mode). It prints precision and recall.

## Limitations (honest)

- Keyword matching only knows the skills listed in `skills_db.py`; add more by editing that file.
- It checks that a skill is *mentioned* on the CV, not how well you know it.
- The match score is a guide, not a prediction of any company's real screening result.
- PDF text extraction can fail on scanned or image-only CVs.

## Project structure

```
app.py          Streamlit web app
cli.py          terminal version
analyzer.py     scoring, gaps, study plan, report
matcher.py      keyword matching rules
skills_db.py    skills, aliases, learning resources
llm_client.py   REST call to the LLM + safe parsing
cv_parser.py    PDF/TXT reading and CV cleaning
evaluate.py     precision/recall measurement
tests/          automated tests
```
