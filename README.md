# agent-config

Config, skills and prompts for the coding agents I use. Agent-agnostic at the top level; anything
specific to one agent nests under a folder named for it.

```
claude/
  CLAUDE.md               symlinked to ~/.claude/CLAUDE.md
  rules/                  symlinked to ~/.claude/rules
  statusline.sh           status line, run in place from ~/.claude/settings.json
  skills/                 symlinked into ~/.claude/skills/
    obsidian-plan/hooks/  plan-notes-policy.sh, the SessionStart hook wired up in
                          ~/.claude/settings.json, plus a .ps1 twin for machines with no bash
    utility/              skills other skills use, not ones I invoke; each still links flat
                          into ~/.claude/skills/
```

## Setup on a new machine

Link the config into `~/.claude`. Claude Code follows symlinks, so everything stays editable in
place here and is picked up from `~/.claude`.

macOS and Linux:

```sh
ln -s ~/.agent-config/claude/CLAUDE.md ~/.claude/CLAUDE.md
ln -s ~/.agent-config/claude/rules ~/.claude/rules
ln -s ~/.agent-config/claude/skills/tars ~/.claude/skills/tars
ln -s ~/.agent-config/claude/skills/bishop ~/.claude/skills/bishop
ln -s ~/.agent-config/claude/skills/wopr ~/.claude/skills/wopr
ln -s ~/.agent-config/claude/skills/obsidian-plan ~/.claude/skills/obsidian-plan
ln -s ~/.agent-config/claude/skills/review-pr ~/.claude/skills/review-pr
ln -s ~/.agent-config/claude/skills/utility/mermaid-note-diagrams ~/.claude/skills/mermaid-note-diagrams
```

Windows, in a shell with Developer Mode on or running elevated:

```powershell
New-Item -ItemType SymbolicLink -Path $HOME\.claude\CLAUDE.md -Target $HOME\.agent-config\claude\CLAUDE.md
New-Item -ItemType SymbolicLink -Path $HOME\.claude\rules -Target $HOME\.agent-config\claude\rules
New-Item -ItemType SymbolicLink -Path $HOME\.claude\skills\tars -Target $HOME\.agent-config\claude\skills\tars
New-Item -ItemType SymbolicLink -Path $HOME\.claude\skills\bishop -Target $HOME\.agent-config\claude\skills\bishop
New-Item -ItemType SymbolicLink -Path $HOME\.claude\skills\wopr -Target $HOME\.agent-config\claude\skills\wopr
New-Item -ItemType SymbolicLink -Path $HOME\.claude\skills\obsidian-plan -Target $HOME\.agent-config\claude\skills\obsidian-plan
New-Item -ItemType SymbolicLink -Path $HOME\.claude\skills\review-pr -Target $HOME\.agent-config\claude\skills\review-pr
New-Item -ItemType SymbolicLink -Path $HOME\.claude\skills\mermaid-note-diagrams -Target $HOME\.agent-config\claude\skills\utility\mermaid-note-diagrams
```

### Status line

`claude/statusline.sh` runs in place rather than through a symlink, so it needs only a
`statusLine` entry in `~/.claude/settings.json`. Merge this in:

```json
{
  "statusLine": { "type": "command", "command": "bash ~/.agent-config/claude/statusline.sh" }
}
```

It needs bash 3.2 or later and no other dependencies (no `jq`).

### Enabling plan notes

Plan notes are off until a machine opts in, so a new machine needs nothing here unless you want
them. To turn them on, set the vault root and the `SessionStart` hook in
`~/.claude/settings.json`. That file is not tracked here, which is what keeps the choice
per-machine. Merge these keys into whatever it already contains. `OBSIDIAN_PLAN_DIR` is optional
and defaults to `Projects`; it takes a vault-relative path, and `.` puts the note folders at the
vault root.

macOS and Linux:

```json
{
  "env": { "OBSIDIAN_PLAN_VAULT": "/path/to/vault", "OBSIDIAN_PLAN_DIR": "Projects" },
  "hooks": {
    "SessionStart": [
      { "hooks": [ { "type": "command", "command": "bash ~/.agent-config/claude/skills/obsidian-plan/hooks/plan-notes-policy.sh" } ] }
    ]
  }
}
```

Windows, using the PowerShell twin. The two scripts emit equivalent JSON, so nothing else differs:

```json
{
  "env": { "OBSIDIAN_PLAN_VAULT": "C:\\Users\\me\\Notes", "OBSIDIAN_PLAN_DIR": "Projects" },
  "hooks": {
    "SessionStart": [
      { "hooks": [ { "type": "command", "shell": "powershell", "command": "& \"$HOME/.agent-config/claude/skills/obsidian-plan/hooks/plan-notes-policy.ps1\"" } ] }
    ]
  }
}
```

There is no platform matcher for hooks and none is needed: `~/.claude/settings.json` is already
per-machine, so each machine names the script it can run and neither script knows the other exists.

If the hook does not fire on Windows, the likely cause is shell selection, since Claude Code routes
a `command` through Git Bash when present and PowerShell otherwise. Skip the shell entirely with the
`args` form, which spawns the interpreter directly with no shell and no path expansion. It needs an
absolute path, which is no burden in a per-machine file:

```json
{
  "type": "command",
  "command": "pwsh",
  "args": ["-NoProfile", "-File", "C:\\Users\\me\\.agent-config\\claude\\skills\\obsidian-plan\\hooks\\plan-notes-policy.ps1"]
}
```

## CLAUDE.md

`claude/CLAUDE.md` holds my global instructions for every project: tone, scripting and
documentation preferences, commit-trailer and Artifact rules, and how the Obsidian plan notes are
triggered. The conventions live in the `obsidian-plan` skill.

Plan notes are opt-in per machine and off by default. `OBSIDIAN_PLAN_VAULT` names my vault and is
the opt-in; without it nothing is written and nothing is offered. Optional `OBSIDIAN_PLAN_DIR`
names the folder within it that holds the note folders, defaulting to `Projects`.
`plan-notes-policy.sh` runs on `SessionStart` and tells Claude which way this machine is set, so
the policy arrives on its own rather than depending on Claude to go looking for it.

## Skills

| Skill | What it does |
|---|---|
| `claude/skills/tars` | Pairing mode. I write the code; Claude scopes it into task cards, verifies each one, argues on merit, and owns the docs. Invoked as `/tars`. |
| `claude/skills/bishop` | Pairing mode, inverted. Claude writes the code in small reviewed batches, one logical change at a time, naming the judgment call it made and stopping for my check before the next. Invoked as `/bishop`. |
| `claude/skills/wopr` | Design phase for a whole effort, before bishop or tars write code. Triage asks what could get reviewed code thrown away; when something turns up, Claude drafts questions for me to send, spikes the unknowns outside the repo, and has a fresh subagent review the design before I accept it. Invoked as `/wopr`. |
| `claude/skills/obsidian-plan` | Conventions for the per-ticket and per-project plan notes in my Obsidian vault. Off unless `OBSIDIAN_PLAN_VAULT` is set. |
| `claude/skills/utility/mermaid-note-diagrams` | How to draw Mermaid diagrams in plan notes and design documents, with a script that previews them at Obsidian's Mermaid version. Used by wopr and obsidian-plan; not for diagrams meant for other people. |
