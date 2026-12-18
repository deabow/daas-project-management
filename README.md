# DaaS — Project Management

This repository is the management and documentation space for the DaaS graduation project.
It is separate from the code repository, which will be created later. No project code lives here.

## What is in here

- `CONTEXT.md` — the shared summary of the project: what it is, who is on the team, the decisions taken, what is still open, and the terminology. Read it first, and put it at the top of any prompt you give an LLM.
- `docs/` — source documents the team works from, such as `docs/trapify-chat-summary.md` (the project-chat summary).
- `updates/` — one short written update per person per work session, so the team can see who reached what.
- `team/` — one folder per team member, for the files that person owns (drafts, notes, documents).
- `INSTRUCTIONS.md` — the rules everyone follows: how to write an update, where files go, what must never be committed, and where team decisions are recorded.

## Team

| # | Name | Student ID | Folder |
|---|------|------------|--------|
| 1 | Mina Maher | 2301264 | `team/mina-maher/` |
| 2 | Mina Henen | 2301263 | `team/mina-henen/` |
| 3 | Dina Wageeh Ibrahim | 2301091 | `team/dina-wageeh-ibrahim/` |
| 4 | Mai Muhammed Muhammed Ali | 2301260 | `team/mai-muhammed-ali/` |
| 5 | Somia Mohamed Ali | 2301115 | `team/somia-mohamed-ali/` |
| 6 | Omnia Ibrahim Abdelghafar Elzak | 2301058 | `team/omnia-elzak/` |
| 7 | Mohamed Tarek Atallah | 2301197 | `team/mohamed-tarek-atallah/` |

## How each person uses this repo

1. **Read first.** Open `CONTEXT.md`, then `updates/`, and read the latest update from each person.
2. **Write one update after each work session.** Copy `updates/TEMPLATE.md` into the current month folder, name the file `YYYY-MM-DD-your-name.md`, and fill it in. Keep it short and specific.
3. **Put your files in your own folder** under `team/`. Do not edit another person's folder; message them instead.
4. **Agreed decisions go in `INSTRUCTIONS.md`** before anyone relies on them, and are summarized in `CONTEXT.md`.
5. **Never commit** secrets, passwords, keys, or real data. The full list is in `INSTRUCTIONS.md`.

This repository does not track what has actually been built on its own: that comes only from the updates people write. The shared summary in `CONTEXT.md` is built from the team's own summary and from those updates.
