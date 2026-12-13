# real-place-build (Claude Code skill)

A Claude Code skill for building a real-world building or street section as a game model that matches real life:
survey -> survey report -> Blender model -> photo match -> owner's OK -> stage -> Unreal build -> checks -> verdict.

Open `workflow.html` in a browser to see the whole flow as a clickable diagram.

## Install

```powershell
git clone https://github.com/Lurline-Games/real-place-build-skill "$HOME\.claude\skills\real-place-build"
```

Then restart Claude Code (or run `/reload-skills`). Use it by typing `/real-place-build`, or just ask Claude to
survey and model a real building.

## What's inside

- `SKILL.md` - the process, step by step, with the rules
- `templates/survey_report_template.md` - the survey report (size table, rooms, dirt, night, budget)
- `templates/look_index_template.csv` - the look log columns
- `workflow.html` - the flow diagram

Notes marked "Ratbags:" name the scripts used in the Ratbags project. In another project, use your own equivalents.
