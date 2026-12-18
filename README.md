# Sane skills

Agent skills that make coding with AI fun again. Get your sanity back.

## Skills

- **sane-steps**: write code with AI one small step at a time.
  `/sane-steps plan <task>` makes a plan. `/sane-steps next` does one step, then stops,
  so you can read the code and give feedback before the next one.

- **sane-diff**: review a pull request with a diff you can actually follow.
  `/sane-diff 482` (or a PR URL, or nothing for the current branch) builds a review page:
  - changes grouped into **stories**, one behavior change each, across files
  - every changed line **colored by how much attention it needs**:
    important, attention, supporting, tests, other
  - a **one-line explanation** above each block, with more on click
  - a **map** of which story touches which file, and by-file and by-story views
  - **big PRs** are split into groups automatically; `/sane-diff next` reviews the next one

  `/sane-diff sec` adds a separate security, logic and performance pass.
  Each finding gets a score, and only the serious ones are shown.

  sane-diff only reads the PR: it never runs its code and never posts to GitHub.
  It needs `git`, Python 3, and the GitHub CLI (`gh`) for PRs.

- **sane-explain**: understand code in a stack you don't know.
  `/sane-explain` explains pasted code, your editor selection, or the open file:
  what it does, step by step, and the syntax and idioms that are new to you.
  `/sane-explain full` goes through the code line by line.
  It answers fast from what the model already knows, and checks docs only if you ask.

## Install

The easiest way is the [`skills`](https://github.com/vercel-labs/skills) CLI. It needs **Node.js 22.20 or newer**.

Install all skills for your user globally:

```
npx skills add getlittletech/skills -g
```

It asks which agents to install for. To skip the questions, name the agent and add `--yes`:

```
npx skills add getlittletech/skills -g -a codex --yes
npx skills add getlittletech/skills -g -a claude-code --yes
```

Only some skills:

```
npx skills add getlittletech/skills --skill sane-steps --skill sane-explain -g
```

Only for one project: run the command from the project root without `-g`.
The skills then go into the project, so you can commit them and share them with your team.

Useful extras:

```
npx skills add getlittletech/skills --list   # see the skills in this repo
npx skills ls -g                            # see what you have installed, and where
npx skills update -g                        # get the latest versions
npx skills remove sane-explain -g           # remove a skill
```

### Without the CLI

Copy the folders from `skills/` into your agent's skills folder, for example:

    ~/.agents/skills/sane-steps/SKILL.md
    ~/.agents/skills/sane-diff/SKILL.md
    ~/.agents/skills/sane-explain/SKILL.md

Copy the whole `sane-diff` folder, including its `scripts` folder.

## License

MIT