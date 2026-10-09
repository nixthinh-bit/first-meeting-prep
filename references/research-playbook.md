# Research playbook, where to look, what to search, what to distrust

## Source hierarchy

Work down this list. A fact from tier 1 beats a contradicting fact from tier 3, and when tiers
conflict, say so in the report rather than picking silently.

| Tier | Sources | Use for |
|---|---|---|
| 1, Primary | Investor relations pages, annual / integrated reports, exchange filings (SEC EDGAR, HKEX, SGX, local exchanges), earnings releases, official newsroom | Revenue, headcount, segments, strategy in the company's own words |
| 2, Credible press | Reuters, Bloomberg, Nikkei, FT, established national business press | Developments, deals, leadership changes, context |
| 3, Directional | Industry journals, conference talks, CEO/CIO interviews, analyst notes | Trends, stated priorities, management philosophy |
| 4, Signals only | Job postings, vendor case studies, engineering blogs, LinkedIn | Digital/AI initiatives in flight, label as **signal**, never as fact |

Private companies often have no tier 1. That is a finding: "Private, no public filings found -
revenue not disclosed."

## Search patterns

Batch these in parallel; add the country/language of the market for local entities.

**Fundamentals**
- `"<company>" annual report 2025` · `"<company>" investor relations`
- `"<company>" revenue 2025` · `"<company>" full name legal entity`
- `"<company>" headquarters employees number of stores`

**Developments (last 12–18 months)**
- `"<company>" news 2026` · `"<company>" acquisition OR restructuring OR expansion`
- `"<company>" appoints OR names new CEO OR CIO`

**Industry**
- `<industry> <country> market trends 2026` · `"<company>" competitors market share`

**Management**
- `"<company>" leadership team executives` · `"<CEO name>" interview strategy`

**Digital and AI signals**
- `"<company>" digital transformation` · `"<company>" CIO OR CDO interview`
- `"<company>" ERP OR SAP OR cloud migration case study`
- `"<company>" jobs data engineer OR "digital workplace"` (signal tier)

**Pain points for value mapping**
- `"<company>" supply chain challenges` · `"<company>" workforce OR frontline staff turnover`
- `"<company>" compliance OR audit OR safety report`

## Traps, each of these has sunk a client brief

- **Market cap ≠ revenue.** Neither is valuation, funding raised, or GMV. State which metric it is.
- **Group ≠ subsidiary.** "Company X Vietnam" may be 1% of the group. Never attribute group revenue
  to the local entity the meeting is actually about.
- **Fiscal year ≠ calendar year.** Label the period ("FY2025, ended 31 Mar 2025").
- **Press release ≠ result.** "Plans to open 200 stores" is an intention. Report it as one.
- **Stale leadership pages.** Cross-check an executive name against a dated news item before putting
  them in the table.
- **Currency.** Always carry the unit. VND/USD/CNY mix-ups turn a report into a liability.
- **Name collisions.** Common company names hit the wrong entity, verify HQ and industry match
  before trusting a page.
- **Aggregator pages** (company-profile sites, "top 10" listicles) recycle unsourced numbers. Trace
  back to the primary, or drop the number.
- **Your own memory.** A fact you did not retrieve in this run is not a source. If it did not come
  from a URL in the ledger this session, it does not go in the report.

## Source ledger discipline

Keep the ledger in a scratch file from the first search, one line per source:

```
S1 | https://…/ar2025.pdf | Annual Report FY2025 | tier1 IR   | 2026-07-22
S2 | https://…/reuters    | Q2 results          | tier2 press | 2026-07-22
S9 | crm://note/1042         | Account plan 2026   | INTERNAL    | 2026-07-22
```

Rules:
- Attach the `S#` at the moment you read the fact, not while writing the report.
- Mark internal sources (CRM notes, prior decks, shared docs) `INTERNAL` and keep them visually separate in the Sources table.
  Never copy confidential internal detail into a Doc that will be shared beyond the account team.
- Record the retrieval date, it is what makes the report auditable three months later.

## Stopping rule

Stop when new searches return facts you already have, or when you hit the source cap for the chosen
depth (quick brief ≈ 6–10, full report ≈ 15–25). Coverage gaps that remain get reported as gaps -
more searching rarely fixes a genuinely undisclosed number.
