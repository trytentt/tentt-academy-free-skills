# Tentt Academy · Free skills

Free Claude skills from [Tentt Academy](https://trytentt.com), the course that teaches you to build a full go-to-market system, end to end, and consult on one.

Each skill goes with one module of the course. Add it to Claude and you can ask it about the lesson, use it to audit a GTM system, and test yourself.

## Skills

| Module | Skill | What it does | Download |
|---|---|---|---|
| Foundations · Module 1: What GTM engineering is, and the build loop | [`tentt-academy-m1-gtm-audit`](skills/tentt-academy-m1-gtm-audit) | Learn the lesson, audit any GTM system across the six layers (Data, Intelligence, Orchestration, Channels, System of record, Measurement), find the biggest leak and plan the build order, check your audit, quiz yourself, see what's in the course | [Get it](https://github.com/trytentt/tentt-academy-free-skills/releases/tag/gtm-audit) |
| Foundations · Module 2: Process mapping and scoping a build | [`tentt-academy-m2-process-mapping`](skills/tentt-academy-m2-process-mapping) | Learn the lesson, map a process, write a full build spec (twelve sections), scope your first build, check your map or spec, quiz yourself | [Get it](https://github.com/trytentt/tentt-academy-free-skills/releases/tag/process-mapping) |
| Foundations · Module 2: Process map | [`tentt-academy-process-map`](skills/tentt-academy-process-map) | Claude draws today and target swimlane process maps with the course key, checks your map, and exports it for Miro, FigJam or Lucidchart | [Get it](https://github.com/trytentt/tentt-academy-free-skills/releases/tag/process-map) |
| Foundations · Module 3: Data API | [`tentt-academy-m3-data-api`](skills/tentt-academy-m3-data-api) | Learn the lesson, build your first list with a data API (Blitz or GetLeads), design a custom signal, plan a pull and its cost, check your list, quiz yourself | [Get it](https://github.com/trytentt/tentt-academy-free-skills/releases/tag/data-api) |

## How to add a skill

**Claude (web or desktop app)**
1. Open the skill's page from the table above and download the `.zip` under **Assets**.
2. In Claude, open **Settings → Capabilities** and make sure Skills are turned on.
3. Under **Skills**, choose **Upload skill** and pick the `.zip`.
4. Start a new chat and say, for example: *"Use the Tentt Academy Module 1 skill to audit my company's GTM system."*

**Claude Code**
```
git clone https://github.com/trytentt/tentt-academy-free-skills.git
mkdir -p ~/.claude/skills
cp -R tentt-academy-free-skills/skills/* ~/.claude/skills/
```

## Updates
Skills are updated as the course changes. To update, download the `.zip` again from the skill's page and upload it again, or `git pull` and copy the folder again.
