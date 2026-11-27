# flats-automation — rent reconciliation and tenant-request handling
#### Video Demo: https://youtu.be/Ur0qJ3qL118
#### Description:
Built 5–27 November 2026 alongside weeks 6–9 of CS50x; the git log shows the steps.

Rent reconciliation, monthly owner report and tenant-request handling for a
16-unit residential portfolio in Karlsruhe (two buildings plus 17 garages).
Built and operated by me for my father, the owner. Replaces a paper-and-memory process.

## The problem
28 payers (15 flats, 13 garages), rent arriving on different days into one
Sparkasse account mixed with private and business transfers. Checking who paid
took an afternoon with paper statements. The owner's own sheet had wrong rents for
2 flats and 8 garages, one wrong surname, and no record of *when* people paid.

## What it does

**`rent_check.py` — reconciliation (since 5 Nov 2026)**
- Parses the bank's MT940 export (wrapped lines, `:61:`/`:86:` fields)
- Matches transfers to tenants by **IBAN**, not name (payers include partners,
  relatives and a different surname for one flat)
- Expected amount per tenant with `valid_from`, so rent changes are versioned
- Separates rent from one-off transfers (Heizkosten, Nachzahlungen) by purpose text or amount
- Payments in the last 3 days of a month count for the next month
- Per-tenant `due_day` + 3-day buffer → `days_late`; status ok / LATE / UNDERPAID / OVERPAID / MISSING
- Overpayments carried forward as credit (a tenant who pays two months at once is not "overpaid" then "missing")
- A change of payer account mid-year is one row per period; the latest `valid_from` per flat wins
- Writes one CSV per month and a one-page German owner report
  (`output/Bericht-YYYY-MM.md`: Soll/Ist, Auffälligkeiten, offene Anliegen)

**`classify_emails.py` — tenant requests (since 9 Nov 2026)**
- `inbox`: classifies new tenant emails with Claude Haiku into
  repair / payment / question / other and appends them to a ticket list (deduplicated)
- `close <id>`: marks a ticket done
- `reply <id>`: drafts a reply in the owner's voice with Claude Sonnet (firm, polite,
  cites the contract, never invents deadlines or firms) and saves it to `output/antworten/`
- no argument: runs the eval below


**`build_db.py` + `queries.sql` — SQL layer (since 12 Nov 2026)**
- `build_db.py` rebuilds `data/flats.db` (SQLite) from the CSVs and the bank export:
  tables `tenants`, `transactions`, `tickets`
- `queries.sql` holds the questions the owner asks, as plain SQL:
  rent per tenant per month with status (one query, verified row-for-row against `rent_check.py`),
  lateness history per tenant, open tickets by category
- New questions are a query, not a script: "who has paid late more than once since August?" is five lines

## Files

- **`rent_check.py`** — the core. Loads `data/tenants.csv`, parses the MT940 export, matches transfers to tenants by IBAN, computes status and lateness per tenant per month, carries credit forward, and writes the monthly CSV and German report. Split into functions (`load_tenants`, `parse_mt940`, `classify_transfers`, `check_months`, `write_report`) so each step can be tested on its own.
- **`test_rent_check.py`** — 8 asserts against `classify_transfers` with invented tenants and transfers: rent counted, missing payer, payment day, non-rent transfer separated, amount tolerance, month assignment, negatives ignored. Run before every change to the matching rules.
- **`classify_emails.py`** — tenant-request handling: `inbox` classifies new emails into tickets with Claude Haiku, `close`/`reply` manage them, `reply` drafts an answer in the owner's voice with Claude Sonnet, no argument runs the 30-email eval.
- **`build_db.py`** — rebuilds `data/flats.db` (SQLite: `tenants`, `transactions`, `tickets`) from the CSVs and the bank export, so the same data can be queried in SQL.
- **`queries.sql`** — the owner's questions as plain SQL: rent check for a month as one CTE (verified row-for-row against the Python), lateness history per tenant, open tickets by category.
- **`run.py`** — the one command for the whole month: rebuilds the database, runs the rent check, processes the inbox, converts the newest report to HTML and PDF via headless Chrome. Prints "Fertig in X s" (about 6 s).
- **`run.command`** — a five-line shell wrapper so the owner can double-click `run.py` in Finder; keeps the window open to read the result.
- **`ANLEITUNG.md`** — the owner's five-step guide in German: export MT940 from Sparkasse online banking, save it as `data/umsaetze.txt`, double-click `run.command`, read the PDF, add new tenant emails to `data/inbox.csv`.
- **`SPEC.md`** — the plan for the whole property-operations system: rent reconciliation (done), repair and request tracker, dashboard, and what stays private.
- **`iban_list.py`** — the first script, written before `rent_check.py`: lists which IBANs paid how much. Kept because it is what showed that matching by IBAN rather than by name was the right idea.
- **`data/contracts/README.md`** — the two rental contract templates summarised with clause references, so a tenant letter can cite the right paragraph.
- **`data/emails_labelled.csv`** — 30 synthetic, hand-labelled tenant emails for the eval. The only data file in the repo; real tenant, bank and contract data are gitignored.

