# Tentt Academy · Free skills

Free Claude skills from [Tentt Academy](https://trytentt.com), the course that teaches you to build a full go-to-market system, end to end, and consult on one.

Each skill goes with one module of the course. Add it to Claude and you can ask it about the lesson, use it to audit a GTM system, and test yourself.

## Skills

| Module | Skill | What it does | Download |
|---|---|---|---|
| Foundations · Module 1: What GTM engineering is, and the build loop | [`tentt-academy-m1-gtm-audit`](skills/tentt-academy-m1-gtm-audit) | Learn the lesson, audit any GTM system across the six layers (Data, Intelligence, Orchestration, Channels, System of record, Measurement), find the biggest leak and plan the build order, check your audit, quiz yourself, see what's in the course | [Download .zip](https://github.com/trytentt/tentt-academy-free-skills/releases/download/module-1/tentt-academy-m1-gtm-audit.zip) |
| Foundations · Module 2: Process mapping and scoping a build | [`tentt-academy-m2-process-mapping`](skills/tentt-academy-m2-process-mapping) | Learn the lesson, map a process, write a full build spec (twelve sections), scope your first build, check your map or spec, quiz yourself | [Download .zip](https://github.com/trytentt/tentt-academy-free-skills/releases/download/module-2/tentt-academy-m2-process-mapping.zip) |
| Foundations · Module 2: Process map | [`tentt-academy-process-map`](skills/tentt-academy-process-map) | Claude draws today and target swimlane process maps with the course key, checks your map, and exports it for Miro, FigJam or Lucidchart | [Download .zip](https://github.com/trytentt/tentt-academy-free-skills/releases/download/module-2/tentt-academy-process-map.zip) |

## How to add a skill

**Claude (web or desktop app)**
1. Download the skill's `.zip` from the table above.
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
Skills are updated as the course changes. To update, download the latest `.zip` and upload it again, or `git pull` and copy the folder again.
