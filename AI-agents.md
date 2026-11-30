# AI agents

Capsa comes with skills for coding agents. The agent learns the rules of Capability Slice Architecture and the API of Capsa, and four commands let it add Capsa to a project, move a screen to it, write a new screen, or review code against the rules. The skills follow the Agent Skills standard, so Claude Code, OpenCode, Codex, Gemini CLI, Cursor, and Cursor CLI read them.

## Start with one line

Give your agent this prompt in the root of your project:

```text
Add Capsa to this project: follow https://raw.githubusercontent.com/MairwunNx/Capsa/master/SETUP.md
```

<a href="https://cursor.com/link/prompt?text=Add%20Capsa%20to%20this%20project%3A%20follow%20https%3A%2F%2Fraw.githubusercontent.com%2FMairwunNx%2FCapsa%2Fmaster%2FSETUP.md"><img alt="Open in Cursor" src="https://img.shields.io/badge/Open%20in-Cursor-000000?logo=cursor&logoColor=white"></a>

The agent reads `capsa-setup` from GitHub and follows it: it finds the newest version of Capsa, adds it to your build, installs the skills for your harness, and adds one line to your instructions file for agents. It shows you each change to a file before it makes it. At the end it offers to move your first screen.

In a terminal, pass the prompt straight to the agent: `claude "…"`, `codex "…"`, `gemini -i "…"`, `opencode --prompt "…"`, or `agent "…"` for Cursor CLI.

## The skills

| Skill | What it does |
|---|---|
| `capsa` | The knowledge: concepts, rules, the API, tests, recipes, and common mistakes. The agent loads it on its own when it works on a Capsa screen |
| `capsa-setup` | Adds Capsa to a project: the dependencies, the skills, and a line in `AGENTS.md`, `CLAUDE.md`, or `GEMINI.md` |
| `capsa-migrate` | Moves a screen, or a part of it, to Capsa without changing what it does. The old screen stays next to the new one behind a switch |
| `capsa-new` | Writes a new screen or a new capability from scratch, with its tests |
| `capsa-review` | Checks code, a diff, or a branch against the rules of CSA and lists each violation with its file and line |

Each command first checks that the project builds with Gradle and Kotlin. On another platform it says so and stops. Before a big change, `capsa-migrate` and `capsa-new` show a plan. When you name no host and the module uses Compose, they ask for one. `capsa-migrate` lists the bugs it found in your old code and fixes none of them without asking.

## Install the skills

`capsa-setup` installs them for you. To install them yourself, pick one of three ways. Each brings the same five skills.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/images/install-dark.svg">
  <img alt="Three ways to install the skills of Capsa: the Claude Code plugin, npx skills add into .agents/skills, or a copy of the folders. Each way brings the same five skills: capsa, capsa-setup, capsa-migrate, capsa-new, and capsa-review" src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/images/install-light.svg">
</picture>

### 1. The Claude Code plugin

```sh
claude plugin install capsa --marketplace MairwunNx/Capsa
```

The plugin lives outside your project and follows `master` of Capsa. Claude Code before 2.1.275 has no `--marketplace`, so it takes two commands: `claude plugin marketplace add MairwunNx/Capsa`, then `claude plugin install capsa@capsa`.

### 2. `npx skills` for the other harnesses

```sh
npx skills add MairwunNx/Capsa/plugins/capsa/skills
```

It puts the skills into `.agents/skills/` of your project. Keep the path in the command: without it, `npx skills` also takes a skill that Capsa uses for its own maintenance. When it asks for the agents and Claude Code already has the plugin, leave Claude Code out.

Without Node.js, the script of Capsa does the same from the newest release:

```sh
curl -fsSL https://raw.githubusercontent.com/MairwunNx/Capsa/master/tools/install-skills.sh | sh -s -- --agents
```

Without `--agents` the script fills `.claude/skills/`, for Claude Code without the plugin. `--global` installs into your home folder instead of the project, `--version X.Y.Z` takes the skills of an older release, and `--help` lists the rest.

### 3. A copy of the folders

Clone [MairwunNx/Capsa](https://github.com/MairwunNx/Capsa) and copy the folders of `plugins/capsa/skills/` into the skills folder of your harness:

```sh
cp -R plugins/capsa/skills/* /path/to/your/project/.agents/skills/
```

### Gemini CLI

Install with `npx skills` or the script with `--agents`, as above: Gemini CLI reads `.agents/skills/`. Its own `gemini skills install` with the URL of the repository fails in Gemini CLI 0.70 on its git settings, so don’t use it for Capsa.

### One folder per project

OpenCode and Cursor read both `.claude/skills/` and `.agents/skills/`. When both folders hold the skills, OpenCode warns about every name, and Cursor may load each skill twice. When your team uses Claude Code and another harness, give Claude Code the plugin and the others `.agents/skills/`: the plugin lives outside the project, so nothing doubles.

## Each harness

| Harness | Skills of the project | Skills for you alone | How to call a command |
|---|---|---|---|
| Claude Code | The plugin, or `.claude/skills/` | `~/.claude/skills/` | `/capsa:capsa-setup` with the plugin, `/capsa-setup` from a folder |
| OpenCode | `.agents/skills/` | `~/.agents/skills/` | `/capsa-setup`. Without the TUI: `opencode run --command capsa-setup "…"` |
| Codex | `.agents/skills/` | `~/.agents/skills/` | `$capsa-setup`, or pick it in `/skills` |
| Gemini CLI | `.agents/skills/` | `~/.agents/skills/` | No slash command: ask by name, “use the capsa-setup skill to …”. Gemini asks to activate the skill |
| Cursor and Cursor CLI | `.agents/skills/` | `~/.agents/skills/` | `/capsa-setup`. Without the TUI: `agent -p "/capsa-setup …"` |

The same goes for `capsa-migrate`, `capsa-new`, and `capsa-review`. Nobody calls `capsa` itself: the agent loads it when it needs it.

## What to ask

Write what you want after the command, as you would to a colleague. Each command asks for what you left out.

```text
/capsa:capsa-setup add Capsa to :feature:search and :feature:profile
/capsa:capsa-migrate the search screen in :feature:search, depth A, CapsaViewModel, keep the layout
/capsa:capsa-new a timer screen on rememberCapsa: start, pause, reset, and a sound at zero
/capsa:capsa-review the diff of this branch
```

The examples use the names of the Claude Code plugin. In another harness, call them as the table above shows.

`capsa-migrate` moves a screen at one of three depths: **A** moves only the logic and keeps the UI with the same models, **B** adds models of its own for the screen, and **C** rewrites the layout too, only when you ask. Without a depth it takes A. [Migrating a screen](Migrating-a-screen) walks through depth A by hand.

## The line in your instructions

`capsa-setup` adds one line to the instructions file your project already has, so every agent that opens the project loads the skill before it touches a screen:

```markdown
- Screens on Capsa follow Capability Slice Architecture: load the `capsa` skill before you write, change, or review them.
```

It writes to `AGENTS.md`, `CLAUDE.md`, or `GEMINI.md`, whichever the project uses, and creates a new file only when you agree.

## Read next

[SETUP.md](https://github.com/MairwunNx/Capsa/blob/master/SETUP.md) shows how to try a local build of Capsa with your agent. [Installation](Installation) adds Capsa to a build by hand.
