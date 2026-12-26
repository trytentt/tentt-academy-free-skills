# GTM system audit playbook

Use this to run a full GTM engineering audit. It covers the six layers of the Full-Stack GTM Model, then the systems that run across them: enrichment, outbound, sending setup, LinkedIn, phone, ads and content, and inbound.

For every item there are **questions to ask**, **what good looks like**, **red flags** and **how to build it** (with the module that teaches it). Score each item **In place / Weak / Missing / Unknown**.

- **In place:** works today, has an owner, and you'd notice if it broke.
- **Weak:** the job gets done, but by hand, unreliably, or only partly (for example meetings counted in a spreadsheet).
- **Missing:** the job isn't done at all, or the step has no owner ("nobody owns this"). Contacts copied by hand by whoever has time counts as Missing for Orchestration, because nothing orchestrates them.
- **Unknown:** they can't say. Turn it into a question to confirm.

Numbers marked *rule of thumb* are common practitioner guidance, not universal facts. Tell the learner to check them against their providers and their own data.

---

## 0. Scope (ask first, in one message)

- Whose system: own company, employer, client, or Ledgerly?
- What do they sell, to whom (industry, company size, buyer), roughly what deal size and sales cycle?
- Which motions run today: outbound (email, LinkedIn, phone), inbound (website, content, ads), partners, events, product-led?
- What's the goal? (For example "more qualified meetings without hiring", "know our cost per meeting", "stop burning domains".)
- Current results, if known: meetings a month, pipeline created, win rate, cost per meeting.
- Team: who sells, who books meetings, who owns the tools and data?
- Tools in place (CRM, data, enrichment, sequencer, LinkedIn tool, dialler, automation, reporting). A pasted list is fine.

Adapt the rest to the motions they actually run. Don't audit ads for a company that runs none; mark it "not used" and ask whether it should be.

---

## 1. Data: who should we target, and what do we know about them?

### 1a. ICP and targeting rules
- **Ask:** How do you decide who to target? Is it written down? Is it based on who you've actually won (best customers, worst customers)? Could a system check each rule?
- **Good:** a written ICP built from proof (closed-won customers), turned into rules a system can check, each tied to a field and a data source; buyer roles named (decision maker, champion, user).
- **Red flags:** targeting by job title only; "everyone in SaaS"; ICP lives in one person's head; rules nobody can check in data.
- **Build:** ICP from proof → rules with data sources → buyer roles. *Module 3.*

### 1b. TAM and segments
- **Ask:** How many companies and contacts fit? Is it counted? Is it split into segments, each with its own reason to care?
- **Good:** a counted TAM from the rules, tiered (for example A, B, C), split into segments only where the message changes; you know whether the TAM is big enough for the goal.
- **Red flags:** no idea how big the market is; one list for everyone; running out of contacts within weeks; TAM too small for the volume being sent.
- **Build:** count with free company counts, tier, segment, one angle per segment. *Module 3; volume maths in Module 8.*

### 1c. Data sources and list building
- **Ask:** Where do contacts and companies come from? Bought once, exported by hand, or pulled through an API? How fresh? Who pulls them and how often?
- **Good:** data pulled through APIs from your rules, repeatable, logged (what was pulled, when, for how many credits); count before you pull; preview before you pay.
- **Red flags:** static list bought once a year; freelancer-built list; manual exports; nobody knows what a contact cost.
- **Build:** count, preview, pull through a data API; log credits and cost per contact. *Module 4.*

### 1d. Enrichment
- **Ask:** What do you add to each record before outreach (firmographics, tech used, headcount, funding, hiring, verified email, phone, LinkedIn URL)? One source or several? Does enrichment happen before contacts reach the sequencer?
- **Good:** enrichment runs *before* anyone touches the record; fills the fields the ICP rules need; uses more than one source where one is weak (a "waterfall": try source A, then B, then C until found); results written back to one home.
- **Red flags:** enrichment after sending; one provider for everything with big gaps; enriched data sitting in a spreadsheet nobody uses; no record of which source gave which value.
- **Also check:** fill rate for each field the rules need (what share of records actually have it), and how often records are refreshed (people change jobs, companies change size).
- **Build:** enrichment step with a fit check, waterfall for emails and phones, written back to the system of record, with fill rates tracked and a refresh schedule. *Modules 4 and 5.*

