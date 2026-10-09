# first-meeting-prep

**English** | [Tiếng Việt](README.vi.md)

A Claude Code skill that prepares a seller for a first meeting with a new prospect.

## Demo

Prompt: `/first-meeting-prep Starlink Vietnam`, goal "qualify what they need", no attendees known,
run with the Lark profile.

[![A first-meeting brief for Starlink Services Vietnam, published as a Lark Doc](assets/demo-brief.webp)](https://thinhle1.sg.larksuite.com/wiki/FwAywxCx3icColksNFAlaSEeg6c)

Open the [full brief as a Lark Doc](https://thinhle1.sg.larksuite.com/wiki/FwAywxCx3icColksNFAlaSEeg6c)
or read the [Markdown copy](examples/starlink-first-meeting-brief.md). Notice what it does when
evidence is missing: attendees are unknown, so it lists the roles to identify. Headcount and partners
are "Not found in retrieved sources". Every fit item is a hypothesis with a question that tests it.
The facts were retrieved on 2026-10-10 and may be out of date.

Give it a company name. It researches the web, shows you what it found and what it could not find,
and writes a one to two page brief you can read in five minutes before the call. The brief covers
who the company is, why they would take this meeting now, who is in the room, how to open, what to
ask, and what to leave the meeting with.

The skill is not tied to any product. Everything about what you sell lives in one file,
`product-profile.md`. The better that file is, the better the "where we may fit" section and the
qualification questions get. Without it the skill still works as a research-only brief.

## Quick start

```bash
git clone https://github.com/nixthinh-bit/first-meeting-prep ~/.claude/skills/first-meeting-prep
cd ~/.claude/skills/first-meeting-prep
cp product-profile.example.md product-profile.md    # or start from profiles/lark.md
```

Edit `product-profile.md` (guide below), then in Claude Code:

```
/first-meeting-prep Acme Corp
```

The skill asks only for what it is missing: which entity and country, who attends, and what you want
from the meeting. It shows a draft in chat. Nothing is saved elsewhere until you approve it.

## Set up and update your product profile

`product-profile.md` is the only place your product appears. It is git-ignored, so your positioning
stays private. Start from one of two files:

| Start from | When |
|---|---|
| `product-profile.example.md` | You sell anything other than Lark. It describes a fictional product so you can see how specific each field should be. |
| `profiles/lark.md` | You sell Lark (Feishu). A complete sample profile, ready to adjust. |

### Fill it in, section by section

| Section | What to write | What good looks like |
|---|---|---|
| 1. What we sell | One or two sentences naming the product and the edition or bundle | A stranger could tell what is for sale |
| 2. Who buys, who uses | Roles, their part in the deal, what each cares about | Includes the person who can block the deal, not only the champion |
| 3. Pains we solve | A table: pain pattern, capability, outcome you can claim, proof you may cite | Pain patterns are things research can reveal (new sites, recent expansion, manual reporting), not feelings |
| 4. Limits | What customers assume you cover but you do not | At least three honest items. This section stops the brief from over-promising |
| 5. Claims | What you may say, and what you may not | Names the source for every figure you allow |
| 6. Competitors | Who you meet, how you position, what not to say | Positioning against each one in a sentence |
| 7. Qualified prospect | The criteria you want answered in discovery | Each criterion can be turned into a question |
| 8. Words | Terms to use and to avoid | Matches how your customers talk, not your marketing |

Section 3 is the one the skill leans on hardest. The fit section of a brief may only use rows from that
table, and only when the research found evidence of the pain. A row you cannot defend is better deleted.

### Keep it current

Update the profile when something changes, not on a schedule:

- A new feature, edition or price point: edit sections 1 and 3.
- A new case study: add it to the proof column. Claims without a named source stay out of briefs.
- A deal lost to a competitor, or a limit you did not know about: add it to sections 4 or 6.
- A brief that missed the mark: ask which section would have prevented it, and fix that section.

### Check it

After editing, run the skill on one company you know well. Read section 6 of the brief. If it only
says generic things, section 3 is too vague. If it promises something you do not do, add it to section 4.

### Ready-made profile for Lark

`profiles/lark.md` is a sample profile for sellers of Lark (Feishu), written from public product
knowledge. It covers the buying roles, nine pain patterns mapped to capabilities, honest limits
(core ERP, government-facing systems, high-volume transactions), claims you may and may not make,
the usual competitors, and qualification criteria. The proof column is empty on purpose: replace it
with case studies your own company has approved. Use it as is, or as a model for your product.

## What you get

A brief with eight parts: the 60-second read, why now, who is in the room, three ways to open,
ordered discovery questions, where you may fit, what not to say, and the next step to leave with.
The template is in `references/brief-template.md`.

How it stays honest:
- Every number, name and date has a source from this run. What it cannot verify is written as
  "Not found in retrieved sources."
- Anything inferred is marked **H** (hypothesis) and comes with the question that tests it.
- Questions come first and product claims second, capped at three.
- A gap is a result. "We could not identify who owns the budget" is something a seller can act on.

## Delivery adapters

By default the approved brief is saved to `briefs/<company>-<date>.md`. Delivery to other tools lives
in `adapters/`. One adapter is included, for Lark or Feishu (creates a Doc through lark-cli). To add
Notion, Confluence, Google Docs or email, add a folder with an `ADAPTER.md` that explains the steps.
See `adapters/README.md`.

## How it is organised

```
SKILL.md                    the workflow Claude follows
product-profile.example.md  generic template for your product profile
profiles/lark.md            sample profile for Lark sellers
references/
  brief-template.md         the output format
  research-playbook.md      source tiers, search patterns, common traps
  product-fit.md            how the fit section is written from your profile
examples/                   a sample brief
adapters/                   optional delivery targets
```

## Limits

- It relies on public web sources. For private companies there is often little to find, and the
  brief will say so.
- Web search quality varies by country and language. Check anything that will be quoted back to the customer.
- It does not replace discovery. Its job is to make the first ten minutes of the meeting better.

## License

MIT. See `LICENSE`.
