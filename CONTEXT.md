# Context — DaaS project (Trapify)

Read this file before any work on the project, and put it at the top of any prompt you give an LLM.
When something changes, update this file (see `INSTRUCTIONS.md`, "Start here").

Everything below comes from `docs/trapify-chat-summary.md` — the project-chat summary received 2026-12-18, which is the only official record of the project's state the team has — plus the team roster. That summary is cut off mid-sentence, so the rest of that conversation is missing. Where the summary says "Not recorded", it stays "Not recorded" here. The one line about the current stage is a direct note from Mohamed, dated 19 December 2026, and says so where it appears. The section on the thesis submission describes the university's own template, which the team must follow; it says nothing about what the project has built.

## Overview

- **Name:** Trapify — AI-Driven Low-Latency, Cost-Efficient Adaptive Deception Platform.
- **What it is:** a graduation project to build an adaptive cyber-deception platform (SSH adaptive deception platform) that is low-cost and low-latency.
- **Architecture:** a decoupled two-plane architecture (Decoupled Two-Plane Architecture) that combines a hybrid real-time interaction plane (smart routing + Fast Path + Local Quantized SLM + Unified State Store) with an asynchronous analysis and triage plane (Tier-1 and Tier-2 + Adaptive Lure Injection + SIEM + Passive Canary Tokens).
- **Standards it is tied to:** MITRE ATT&CK, MITRE D3FEND, NIST SP 800-53 (SC-26).
- **Outputs the summary lists:** academic documentation (GRAD I / Thesis Report), an application proposal to the Innovators and Talented Care Fund (ISF), and the identification card for the "From University to the Job Market" initiative.

## Who the team is

| # | Name | Student ID | Folder |
|---|------|------------|--------|
| 1 | Mina Maher | 2301264 | `team/mina-maher/` |
| 2 | Mina Henen | 2301263 | `team/mina-henen/` |
| 3 | Dina Wageeh Ibrahim | 2301091 | `team/dina-wageeh-ibrahim/` |
| 4 | Mai Muhammed Muhammed Ali | 2301260 | `team/mai-muhammed-ali/` |
| 5 | Somia Mohamed Ali | 2301115 | `team/somia-mohamed-ali/` |
| 6 | Omnia Ibrahim Abdelghafar Elzak | 2301058 | `team/omnia-elzak/` |
| 7 | Mohamed Tarek Atallah | 2301197 | `team/mohamed-tarek-atallah/` |

## Decisions taken

From the summary. It records who raised each decision and who approved it, and no dates for any of them ("Not recorded").

- **Mandatory Reference & Evidence Policy (Zero Hallucination Rule):** every team member gives real, documented references — official documentation / repositories plus at least 2–3 peer-reviewed papers from 2024–2026 in IEEE format, with every URL/DOI checked by hand. Raised by Mina Maher; wording drafted by the assistant. Date: Not recorded.
- **Task distribution:** tasks are sent out to the team members. Confirmed by Mina Maher. Date: Not recorded.
- **Wazuh as the project's SIEM**, with the three-way comparison table (Wazuh vs. Elastic Security vs. Graylog Open). The assistant recommended Wazuh and the comparison; Mina Maher approved it. Date: Not recorded.
- **A Custom Self-Hosted HTTP/DNS Webhook Listener** as the Passive Tracking / Honeytokens tool for the MVP, with its comparison table (Custom HTTP/DNS Webhook Listener vs. Thinkst Canarytokens vs. OpenCanary). Recommended by the assistant after discussion and research; approved by Mina Maher. Date: Not recorded. Recorded conflict: earlier in the same chat, Thinkst Canarytokens (or a custom self-hosted HTTP/DNS webhook listener for fully offline VMware lab demos) was suggested first; the custom listener was adopted later as the primary MVP choice, backed by the Thinkst self-hosted pattern for production.
- **A short PDF report of Mina Maher's comparisons** (`mina_maher_phase1_report.pdf`), then updated with real research links. Requested by Mina Maher. Date: Not recorded.
- **The name `Trapify`** adopted on the identification card. Mina Maher: "سمي المشروع trapify". Date: Not recorded.
- **One reference Markdown file for the project** (`trapify_master_documentation.md`) gathering the full project details without Discord details. Requested by Mina Maher. Date: Not recorded.

## Open items

From the summary. None of these is decided.

