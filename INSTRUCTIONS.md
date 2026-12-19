# Rules

Short version: read `CONTEXT.md` first, write small updates often, keep your files in your own folder, never commit secrets, and record team decisions here before relying on them.

## Start here

1. **Read `CONTEXT.md` before any work on the project.** It is the shared summary: what the project is, who is on the team, and what is agreed so far.
2. **Put that summary at the top of any prompt you give an LLM** — ChatGPT, Claude, Copilot, or any other. Paste the content of `CONTEXT.md` first, then your own request. Without it the model answers from nothing and you spend the time correcting it.
3. **When you finish work, write your update in `updates/` and update `CONTEXT.md` with whatever changed**: a new decision, a new stage, a change in what is built. Keep the change short; the detail stays in your update file.
4. **Work in the thesis template's order.** The GRAD I submission is the thesis in `docs/thesis/`, and everything the team writes goes into it. Open `docs/thesis/coverage-map.md`, take the section you own, and write it under the template's own headings and numbering. Say in your update which template section you moved.

## 1. How to write an update

- One update per person per work session. Not one per team, and not one for the whole week.
- Copy `updates/TEMPLATE.md` to `updates/YYYY-MM/YYYY-MM-DD-your-name.md`. The month folder is the month the work happened; create a new one when the month changes (for example `updates/2027-01/`).
- Fill in every field. If a field does not apply, write `—` instead of deleting the line.
- The **Summary** field at the top is what gets copied into `CONTEXT.md`. Write it for someone who has not read your update: one or two lines, what changed that the whole team should know.
- Be specific and short. Name the file, the page, the section, the tool. "Worked on the report" is not an update; "wrote section C, chosen components, 2 pages" is.
- Write it the same day. An update written a week later is worth much less to the team.
- Never edit someone else's update. Write your own file instead.

## 2. Where files go

- `team/<your-name>/` — everything you own: drafts, notes, screenshots, exported documents. Only you edit this folder; everyone can read it.
- `updates/YYYY-MM/` — your update files, and nothing else.
- If a document needs to be edited by more than one person, say so in your update and let the team decide where it lives. Record that decision here.
- File names: lowercase, words joined with dashes, no spaces, keep the real extension. `section-c-draft.docx`, not `Section C final FINAL.docx`.
- Prefer linking to large files (shared drive) over committing them. The repo is for text and small documents.

## 3. What must never be committed

- Passwords, passcodes, API keys, tokens, SSH keys, `.env` files, connection strings, database credentials.
- Real data of any kind: real captured traffic, real IP addresses, real emails or usernames of other people, personal data, or any data belonging to the university or a third party. Use data you generated in the lab, and anonymize anything you have to show (`192.0.2.x`, `example.com`).
- Documents the supervisor or the university shared privately and did not ask you to distribute.
- Anything you are unsure about. Ask in the team chat before you commit it. Removing a secret in a later commit does not remove it from the history.

## 4. Decisions

- Any rule, naming choice, tool choice or scope decision the team agrees on is written in this file first, with its date, before anyone relies on it. Then the same decision is summarized in `CONTEXT.md`.
- Format: `## YYYY-MM-DD — <decision>` followed by one or two lines: what was decided and who agreed.
- If you disagree with a recorded decision, raise it in the team chat. Do not edit the decision line: add a new dated line that says what it replaces.

## 5. Commits

- Commit to the `main` branch. Small commits, and the message says what changed.
- If two people are about to change the same file, agree first in the team chat.