### 1e. Email and phone verification
- **Ask:** Are emails verified before sending? What's the bounce rate? Are catch-all addresses handled differently?
- **Good:** every email verified just before sending; catch-alls flagged or treated with care; bounce rate tracked per campaign.
- **Red flags:** no verification; old lists sent as-is; bounce rate unknown or high (*rule of thumb: keep hard bounces under about 2%*).
- **Build:** verification step in the flow, before the sequencer. *Module 4; sending health in the Outbound track.*

### 1f. Signals and triggers (timing)
- **Ask:** Do you know *when* an account might care (hiring for a role, funding, new leader, tech change, website visit, content engagement)? Is any of it tracked?
- **Good:** fit says *who*, timing says *when*; a few signals tracked and used to prioritise or trigger outreach.
- **Red flags:** no timing at all; or chasing hot signals at companies that don't fit.
- **Build:** pick two or three signals that match the ICP, track them, use them to prioritise. *Modules 3 and 4.*

### 1g. Exclusions and hygiene
- **Ask:** Do you exclude current customers, open deals, competitors, partners, people already in a sequence, and people who opted out? How are duplicates handled?
- **Good:** an exclusion list checked automatically before anything is sent; one dedupe key per record (for example domain for companies, email for contacts).
- **Red flags:** customers getting cold emails; the same person in two sequences; opt-outs re-imported.
- **Build:** exclusion check + dedupe key in the flow. *Modules 3 and 5.*

---

## 2. Intelligence: who is ready now, and what do we say?

### 2a. Research
- **Ask:** How is each account researched before outreach? By hand or by a system? How long per account?
- **Good:** research runs on every row automatically (company context, relevant facts, a reason to reach out), stored on the record.
- **Red flags:** SDRs researching by hand at 5–10 minutes each; research in someone's notes, not on the record.
- **Build:** AI research step on every row, tested on a sample first. *Module 6.*

### 2b. Scoring and prioritisation
- **Ask:** How do you decide who gets contacted first, or at all? Is there a score? Has it been checked against reality?
- **Good:** a fit (and timing) score per account, checked against hand-labelled examples before scaling; tiers drive volume and effort.
- **Red flags:** no prioritisation; a score nobody trusts; AI scores never checked.
- **Build:** label 50 rows by hand, write the prompt, measure agreement, fix it, then scale. *Module 6.*

### 2c. Messaging and offer
- **Ask:** Is the message different per segment? Is there a clear reason to reply (an offer, a useful insight, a low-friction ask)? Who writes it and how is it tested?
- **Good:** one angle per segment (why them, why now, why you); personalisation that's relevant, not just a first name; variants tested against outcomes.
- **Red flags:** one generic sequence for everyone; "personalisation" that's only a name and company; no testing.
- **Build:** segment-to-angle grid, then test variants. *Module 3 (angles); copy and testing in the Outbound track.*

### 2d. AI quality and cost
- **Ask:** If AI writes or scores anything, how is the output checked? What does it cost per row? What happens with bad or missing inputs?
- **Good:** structured output, spot checks, cost per row known, guards against invented facts and instructions hidden in scraped pages.
- **Red flags:** AI output sent unchecked; no idea of cost at full volume.
- **Build:** test on 50 rows, measure, then run on the full list. *Module 6.*

---

## 3. Orchestration: what happens next, in what order, and why?

### 3a. Triggers and flow
- **Ask:** What starts each step: a person, a schedule, or an event? Does data move between tools by itself, or does someone copy and paste?
- **Good:** steps run on triggers (schedule or event); data moves by itself; the flow is mapped and documented.
- **Red flags:** CSV exports and imports; copy and paste between tools; "the SDR does it on Mondays".
- **Build:** map the flow, spec it, automate the handoffs. *Module 2 (map and spec), Module 5 (APIs, webhooks), Module 7 (Clay, n8n, code or the CRM).*

### 3b. Routing and handoffs
- **Ask:** When a prospect replies, books or fills a form, what happens next and who owns it? How fast?
- **Good:** positive replies and hand-raisers routed to the right person automatically, with an owner and a time target; no handoff without an owner.
- **Red flags:** replies sit in one SDR's inbox; "someone forwards it"; no owner for a handoff.
- **Build:** routing rules on reply/meeting/form events. *Modules 2 and 5.*

### 3c. Reliability, errors and ownership
- **Ask:** Who owns each automation? How would you know if it broke? Does running it twice create duplicates?
- **Good:** every automation has an owner and alerts; retries on rate limits; loops have a ceiling; runs are idempotent (a second run updates, never duplicates).
- **Red flags:** silent failures discovered weeks later; duplicates in the CRM; nobody knows how a workflow works.
- **Build:** dedupe key, retries, alerts, a way to see when it breaks (the "Ship" test). *Module 5.*