- **Diagrams:** how many people draw them (keep 3 — Mina Maher, Dina Wageeh, Mina Henen — or reduce to 2) and one drawing tool (`draw.io` or `Mermaid.js`). Not decided.
- **Honey-Tokens comparison:** moving it from Mina Maher to Omnia, or compensating in the thesis writing. Raised as an option; Mina Maher did the comparison himself and no final decision on compensation is recorded.
- **Mermaid diagrams:** whether `Initial System Block Diagram` and `System Operational Flowchart` are adopted as they are or converted to finished images. Not decided.
- **ISF proposal form**, all Not recorded: the academic supervisor's name and title; email and phone for all seven members; the announced support ceiling and the estimated budget in EGP (components and materials, technical services / testing / software, other items, total requested); the delivery format (a ready `.docx` or copying into the template).
- **Identification card** (`Trapify_AR.png`, `Trapify_EN.png`): the project code and approved number (replacing `GP-2027-001` and `GP 01 | 01`) — Not recorded; the academic supervisor's name in Arabic and English with title — Not recorded; confirming the full name and English spelling of 4 members (`محمد طارق عطالله`, `دينا وجيه إبراهيم`, `سمية محمد علي`, `أمنية إبراهيم عبد الغفار الزق`); confirming `عبدالفاتح` vs `عبدالفتاح` for Mina Maher, and whether `Ali` is added in `Mai Mohamed Mohamed`; confirming the academic year (`2026 | 2027` or `2025 | 2026`), the subtitle, the `Technologies Used` list and the `Readiness Stage` text; producing the final images at 1920 × 1080.
- **The rest of the team's deliverables and the final stack:** hardware comparisons, honeypot, AI runtimes / SLMs / guardrails, Tier-1 / Tier-2, adaptive lure, flowcharts — none recorded yet.
- **GRAD II demo environment:** the whole system on one machine (e.g. a 32 GB RAM laptop) or Plane 2 separated onto another machine / VM. Not decided.
- **Discrepancies recorded in the chat with no resolution:**
  - Wazuh RAM requirements appear as three different values: `~4–8 GB RAM` (single-node), `8–16 GB RAM (single-node)`, and `4 to 6 GB RAM` after tuning.
  - Thinkst Canary commercial prices appear twice: `~$7,500 per year for 5 devices`, and `about $5,000–$7,500 per year`.
  - Mai's name appears both as `مي عاشور` and as `مي محمد محمد علي` (`Mai Mohamed Mohamed`).
  - The project name appears in the ISF draft as `AI-Driven Low-Latency, Cost-Efficient Adaptive Deception Platform`, with `Trapify` adopted later.

## Numbers the summary states

These are the figures the summary lists as design targets. No measurements are recorded anywhere in the repo.

- 80% to 90% less resource consumption and AI call cost.
- Routine commands ~80% (under 10 ms); complex commands ~20%.
- Narrative coherence above 95%.
- Attacker dwell time extended 2.5x–3x compared with static honeypots.
- SIEM time-to-alert under 5 seconds; under 1 second from the custom listener to Wazuh.
- Custom listener: under 50 MB RAM and fewer than 150 lines of code (Python or Node.js/Express).

## Terminology

As the summary uses these terms.

- **Trapify** — the project's adopted name.
- **Decoupled Two-Plane Architecture** — Plane 1 for real-time interaction, Plane 2 for asynchronous analysis and triage.
- **Edge Protection & Cache (Edge Guard & Cache)** — rate limiting and caching.
- **Smart Command Router** — sends each command to the Fast Path or the AI path.
- **Fast Path Execution** — routine commands, ~80%, under 10 ms, zero AI cost.
- **AI Contextual Generation** — complex commands, ~20%, through a Local Quantized SLM (4-bit).
- **Safety Guardrails & Validation** — checks on the generated response.
- **Unified State Store** — an in-memory state store (Redis) shared by both planes.
- **Coherent Shell Response** — the single response the attacker sees.
- **Cowrie** — the SSH honeypot.
- **Tier-1 Fast Behavioral Triage** — fast behavioural triage (LogPrécis, Regex/Sigma).
- **Archive & Log Storage** — storage for trivial-bot traffic.
- **Adaptive Lure Injection** — updates the Unified State Store with fake files and tokens when discovery / probing is detected.
- **Tier-2 Deep Semantic Analysis** — SLM / IOC report for high-risk threats.
- **Module M12: SOC Alerting & External Tracking** — Wazuh SIEM plus the custom self-hosted HTTP/DNS webhook listener (passive canary tokens).
- **SLM** — small language model; the summary specifies a local 4-bit quantized one.
- **ISF** — the Innovators and Talented Care Fund (صندوق رعاية المبتكرين والنوابغ), the funding proposal the team is preparing.
- **GRAD I / GRAD II** — the stages the summary names: GRAD I with the thesis report, and a GRAD II demo environment.

## The thesis submission

The GRAD I submission is the university's thesis template ("07 RST GRAD 1 THESIS TEMPLATE.docx", received 19 December 2026). Work follows that template's section order. The template file itself is not in this repository yet; the two documents below describe it in full.

- `docs/thesis/template-structure.md` — what the template requires, section by section: headings and numbering, the tables and figures each section needs, the word and page guidance, and the formatting the template sets.
- `docs/thesis/coverage-map.md` — every template section against what this repository already has, what is missing, and what blocks it.

Decided about the submission so far: nothing beyond using the template itself. The deadline, the supervisor's name, the academic program name, the approved chapter map and the academic year are all Not Recorded.

## Status

Nothing here states what has actually been built. That comes only from the updates in `updates/`.

- What is built: To be filled from updates
- Current stage: Planning phase — all of the team's work right now is on planning, and the submission it hangs on is the GRAD I thesis written in the university template (`docs/thesis/`). Stated by Mohamed, 19 December 2026.
- What is next: To be filled from updates

## Key dates

- To be filled from updates
