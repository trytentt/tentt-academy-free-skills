# Tentt Academy · Skills and resources

Claude skills and downloadable resources for the Tentt Academy course: build a full go-to-market system, end to end, and consult on one.

## Module 1 · What GTM engineering is, and the build loop

| What | File |
|---|---|
| **Module 1 skill**: learn the lesson, run a full GTM audit, plan the build, check your audit, quiz yourself | [`module-1/tentt-academy-m1-gtm-audit.zip`](module-1/tentt-academy-m1-gtm-audit.zip) (source in [`module-1/skill/`](module-1/skill/tentt-academy-m1-gtm-audit)) |
| Full-Stack GTM Model one-pager | [`module-1/resources/Module 1 - Full-Stack GTM Model one-pager.pdf`](module-1/resources) |
| Build loop card | [`module-1/resources/Module 1 - Build loop card.pdf`](module-1/resources) |
| Ledgerly sample case | [`module-1/resources/Module 1 - Ledgerly sample case.pdf`](module-1/resources) |
| System Audit prompt | [`module-1/resources/System Audit prompt.md`](module-1/resources) |

### What the Module 1 skill does
- **Learn Module 1**: a chapter-by-chapter walkthrough of the lesson, or ask it anything.
- **Run a full GTM audit**: on your company, a client's, or the Ledgerly example. It covers all six layers (Data, Intelligence, Orchestration, Channels, System of record, Measurement) and the systems that run across them: enrichment, outbound, sending setup and deliverability, LinkedIn, phone, ads, content and inbound. You get a scorecard, the biggest leak, a target system and a build order.
- **Plan the build**: turn an audit into a target system, a build order and a first loop.
- **Check my audit**: review an audit you wrote yourself.
- **Quiz me**: test yourself on Module 1.
- **What's in the course?**: see what each module builds, and where each gap in your audit gets fixed.

## How to add a skill

**Claude (web or desktop app)**
1. Download the skill's `.zip` file from this repo.
2. In Claude, open **Settings → Capabilities** and make sure code execution and Skills are turned on.
3. Under **Skills**, choose **Upload skill** and pick the `.zip`.
4. Start a new chat and say, for example: *"Use the Tentt Academy Module 1 skill to run a full GTM audit on my company."*

**Claude Code**
Copy the skill folder into your skills folder, then start Claude Code:
```
mkdir -p ~/.claude/skills
cp -R module-1/skill/tentt-academy-m1-gtm-audit ~/.claude/skills/
```

## Updates
Skills are updated as the course changes. Download the latest `.zip` and upload it again to replace the old version.