### 3d. Documentation
- **Ask:** Is the system written down: a process map and a spec someone else could use to run or fix it?
- **Good:** current process map + spec, versioned, kept next to the system.
- **Red flags:** knowledge in one person's head; spec written after the build, if at all.
- **Build:** today map, target map, build spec. *Module 2.*

---

## 4. Channels: how do we reach them?

The channel is the layer; the tool is just how you run it. Audit each channel they use, then ask about channels they don't use but should.

### 4a. Cold email: sending setup (deliverability)
This is where outbound systems most often break, and it can damage the whole company's email.
- **Ask:**
  - Do you send cold email from your main domain, or from separate sending domains?
  - How many sending domains and inboxes? Which providers?
  - Are SPF, DKIM and DMARC set up on every sending domain? Custom tracking domain or none?
  - Are new inboxes warmed up before sending? Is warm-up still running?
  - How many cold emails does each inbox send a day?
  - Do you track bounce rate, spam complaints, reply rate and inbox placement? Do you monitor blacklists?
  - Is there a plan for replacing burned domains and inboxes?
- **Good:** cold email never sent from the main domain; separate sending domains that redirect to the main site; SPF, DKIM and DMARC on every one; inboxes warmed before use; low, steady volume per inbox (*rule of thumb: a few dozen cold emails per inbox per day, not hundreds*); bounce rate, spam complaints and placement tracked; spare domains warming in reserve. Gmail's and Yahoo's bulk-sender requirements (introduced in 2024) ask senders to authenticate their mail, offer one-click unsubscribe, and keep spam complaint rates below 0.3% (source: Google's Email sender guidelines and Yahoo's Sender Best Practices; check the current versions).
- **Also check:** inbox-placement tests before and during campaigns; domain reputation monitoring (for example Google Postmaster Tools); how many spare domains and inboxes are warming in reserve, and how long a replacement takes to get ready.
- **Red flags:** sending from the main domain (puts the company's own email at risk); no authentication; no warm-up; high volume per inbox; rising bounces; landing in spam; open tracking on a shared tracking domain; no idea of placement; no spares, so one burned domain stops everything.
- **Build:** separate sending setup (domains, inboxes, authentication, warm-up, monitoring), sized from the volume maths. *Outbound track; capacity maths in Module 8.*

### 4b. Cold email: sequencer and sequences
- **Ask:** Which sequencer? How many steps, over what period? Are contacts added automatically with a campaign ID? Are replies classified (positive, not now, not me, unsubscribe)? Is the unsubscribe/opt-out honoured everywhere?
- **Good:** contacts enter automatically with campaign and segment IDs; a short sequence per segment; replies classified and routed; opt-outs synced back to the system of record and the exclusion list.
- **Red flags:** manual uploads; no campaign IDs (so no attribution); opt-outs only stored in the sequencer; one sequence for everyone.
- **Build:** automated enrolment with IDs, reply handling, opt-out sync. *Modules 2 and 5; sequences in the Outbound track.*

### 4c. LinkedIn
- **Ask:** Is LinkedIn used for outreach? Manually or through a tool? How many profiles? Daily limits? Is it coordinated with email (same person, same campaign)?
- **Good:** LinkedIn runs alongside email for the same accounts, within safe daily limits, from real, well-kept profiles; activity logged to the system of record.
- **Red flags:** pushing past platform limits (accounts restricted); LinkedIn and email hitting the same person with unconnected messages; no record of LinkedIn touches.
- **Build:** coordinated multichannel sequence, activity written back. *Outbound track; write-back in Module 5.*

### 4d. Phone
- **Ask:** Are calls part of the motion? Where do numbers come from? Is there a dialler? Are calls and outcomes logged?
- **Good:** verified phone numbers for priority tiers; calls triggered by signals or engagement; outcomes logged to the CRM.
- **Red flags:** cold calling with bad numbers; calls not logged; no link between calls and the rest of the sequence.
- **Build:** phone enrichment for top tiers, call tasks from triggers, logging. *Modules 4 and 5; Outbound track.*

### 4e. Ads and retargeting
- **Ask:** Do you run paid ads? Are target-account lists synced to ad platforms? Is ad engagement tied back to accounts?
- **Good:** ad audiences built from the same TAM and segments; engagement captured as a signal; spend tied to pipeline.
- **Red flags:** ads aimed at a different audience from outbound; no link from spend to meetings.
- **Build:** audience sync from the TAM, engagement as a signal, cost per meeting by channel. *Later modules; measurement in Module 8.*

### 4f. Content and organic
- **Ask:** Does anyone post content (founder, team, company)? Is engagement used as a signal? Does outreach reference it?
- **Good:** content aimed at the same ICP; engagers captured and checked for fit; content supports outbound and inbound.
- **Red flags:** content with no link to the pipeline; engagers never followed up.
- **Build:** engagement as a signal into the Data layer. *Modules 3–5.*

---

## 5. System of record: where does every account and deal live?

### 5a. One home, one ID
- **Ask:** Where do companies, contacts, touches, meetings and deals live? Is there one home for each? What ID links them (domain, email, campaign ID)?
- **Good:** one home and one ID per record type; other tools sync to it; nothing important lives only in a sequencer or a sheet. "If two tools both own a record, neither does."
- **Red flags:** the same contact in three tools with different data; spreadsheets as the real database; a custom-built CRM nobody maintains (possible, but rarely worth it).
- **Build:** decide the home and ID for each record. *Module 2; syncing in Module 5.*

### 5b. Write-back and activity logging
- **Ask:** Are replies, meetings, calls and LinkedIn touches logged automatically, or "when someone remembers"?
- **Good:** every touch and outcome written back automatically, with the campaign and source.
- **Red flags:** manual logging; reps forget; many deals with unknown source.
- **Also check:** which way each sync runs (sequencer → CRM, CRM → sequencer, or both) and which tool wins when they disagree.
- **Build:** webhook/integration write-back with a clear sync direction. *Module 5.*

### 5c. Source and attribution
- **Ask:** For each deal, can you say which campaign, segment, channel and list it came from?
- **Good:** campaign, segment and channel IDs on every contact and carried onto meetings and deals.
- **Red flags:** "source unknown" for many deals; only first-touch or only last-touch with no IDs.
- **Build:** IDs in the spec from day one. *Module 2 (tracking questions).*

### 5d. Lifecycle and pipeline stages
- **Ask:** Are lead/contact lifecycle stages and deal stages defined, and does everyone use them the same way?
- **Good:** clear stage definitions, moved by rules or by owners with a definition; a meeting and an opportunity mean the same thing to everyone.
- **Red flags:** stages used differently by each rep; stale deals; no definition of a "qualified meeting".
- **Build:** stage definitions as part of the spec. *Module 2.*

### 5e. Data hygiene
- **Ask:** How are duplicates, bounced emails, job changes and opt-outs handled in the CRM?
- **Good:** dedupe rules, bounce and opt-out sync, periodic refresh.
- **Red flags:** growing duplicates; bounced contacts re-sequenced.
- **Also check:** who can create fields and properties (field governance), naming rules, and how long personal data is kept (retention).
- **Build:** hygiene jobs on a schedule, field rules, a retention policy. *Module 5.*

---

## 6. Measurement: what did it cost, and what did it produce?

### 6a. Outcomes (the North Star)
- **Ask:** How many meetings booked and how much pipeline created last month? By campaign, segment and channel? What's the cost per meeting?
- **Good:** meetings, pipeline and cost per meeting known, by campaign, segment and channel, from the system of record rather than a hand count.
- **Red flags:** meetings counted in a spreadsheet on Fridays; no cost per meeting; can't say which list or message works.
- **Also check:** conversion between stages (reply → meeting booked → meeting held → opportunity → won), no-show rate, speed to lead for inbound, and the time lag between first touch and pipeline, so a quiet month isn't misread.
- **Build:** reporting from the system of record with IDs; cost per meeting worksheet. *Module 8.*

### 6b. Activity (explains the outcomes)
- **Ask:** Do you track emails sent, delivered, bounced, replies, LinkedIn touches, calls? Per campaign?
- **Good:** activity tracked to show the system is running and at what scale, and to explain why outcomes moved.
- **Red flags:** activity reported as the goal ("we sent 20,000 emails"); or no activity data at all, so nobody can explain a drop.
- **Build:** activity metrics alongside outcomes. *Module 8.*

### 6c. Costs
- **Ask:** What does the system cost: tools, data credits, AI usage, domains and inboxes, and people's hours?
- **Good:** fixed and variable costs known; cost per enriched record, per contact and per meeting.
- **Red flags:** nobody knows the total; credits burned on rows nobody used.
- **Build:** unit economics. *Module 8.*

### 6d. Funnel maths and capacity
- **Ask:** Working backwards from the goal: how many deals, meetings, positive replies, contacts and accounts are needed? Does the TAM hold that many? Does the sending setup support that volume?
- **Good:** the reverse funnel is written down and matches the TAM and sending capacity.
- **Red flags:** a goal with no maths; volume that the TAM or sending setup can't support.
- **Build:** reverse funnel. *Module 8.*

### 6e. Reporting rhythm and decisions
- **Ask:** Who looks at the numbers, how often, and what decisions come from them?
- **Good:** a regular review that changes something (the next trip round the build loop).
- **Red flags:** reports nobody reads; no link from numbers to changes.
- **Build:** measure → change → go round the loop again. *Module 1 (build loop), Module 8.*

---

## 7. The systems that run across the layers

After the layers, trace each end-to-end system. A system is only as good as its weakest step.

### 7a. Enrichment system (Data → Intelligence → System of record)
Trace one account from "matches the rules" to "ready to contact": pulled → deduped and excluded → enriched (waterfall) → verified → researched and scored → written to the system of record. Mark where it's manual, missing or unowned.

### 7b. Outbound system (Data → Intelligence → Orchestration → Channels → System of record → Measurement)
Trace one contact from list to meeting: selected → enriched and verified → message chosen by segment → enrolled automatically with IDs → sent through a healthy sending setup (and LinkedIn/phone if used) → reply classified and routed → meeting booked and logged with source → counted in cost per meeting.

### 7c. Inbound system (Channels → Data → Intelligence → Orchestration → System of record → Measurement)
- **Ask:** What happens when someone fills a form, books a demo, signs up, or visits a key page? How fast does someone respond? Is the lead enriched and checked for fit? Is it routed by rule? Is the source captured?
- **Good:** form or booking → enriched and scored instantly → routed to the right owner with a fast response target → logged with source → followed up by sequence if they don't book; poor-fit leads handled differently from good ones; website visitors and content engagers optionally identified and fed to outbound.
- **Red flags:** forms landing in a shared inbox; slow response; no enrichment on inbound; no source tracking; inbound and outbound in different systems.
- **Build:** inbound capture → enrichment → routing → write-back. *Modules 2, 4, 5 and 6.*

### 7d. Feedback loop
Do outcomes feed back into targeting and messaging (which segments, lists and messages produce meetings, and what changes next)? If not, the system can't improve.

---

### 7e. Other motions (only if they run them)
- **Partners and referrals:** how are partner-sourced leads captured, attributed and routed?
- **Events:** are attendee and booth lists enriched, checked for fit and followed up by sequence, with the event as the source?
- **Product-led (free trial or freemium):** are sign-ups enriched and scored, and do high-fit accounts get routed to a person?
- **Existing customers (expansion):** are customer signals (usage, new hires, new teams) used to find expansion, and are customers excluded from cold outbound?
Score each the same way and fold the gaps into the build order.

## 8. Cross-cutting checks

- **Ownership:** every step and handoff has a named owner.
- **Compliance:** opt-outs honoured across every tool; lawful basis and data protection considered for the regions they contact (for example GDPR in the UK and EU, CAN-SPAM in the US); suppression list kept. Flag issues; don't give legal advice.
- **Tool sprawl:** overlapping tools doing the same job; tools paid for but unused.
- **Single points of failure:** one person, one inbox, one domain, or one data source the whole system depends on.

---

## Finding the biggest leak

Ask: **which weak or missing item makes every step after it work on the wrong thing, or stops the system running at all?** Common leaks, in the order they usually cap things:
1. Targeting/Data (wrong accounts poison everything after).
2. Sending setup (burned domains stop all email, and can hit the company's own email).
3. Orchestration and handoffs (good replies lost or slow).
4. System of record and attribution (can't tell what works).
5. Measurement (can't report, can't improve).

Then check the order makes sense for their goal. Explain *why* the leak caps the others in one or two sentences.

## Build order

1. The biggest leak.
2. The layers it feeds, in flow order (usually Data → Intelligence → Orchestration → Channels → System of record → Measurement), skipping what's already in place.
3. Anything that protects the company (for example moving cold email off the main domain) jumps the queue.
4. For each step: what gets built, what it unlocks, its "done when" test, and the module that teaches it.
5. Define the first loop: the smallest version of step 1 that can ship to real accounts, with an owner and a way to see when it breaks.
