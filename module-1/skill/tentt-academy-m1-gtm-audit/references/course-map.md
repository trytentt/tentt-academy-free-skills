# Tentt Academy course map

The course teaches you to build a full GTM system, end to end, and to consult on one. It follows one running project: in Module 1 you audit a real system (your own, a client's, or the Ledgerly sample) and every module after that builds part of it.

Every lesson follows the same shape: what you'll have at the end, the concept, one framework, the Ledgerly worked example, a build-along, assets, a task, and a quick check. Every module comes with a Claude skill like this one.

## Foundations track (8 modules)

| Module | What it covers | What you build or have at the end | Layer it builds |
|---|---|---|---|
| 1. What GTM engineering is, and the build loop | The definition; what a system produces; systems vs the usual fixes; the six-layer Full-Stack GTM Model; the build loop; outcomes vs activity | A system audit and build order for the full system | All six (the plan) |
| 2. Process mapping and scoping a build | Process maps (five building blocks, a six-step method, five kinds of break); today and target maps; one home and one ID per record; the build spec; scoping the first build | Today map, target map and a build spec for the first build | Orchestration, System of record (design) |
| 3. ICP, TAM mapping and segmentation | ICP from proof; three tests (Who, Has, Reachable); rules a system can check, with data sources; fit vs timing signals; exclusions; counting and tiering the TAM; segments and angles | ICP rules, a counted TAM by segment, exclusions, one angle per segment | Data |
| 4. Data API | What a data API is; count, preview, pull; credits; connecting a data provider to Claude Code; doing it right | Your TAM counted from your rules and a first list of accounts with the buyer at each, credits logged | Data |
| 5. APIs, JSON, webhooks and rate limits | How any API works (request, response, write back); JSON; reading a script; limits, errors and retries; webhooks and dedupe keys; personal data basics | Enriched accounts sent into a sheet through a webhook, run twice with no duplicates, plus a form landing in the same place | Orchestration, System of record |
| 6. How LLMs work, what they cost, where they fail | Tokens, cost per row, model choice, structured output, the four GTM jobs (classify, extract, research, draft), failure modes | An AI step that scores accounts against your ICP, checked against your own labels, with a cost for the full TAM | Intelligence |
| 7. Choosing Clay, n8n, code or the CRM | Choosing by the shape of the job; criteria (volume, frequency, trigger, maintenance, cost per row, lock-in, visibility) | A tool chosen for every box on your target map | All (tool plan) |
| 8. Unit economics of a system | Working backwards from a revenue goal; capacity maths; cost per record, per lead, per meeting; payback against alternatives; which number to fix first | A cost-per-meeting worksheet and the volume needed to hit the goal | Measurement |

**The Foundations capstone** is your GTM system pack: the audit and build order (M1), the spec (M2), the ICP and counted TAM (M3), a real list (M4), an enriched and AI-scored sample (M5 and M6), the tool plan (M7) and cost per meeting (M8).

## After Foundations
Later tracks go deeper into running the channels. The **Outbound track** starts with the sending setup (domains, inboxes, deliverability) and builds on Module 8's capacity maths. Don't promise details of later tracks beyond this; say they're covered later in the course.

## Where each audit gap gets built
| Gap found in the audit | Where it's built |
|---|---|
| Targeting, ICP, TAM, segments, exclusions | Module 3 |
| Data sources, list pulls, enrichment, verification | Modules 4 and 5 |
| Research, scoring, AI personalisation | Module 6 |
| Manual handoffs, no triggers, duplicates, no error alerts | Modules 5 and 7 (designed in Module 2) |
| Sending setup, sequences, LinkedIn, phone | Outbound track (capacity maths in Module 8). Until then, use the minimum safe setup in the audit playbook (4a): never send cold email from the main domain |
| Copy and offer | Angles in Module 3; copy and testing in the Outbound track |
| Inbound capture, enrichment and routing | Modules 2 (design), 4 (enrichment), 5 (forms and webhooks) and 6 (scoring) |
| Ads, content, partners, events, product-led | Later in the course; in Foundations, treat them as signals and sources feeding the Data layer |
| No single home for records, logging, attribution | Modules 2 and 5 |
| No cost per meeting, no funnel maths | Module 8 |
| No process map or spec | Module 2 |
