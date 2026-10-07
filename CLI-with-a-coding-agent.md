# Using calliope-cli with a coding agent

This page is the source for the [GitHub wiki](https://github.com/benjiyaya/Calliope/wiki/CLI-with-a-coding-agent).

`calliope-cli` lets OpenCode, Cursor, or any other coding agent write **finished text** into a Calliope project: the novel, story beats, cast, screenplay scenes, shot clips, and continuity requirements. Image and video generation stay in the web app. So does deleting a project.

The agent does the writing. Calliope stores it and renders it. The CLI never calls Calliope's LLM.

## What you need

- This Calliope checkout, with the backend installed (`calliope-backend\.venv`). `calliope-cli.bat` at the repo root uses that Python.
- The app can be open while the agent writes. The bat finds the database from its own location, so the agent and the web UI share one database even when the agent's working directory is somewhere else.
- The command is **not on PATH**. A bare `calliope-cli` fails with "not recognized". The entry point is `calliope-cli.bat`.

If the agent is working inside this repo, it can run `.\calliope-cli.bat` from the repo root. If it is working in another folder (a novel, another skill's output), give it the full path once, for example `E:\Calliope\calliope-cli.bat`. After that it should keep using that path.

Use the checkout that the running app was started from. A second copy of the repo has a second database.

## Install the skill

The instructions the agent should follow are already in the repo:

`calliope-backend/skills_opencode/calliope/SKILL.md`

Copy that file once. Do not rewrite it. When the repo updates the skill, copy it again.

**OpenCode** — skills root is `~/.agents/skills/`:

```text
%USERPROFILE%\.agents\skills\calliope\SKILL.md
```

**Cursor** — user skills are picked up in every project:

```text
%USERPROFILE%\.cursor\skills\calliope\SKILL.md
```

To keep the skill inside this repo only, use `.cursor/skills/calliope/SKILL.md` in the Calliope checkout instead.

Start a new chat after copying. The skill loads when you talk about writing Calliope content, not when you ask it to generate a picture.

## What to say

You describe the goal. The agent is supposed to look up the payload shape, fingerprint the project, and write. You do not have to name the commands.

**Put a novel in, then fill the board**

> Read `novel.txt` and put it into Calliope as a new project called 灯笼. Then write the beats, cast, script, and clips from the novel.

**Drop another skill's storyboard into an existing project**

> The storyboard in `beats.md` is for the Calliope project 灯笼. Write those beats in, and register the characters who appear.

**Revise one part**

> Update the continuity requirements for project 7 from `requirements.md`.

When `plan next` reports that the board is ready to render, stop the agent and generate images and video in the web UI.

## What the agent does

The skill locks this order. The agent should not invent a shorter one.

1. `project list` to find the project, or `project create` for a new one.
2. `plan next` to see the next missing piece: beats, then cast, then script, then clips, then continuity.
3. `schema show` for that step, then `schema validate` on the JSON file it is about to send.
4. `project hash`, then the write with `--expect-hash` from that hash.
5. Read the result back (`story order` after beats). Ask `plan next` again.

`--expect-hash` is compared inside the write. If you edit the same project in the web UI while the agent is working, the write comes back **exit 3**. That means the agent must read again and merge onto what is there now. Sending the same file a second time is the wrong retry.

Exit **2** means the JSON shape is wrong (unknown character, `closeup` instead of `closeUp`, dialogue line numbers as a string). The agent fixes its conversion. There is no switch that relaxes the check.

A novel always goes in through `--idea-file` (or `--file` for a JSON payload). Do not paste a multi-line novel onto the command line. On Windows the line breaks at the first newline, the rest of the command disappears, and the exit code is still 0.

## Two starting points

**The novel is the source.** `project create --idea-file novel.txt --ingest-mode external` stores the full text in the project's story idea. The in-app **Draft storyline** and **Regenerate Script** buttons refuse an idea longer than 2,000 characters, because one LLM call cannot hold a novel and will quietly ignore it. On an externally authored project those two buttons are hidden and replaced with a short explanation. **Break into shots** stays; it does not read the novel.

**Another skill already made the storyboard, character cards, or shot list.** The novel is optional. The agent converts that artifact into Calliope's shape (`schema show`) and writes the tables. Upstream markdown or JSON is not a Calliope payload until that conversion is done.

`plan next` only looks at how many beats, characters, scenes, and clips exist. It does not read the novel. You can skip storing the full text when another skill already did the adaptation.

## What it will not do

These are not settings.

- It cannot delete a project. Delete in the web UI. That also removes the project's CLI audit log.
- It cannot call a model, summarise, or "improve" the text. It stores the text the agent gives it.
- It cannot generate or attach images and video. Reference images, workflows, and renders stay in the app.
- It will not accept a field it does not know. A typo is an error, not a field that gets dropped.

## If the agent says the command failed

| Exit | Meaning | What to tell the agent |
|---|---|---|
| 2 | The JSON does not match the schema | Fix the file. Run `schema validate` before writing again. |
| 3 | You or the app changed that table after the agent read it | Read the project again and rewrite on top of the new rows. |
| 4 | That project or row id does not exist | Run `project list` and use the id it prints. |
| 5 | A policy refusal | Stop. Do not look for a flag that overrides it. |

`calliope-cli.bat --help` lists the groups: `project`, `story`, `cast`, `script`, `clips`, `context`, `shots`, `plan`, `log`, `schema`. `schema show story append` prints the exact JSON for one write.
