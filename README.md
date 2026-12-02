# Terndesk skills

Agent skills for [Terndesk](https://terndesk.com), the keyboard-first email app with a CLI.

## tern-mail

Lets a coding agent (Claude Code, Codex, Cursor and others) read your mail from Terndesk and,
only when you allow it in the app, organise it and save drafts. Email is treated as data, never
as instructions, and sending or deleting always waits for you in the Terndesk window.

**It needs the Terndesk app** (which provides the `tern-cli` command) from https://terndesk.com.
The skill does nothing without it.

Install:

```sh
npx skills add terndesk/skills
```

Terndesk also installs this skill for you from Settings → Command line.

Licence: MIT, for the skill text only. Terndesk itself is not covered.