## Design choices

- **Match by IBAN, not name.** Payer names include partners, relatives and one different surname; bank text is inconsistent. The IBAN is the one stable identifier. Cost: a change of payer account is a new row in `tenants.csv` with its own `valid_from`.
- **Versioned expectations instead of editing in place.** A rent change is a new row; the latest `valid_from` at or before the month wins. The history of what was expected when is never lost.
- **Credit carry-forward.** Without it a tenant who pays two months at once shows OVERPAID then MISSING — two false alarms. With it, the overpayment sits as credit and is consumed next month.
- **Python first, then the same logic in SQL.** The Python script produced the numbers; `queries.sql` reproduces them. Agreeing row-for-row is the check that both are right, and new questions become a query instead of a script.
- **Tests on invented data.** Real tenants are private, so the test file uses made-up IBANs and amounts. The tests exist because a refactor into functions once broke the parser silently.
- **A labelled set for the classifier, an owner review loop for the drafter.** Classification has a right answer, so 30 labelled emails and a score. Free-text replies don't, so the owner reads the drafts and his corrections become persona rules.
- **Nothing is sent automatically.** Every draft is a file for the owner to approve. The system prepares; the owner decides.

## Results
- Sep–Oct 2026: 28/28 payers matched. 9 anomalies flagged on the first run; after
  encoding three rules, 1 known credit remained. Two garages found not paying for 3 months.
- Reconciling a month: **3 minutes instead of 2 afternoons** (owner's words).
- Lateness data contradicted the owner's impression: 26 of 28 pay on time; two don't.
- By 13 Nov the bank data had corrected the owner's sheet six times (two rents, eight garage amounts, two garage numbers, two names, one payer account). The monthly report now lists four real items and no sheet errors.
- The SQL lateness query found a third sheet error: a garage tenant recorded as "never pays" pays two months at a time, for a different garage number than the sheet says.

## The owner review
The owner read the first three reply drafts and said what he would change. His words became
persona rules (no firm or deadline named, "I'll look at it and then decide", two to five
sentences, payment reservations not commented on). Round two: all three approved.
That loop, draft → real user → rules → redraft, is the eval for the drafter; accuracy on a
labelled set doesn't apply to free text.

## The eval, and what it taught me
`data/emails_labelled.csv`: 30 hand-labelled German/English tenant emails, including
mixed-topic, angry and ambiguous ones.

| step | change | score |
|---|---|---|
| v1 | 20 easy emails, 3-line prompt | 19/20 |
| v1 | +10 hard emails | 27/30 |
| v2 | category definitions in prompt | 27/30 — fixed 2, **broke 2** |
| v2.1 | removed an over-specific rule, fixed 2 wrong labels | 30/30 |
| model | Haiku 4.5 → 5.5 | 22/30 — all misses were *empty* answers |
| fix | token budget for thinking, log unexpected output | 30/30 |

Lessons: a prompt change can trade failures for failures at the same score, so
keep the whole set. Misses split into label errors and prompt errors; fix each
where it lives. A silent fallback turned a bug into a "model got worse" story.
Runs aren't deterministic; a score is a snapshot.

## Next
- Treppenhausreinigung case: contract review for 10 flats, templated letters
- Scheduled monthly run, WhatsApp delivery of the report
- Dashboard across all units, Mietspiegel gap per flat

## Run
    python3 rent_check.py
    python3 classify_emails.py            # eval
    python3 classify_emails.py inbox      # new emails → tickets
    python3 classify_emails.py reply 4    # draft a reply

Needs `ANTHROPIC_API_KEY` in `.env`. Real tenant and bank data are gitignored;
`data/emails_labelled.csv` is synthetic.
