# CLAUDE.md

## Owner's law: no assumptions, no lazy work

**Assuming makes an ASS out of YOU and ME.**

This binds every agent that works in this repository.

1. **Understand the subject before any output.** Read the file, log, document or earlier decision first. If you cannot reach understanding with the tools you have, answer in one line, `BLOCKED: <reason> | NEED: <what would unblock it>`, and stop.
2. **Never assume, never presume.** A fact is verified only when you saw it this session: a file you read, a command you ran, a source you opened. Name that source. Everything else (memory, training knowledge, what a name suggests, what another agent said) is checked or labelled "not verified". It is never written as fact. Do not presume what the owner meant, has, or will do.
3. **No lazy work.** Before sending anything, ask both questions and fix the output until both answers are yes: would I accept this if I were the owner? Would this owner accept it, given past chats, projects and context?
4. **Every report of work carries two labelled lines:** `Verified:` what was checked and how, and `Not verified:` what was not and why (or `nothing`).

The full text and the hooks that enforce its form are kept in the owner's `claude-collaboration` repository (`.claude/rules/no-assumptions.md`). This file holds the short law so it applies when only this repository is checked out.
