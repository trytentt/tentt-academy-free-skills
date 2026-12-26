# GTM system audit: report template

Use this structure for every audit. Keep it plain and specific. Mark anything you couldn't confirm as Unknown and list it under "Questions to confirm".

---

# GTM system audit: <Company>
**Prepared for:** <who> · **Date:** <date> · **Audited by:** <name, or "with the Tentt Academy Module 1 skill">
**Scope:** <motions covered, for example outbound email + LinkedIn, inbound demo requests>

## 1. Summary
Three to five sentences: what the company sells and to whom, the goal, the overall state of the system, the biggest leak, and the first thing to build.

## 2. Scorecard

| Layer | Status | One-line finding |
|---|---|---|
| Data | In place / Weak / Missing / Unknown | |
| Intelligence | | |
| Orchestration | | |
| Channels | | |
| System of record | | |
| Measurement | | |

| System | Status | One-line finding |
|---|---|---|
| Enrichment | | |
| Outbound | | |
| Sending setup (Channels, playbook 4a) | | |
| Inbound | | |
| LinkedIn / phone / ads / content | (only those used, or "not used") | |
| Other motions (partners, events, product-led, expansion) | (only those used) | |
| Feedback loop (do outcomes change targeting and messaging?) | | |

## 3. Findings by layer
For each layer, a table with one row per item checked:

| Item | Today | Status | What good looks like | How to build it | Module |
|---|---|---|---|---|---|

Name kinds of tools only as examples in "How to build it".

## 4. The systems view
For enrichment, outbound and inbound: one short paragraph tracing a record end to end, naming the steps that are manual, missing or unowned.

## 5. Risks
Anything that could hurt the company now, ranked: for example cold email from the main domain, no opt-out sync, a single person or inbox the system depends on, personal data handled without a basis.

## 6. Biggest leak
The one item that caps the others, and why, in one or two sentences.

## 7. Target system
One line per layer describing the end state, plus one line each on how outbound and inbound flow through it.

## 8. Build order

| # | Build | Unlocks | Done when | Module |
|---|---|---|---|---|
| 1 | <the leak> | | | |
| 2 | | | | |

## 9. First loop
What the first trip round Map, Spec, Source, Build, Ship, Measure delivers: the smallest version of build #1 that runs on real accounts, its owner, and how you'll see when it breaks.

## 10. Metrics to track
- **Outcomes (the North Star):** meetings booked, pipeline created, cost per meeting, by campaign, segment and channel.
- **Activity (explains outcomes):** the activity numbers that matter for this system (for example contacts enriched, emails delivered, bounce rate, replies, LinkedIn touches, calls).

## 11. Questions to confirm
Everything marked Unknown, as questions for the client or team.

## 12. (If consulting) Summary for the client
One paragraph you could send the client: where they are, what's missing, what you'd build first and why.
