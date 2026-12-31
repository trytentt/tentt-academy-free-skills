# Tentt Academy · Free skills

Free AI skills from [Tentt Academy](https://academy.trytentt.com), the course that teaches you to build a full go-to-market system, end to end, and consult on one.

Each skill goes with one module of the course. Add it to your AI tool and you can ask it about the lesson, use it to audit a GTM system, and test yourself.

> **The full course is free in Tentt Academy.** Every lesson has the video, the written lesson, AI-ready transcripts and the resources: guides, sheets, prompts and scripts. Sign up free: **[academy.trytentt.com](https://academy.trytentt.com)**
>
> Want every skill in one project, with the house rules for building a system? Clone the [starter repo](https://github.com/trytentt/tentt-academy-starter).

## Skills

Skills are grouped by track. Each one goes with one lesson; the lesson itself (video, written lesson and resources) is in [Tentt Academy](https://academy.trytentt.com).

### Foundations track

The free track: build a full GTM system, end to end. Want them all at once? The [starter repo](https://github.com/trytentt/tentt-academy-starter) has every Foundations skill in one Claude Code project.

| Lesson | Skill | What it does | Download |
|---|---|---|---|
| Module 1: What GTM engineering is, and the build loop | [`tentt-academy-m1-gtm-audit`](skills/tentt-academy-m1-gtm-audit) | Learn the lesson, audit any GTM system across the six layers (Data, Intelligence, Orchestration, Channels, System of record, Measurement), find the biggest leak and plan the build order, check your audit, quiz yourself, see what's in the course | [Get it](https://github.com/trytentt/tentt-academy-free-skills/releases/tag/gtm-audit) |
| Module 2: Process mapping and scoping a build | [`tentt-academy-m2-process-mapping`](skills/tentt-academy-m2-process-mapping) | Learn the lesson, map a process, write a full build spec (twelve sections), scope your first build, check your map or spec, quiz yourself | [Get it](https://github.com/trytentt/tentt-academy-free-skills/releases/tag/process-mapping) |
| Module 2: Process map (drawing tool) | [`tentt-academy-process-map`](skills/tentt-academy-process-map) | Draws today and target swimlane process maps with the course key, checks your map, and exports it for Miro, FigJam or Lucidchart | [Get it](https://github.com/trytentt/tentt-academy-free-skills/releases/tag/process-map) |
| Module 3: Data API | [`tentt-academy-m3-data-api`](skills/tentt-academy-m3-data-api) | Learn the lesson, build your first list with a data API (Blitz or GetLeads), design a custom signal, plan a pull and its cost, check your list, quiz yourself | [Get it](https://github.com/trytentt/tentt-academy-free-skills/releases/tag/data-api) |
| Module 4: ICP, TAM mapping and segmentation | [`tentt-academy-m4-icp-tam`](skills/tentt-academy-m4-icp-tam) | Learn the lesson, write your ICP from your best ten and worst five, turn it into rules with data sources, count and tier your TAM, find segments and angles, check your ICP, quiz yourself | [Get it](https://github.com/trytentt/tentt-academy-free-skills/releases/tag/icp-tam) |
| Module 5: APIs, JSON and webhooks | [`tentt-academy-m5-apis-webhooks`](skills/tentt-academy-m5-apis-webhooks) | Learn the lesson, read any tool's API docs, find fields in JSON, fix API errors, build a webhook into a sheet with no duplicates, pick your keys, quiz yourself | [Get it](https://github.com/trytentt/tentt-academy-free-skills/releases/tag/apis-webhooks) |
| Module 6: How LLMs work, what they cost, where they fail | [`tentt-academy-m6-llms`](skills/tentt-academy-m6-llms) | Learn the lesson, score your accounts with an AI step (label, prompt, test, then scale), cost an AI step per row and per run, write and check prompts, quiz yourself | [Get it](https://github.com/trytentt/tentt-academy-free-skills/releases/tag/llms) |
| Module 7: Choosing your tools | [`tentt-academy-m7-choosing-tools`](skills/tentt-academy-m7-choosing-tools) | Learn the lesson, pick a tool for every box on your target map, check your stack, compare two tools for a job, quiz yourself | [Get it](https://github.com/trytentt/tentt-academy-free-skills/releases/tag/choosing-tools) |
| Module 8: Unit economics of a system | [`tentt-academy-m8-unit-economics`](skills/tentt-academy-m8-unit-economics) | Learn the lesson, work back from a revenue goal to accounts a month, check your TAM holds it, work out inboxes and cost per meeting, find the number to fix first, quiz yourself | [Get it](https://github.com/trytentt/tentt-academy-free-skills/releases/tag/unit-economics) |

### More tracks

Skills for the next tracks, starting with Outbound, are added here as those lessons ship.

## How to add a skill

Skills follow the open [Agent Skills standard](https://agentskills.io): each one is a folder with a `SKILL.md` file and its `references/`. Pick your tool below.

**Claude apps (web and desktop)**
1. Open **Settings → Capabilities** and turn on **Code execution and file creation**.
2. Download the skill's `.zip` from its page (**Assets**, linked in the table above).
3. Under **Plugins**, choose **Add → Upload plugin** and pick the `.zip`. Guide: [Using skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

**Claude Code**
```
git clone https://github.com/trytentt/tentt-academy-free-skills.git
mkdir -p ~/.claude/skills
cp -R tentt-academy-free-skills/skills/* ~/.claude/skills/
```
Guide: [Skills in Claude Code](https://code.claude.com/docs/en/skills).

**OpenAI Codex**
```
git clone https://github.com/trytentt/tentt-academy-free-skills.git
mkdir -p ~/.agents/skills
cp -R tentt-academy-free-skills/skills/* ~/.agents/skills/
```
Guide: [Build skills](https://learn.chatgpt.com/docs/build-skills).

**GitHub Copilot and VS Code**
```
git clone https://github.com/trytentt/tentt-academy-free-skills.git
mkdir -p ~/.copilot/skills
cp -R tentt-academy-free-skills/skills/* ~/.copilot/skills/
```
Guide: [Agent skills for GitHub Copilot](https://docs.github.com/en/copilot/concepts/customizations/agent-skills).

**Other chat apps (ChatGPT, Gemini and others)**
Add the skill's `SKILL.md` and its `references/` folder as project files, then ask for the lesson by name.

## Updates
Skills are updated as the course changes. To update, download the `.zip` again from the skill's page and upload it again, or `git pull` and copy the folder again.
