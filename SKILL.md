---
name: first-meeting-prep
description: Pre-meeting research for a seller's first meeting with a new prospect, for any product. From a company name (and the attendees, if known) it runs an evidence-first web pass and writes a one to two page brief that can be read in five minutes before the call. The brief covers the 60-second read, why the prospect would take the meeting now, who is in the room, three conversation openers, ordered discovery questions, where the seller's product may fit, what not to say, and the one next step to leave with. Reads the seller's own product-profile.md so fit and qualification are written in the seller's terms. Works without a profile too (research only). Refuses to guess: unverified facts are "Not found in retrieved sources", inferences are marked H with the question that tests them. Shows a draft for approval before delivering anywhere. English by default.
---

# First-Meeting Prep

A brief a seller can read in five minutes before walking into a first meeting. It is built from
retrieved evidence, it says plainly what is unknown, and it ends with questions to ask rather than
claims to make.

> **Evidence rule.** Every number, date, name or strategic claim carries a source tag `[S#]`
> retrieved in this run. If it cannot be verified, write **"Not found in retrieved sources."** If it is
> an inference, mark it **H** (hypothesis) and pair it with the question that would test it. Do not
> fill a gap from memory, from an industry average, or from a plausible guess.

`SKILL_DIR` is the folder that contains this file.

## Design principles
1. **One meeting, not an archive.** Two pages at most. If a line does not change what the seller says
   or asks in the room, cut it.
2. **People before company.** First meetings are won by understanding the attendees' roles and
   incentives. Company financials appear only as the reason the meeting matters now.
3. **Questions beat claims.** The discovery questions are the core output. Product claims are few and
   always tied to evidenced pain.
4. **A gap is a finding.** "No technology decision-maker identified" is an action item.
5. **Recent over historical.** Weight the last 6 to 12 months. Stamp the brief with today's date.
6. **The product is an input, not a constant.** Nothing in this skill assumes what is being sold.

## Language
Write the brief in English unless the user asks for another language. Reply to the user in the
language they write in.

## Workflow

### Step 0. Load the product profile
Look for `product-profile.md` in the current working directory, then in `SKILL_DIR`.
- **Found:** read it fully. It defines what the seller sells, the pains it addresses, the claims the
  seller may make, the limits of the product, the competitors to watch for, and what a qualified
  prospect looks like. See `product-profile.example.md` for the format.
- **Not found:** tell the user once, then ask whether to (a) run in **research-only mode** (sections 6
  and the qualification questions are skipped or kept generic), or (b) pause so they can copy
  `product-profile.example.md` to `product-profile.md` and fill it in. Default to (a) if they just
  want to proceed.

Never invent product capabilities. If the profile does not claim it, the brief does not claim it.

### Step 1. Scope (one message, only what is missing)
- **Company:** exact legal entity, parent versus local subsidiary versus brand, and the country.
- **Meeting:** date, length, format; who attends from the customer (names, titles) and from our side;
  how the meeting came about (inbound, referral, event, outbound).
- **Goal** in the seller's own words (examples: qualify needs, get a discovery follow-up, agree a pilot).
- **Material already in hand:** notes, a deck, an email thread. Read these first and cite them.
- **Depth:** quick (6 to 10 sources, default) or full (15 to 20).

### Step 2. Check existing relationship and internal knowledge
Ask whether the company is already a customer, partner or past lead, and whether the user has CRM
notes or prior documents to read. This is the costliest thing to get wrong: a cold pitch into an
existing account loses the room. If the user has a delivery adapter with search (see `adapters/`),
use it to look for prior notes. If nothing was checked, the brief says "Relationship status: not
checked." Internal material is cited as `INTERNAL` and kept out of anything shared beyond the account team.

### Step 3. Research (batch searches in parallel)
Follow `references/research-playbook.md` for source tiers, query patterns and traps (market cap is not
revenue, a group is not its subsidiary, a press release is not a result). For a first meeting, in
this order:
1. **Last 6 to 12 months:** leadership changes, expansion, restructuring, funding, regulation,
   system programmes, results.
2. **Attendees:** role, tenure, previous employers, public talks or interviews, stated priorities.
   Professional, public information only. Nothing about private life.
3. **Operational scale and signals:** sites, headcount, geography, job postings that name systems,
   vendor case studies, tools or competitors already present. Label these **signal**, not fact.
4. **Industry pressure** in one or two lines, enough to speak their language.
Keep a source ledger from the first search: `S# | url | title | tier | retrieved date`. Stop when new
searches return facts you already have.

### Step 4. Compose with `references/brief-template.md`
- Empty cell: "Not found in retrieved sources."
- Separate fact from **H**. Flag conflicts between sources and say which one you treated as current.
- Product fit (section 6) follows `references/product-fit.md` and uses only the profile.

### Step 5. Self-check
- [ ] Fits two pages and the 60-second read stands alone.
- [ ] Every number, name and date has an `[S#]` in the ledger; no unused sources.
- [ ] Every **H** has a test question; every attendee has facts or an explicit gap.
- [ ] Relationship status is stated: found, not found, or not checked.
- [ ] Every product claim traces to the profile and to an evidenced pain.
- [ ] Meeting goal and one concrete next step are written down.

### Step 6. Approval gate
Show the brief in chat with a coverage note: number of sources, date range, thin sections. Ask for
edits or approval. Do not deliver anywhere before approval.

### Step 7. Deliver
Default: save the approved brief as `briefs/<company>-<YYYY-MM-DD>.md`. If the user runs a delivery
adapter, follow it (`adapters/`). Close with the file location, the three points that matter most
for the meeting, the biggest evidence gap, and an offer to go deeper on one attendee or section.

## Guardrails
- Never invent a number, name or date. Never present market cap or funding as revenue.
- Never deliver, send or publish before explicit approval.
- Research older than a quarter is re-run, not reused. Remind the seller not to quote figures back
  to a customer who knows their own numbers better.
- Keep internal material out of any document that leaves the account team.
- Do not collect personal information beyond professional, public background.
