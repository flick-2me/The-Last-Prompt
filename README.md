# <Squad Name>: Annual Report Comparator for Indian IT Companies

HCLTech AI Hackathon, NIT Kurukshetra, 30 Nov 2026
**Use Case 2: IT Companies in India**

## The challenge

We compare the annual reports of three NSE-listed IT services companies. Every statement must trace back to a page of a report.

- **R1: Comparison chart.** Compare the three companies on one metric taken from the reports (e.g. revenue, operating margin, headcount, attrition, revenue by geography or vertical). Each value shows the report page it came from. Units and fiscal years match, or the chart states the mismatch.
- **R2: Grounded Q&A.** A question box returns an answer with citations (company, report, page). If the reports don't answer the question, it replies **"Not found in the reports"** and does not guess.

Out of scope: share-price prediction, investment advice, and any data from news, broker notes or websites outside the reports.

## Team

| Member | GitHub | Role | Owns |
|---|---|---|---|
| Vinay Kharb | @<handle> | Data & metrics lead | Source PDFs, source register, `data/metrics.json` (verified chart values), REPORT.md |
| Jatin | @<handle> | Ingestion & retrieval | `src/ingest.py`, `src/retrieve.py`, the search index |
| Shubhum | @<handle> | LLM & guardrails | `src/qa.py`, `src/prompts.py`, `src/guardrails.py`, refusal logic |
| Sahil | @<handle> | UI, tests & docs | `app.py` (Streamlit), `tests/`, README, demo script |

Everyone commits from their own GitHub account.

## Source register

| Company | NSE symbol | Report title | Fiscal year | URL | Downloaded on |
|---|---|---|---|---|---|
| Wipro Ltd | WIPRO | <Title as printed on cover> | FY2025-26 | <URL> | 2026-11-30 |
| Tech Mahindra Ltd | TECHM | <Title as printed on cover> | FY2025-26 | <URL> | 2026-11-30 |
| HCL Technologies Ltd | HCLTECH | <Title as printed on cover> | FY2025-26 | <URL> | 2026-11-30 |

All three companies end their fiscal year on 31 March. We use the latest full annual report for each (assumed FY2025-26; confirm from the cover). For Wipro, use the Ind AS annual report filed in India, not the US Form 20-F (IFRS), so all three use the same accounting basis.

Checks for each PDF before we rely on it: full annual report (not a summary), machine-readable text (not a scan), same fiscal year and Ind AS basis as the other two.

## Approach

_TBD. Short summary of extraction → retrieval → answering, and how the chart gets its values. Details in [REPORT.md](REPORT.md)._

## Run steps

```bash
# TBD
cp .env.example .env   # then add your own keys locally; never commit .env
```

## Demo

**Chart (R1):** _TBD: the metric we chose and the page each value came from._

**Questions (R2):**

| # | Question | Expected | Result |
|---|---|---|---|
| 1 | _<answerable>_ | Answer + citation | |
| 2 | _<answerable>_ | Answer + citation | |
| 3 | _<answerable>_ | Answer + citation | |
| 4 | _<unanswerable>_ | "Not found in the reports" | |
| 5 | _<unanswerable>_ | "Not found in the reports" | |

## Iteration log

| Iteration | Working increment | Commit |
|---|---|---|
| 1 | | |
| 2 | | |
| 3 | | |

## Failed attempts

We log every failed attempt as it happens: what we tried, why it failed, and what we did instead.

| Time | What we tried | Why it failed | What we did instead |
|---|---|---|---|
| | | | |

## Known limitations

_TBD_

## Team contributions

Three sentences per member on what they built.

- **Vinay Kharb:** _TBD_
- **Jatin:** _TBD_
- **Shubhum:** _TBD_
- **Sahil:** _TBD_

## AI-assistant use

_TBD: which assistants we used, what for, and how we checked their output._

## Credits

_TBD: open-source libraries and any prior work we referred to._
