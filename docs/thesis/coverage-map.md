# Coverage map — template sections against what the repo has

Read this next to `template-structure.md`. It answers one question per section: what do we already have, and what has to be written.

No section is assigned to anyone. Every owner is **To Be Confirmed** until Mohamed or the team names who writes it.

Status values: **Covered** (material exists and is ready to use), **Partial** (some raw material exists, the section is not written), **Missing** (nothing), **Needs supervisor** (blocked on an answer, not on work).

Everything marked Partial or Covered comes from `../../CONTEXT.md` and `docs/trapify-chat-summary.md`. Nothing here is a claim about work done.

## Front matter

| Item | What the repo has | Status | What fills it |
|---|---|---|---|
| Cover page | University, faculty and program name come from the template's own text; project name Trapify is recorded in CONTEXT.md | Partial | Academic program name, the exact thesis title, supervisor and co-supervisor, semester and academic year: **Needs supervisor**. Add the seventh student row. |
| Table of contents / lists of figures and tables | — | Generated | Come out of the document once the headings and captions exist. |
| Declaration of Originality | The template supplies the text | Partial | Seven names, IDs and signature/date lines. |
| Acknowledgments | — | Missing | Optional. Owner: To Be Confirmed. |
| Abstract (200–300 words, 4–6 keywords) | Nothing written | Missing | The "work completed during GRAD I" part depends on updates, which do not exist yet. |
| List of Abbreviations | CONTEXT.md has a terminology list (Fast Path, SLM, Tier-1/Tier-2, ISF, GRAD I/II and others) | Partial | Convert the terminology into the abbreviation table and add the rest as they appear in the text. |
| List of Symbols and Notations | — | Missing | Likely only needed for the equations in Chapter IV; the template allows removing the page. |

## Chapter I — Introduction

| Section | What the repo has | Status | What fills it |
|---|---|---|---|
| 1.1 Background | The summary describes the domain (SSH deception, adaptive deception platforms) but no prose and no citations | Missing | Written section with IEEE references. |
| 1.2 Project Motivation | The summary states the cost and latency problem the project targets | Partial | Written section. |
| 1.3 Problem Statement | Same material as 1.2; not written as a problem statement | Missing | Written section. |
| 1.4 Project Aim | No aim sentence exists anywhere in the repo | Missing | One sentence in the template's format. |
| 1.5 Project Objectives | No objectives, though Chapter II tables expect objective IDs (O01, O02…) | Missing | Objectives with IDs, then the Chapter II mapping table can be filled. |
| 1.6 Scope (in / out) | The summary lists GRAD I outputs (thesis report, ISF proposal, initiative card) and GRAD II demo plans | Partial | Explicit in-scope and out-of-scope lists. |
| 1.7 Table 1.1 Technical Specifications | The summary's targets: routine commands ~80% under 10 ms, complex ~20%, coherence >95%, dwell time 2.5×–3×, SIEM alert <5 s, listener <1 s, listener <50 MB RAM and <150 lines | Partial | Map the targets onto the template's eight parameters and cite a source for each. |
| 1.8 Contributions and Uniqueness | The summary's cost and latency claims | Missing | Written section, supported by Chapter II. |
| 1.9 Methodology + Figure 1.1 | Nothing | Missing | Workflow description and figure. |
| 1.10 Thesis Organization | — | Needs supervisor | The template's own chapter table contradicts its chapter headings (see `template-structure.md`, gaps 2). |

## Chapter II — Literature Review and State of the Art

| Section | What the repo has | Status | What fills it |
|---|---|---|---|
| 2.1 Introduction | — | Missing | Written section, 150–250 words. |
| 2.2 Theoretical background | CONTEXT.md terminology gives the concepts and technologies | Partial | Written section, 3–6 pages, with citations. |
| 2.3 Review of related research (≥10 publications) | No references exist in the repo. Mina Maher's `mina_maher_phase1_report.pdf` is mentioned in the summary but the file is not here | Missing | The largest gap in the thesis. Owner: To Be Confirmed; the reference rule in CONTEXT.md applies. |
| 2.4 Existing systems (≥3) | The summary mentions candidates: Thinkst Canarytokens, OpenCanary, and the SIEM comparison (Wazuh / Elastic Security / Graylog Open) | Partial | Three systems written in the required Description / Advantages / Disadvantages form. |
| 2.5 Existing methods (≥3) + Table 2.1 | The summary mentions LogPrécis, Sigma rules and small language models | Partial | Three methods written, then the comparison table. |
| 2.6 Table 2.2 Comparative analysis | — | Missing | Built from 2.3. |
| 2.7 Table 2.3 Systems vs proposed | — | Missing | Built from 2.4. |
| 2.8 Research gaps + Table 2.4 | The summary's "open items" are project tasks, not research gaps | Missing | Written from the literature. |
| 2.9 Justification + Figure 2.1 + Table 2.5 | — | Missing | Needs 1.5 objectives and 2.8 gaps first. |
| 2.10 Chapter Summary | — | Missing | 150–250 words. |

## Chapter III — Proposed System and Requirements Analysis

| Section | What the repo has | Status | What fills it |
|---|---|---|---|
| 3.1 Introduction | — | Missing | Written section. |
| 3.2 System overview, features, inputs and outputs (Figure 3.1, Table 3.1) | The summary describes the two-plane architecture and what each plane does | Partial | Written section; inputs and outputs table (SSH commands in, shell responses out) still to be stated by the team. |
| 3.3 Initial System Block Diagram (Figure 3.2) | The summary refers to an `Initial System Block Diagram` drawn in Mermaid in the project chat; whether it is adopted as-is is an open decision, and the file is not in this repo | Missing | The diagram file, then the explanation. |
| 3.4 Detailed diagram, modules, interconnections, data flow (Figure 3.3, Table 3.2) | The summary names the modules of both planes (Edge Guard & Cache, Smart Command Router, Fast Path, AI Contextual Generation, Guardrails, Unified State Store, Coherent Shell Response; Telemetry Ingestion, Tier-1, Archive, Adaptive Lure, Tier-2, M12) | Partial | Module IDs and the module table; the detailed diagram. |
| 3.5 System Operational Flowchart (Figure 3.4) | The summary refers to a Mermaid `System Operational Flowchart`; adoption undecided, file not here | Missing | The flowchart and its explanation. |
| 3.6 Stakeholder Analysis (Table 3.3) | — | Missing | Written section. |
| 3.7 Functional Requirements (Table 3.4) | — | Missing | Requirements with IDs, priorities and acceptance criteria. |
| 3.8 Non-Functional Requirements (Table 3.5) | The summary's targets (latency, alert time, RAM, code size) | Partial | Converted into NFR IDs with target values. |
| 3.9 Hardware (Table 3.6) | The summary says the hardware comparisons have not been delivered; the GRAD II demo environment (one 32 GB laptop or two machines) is undecided | Missing | Depends on the demo-environment decision. May be reduced if the supervisor treats the project as software-only. |
| 3.10 Software selection (Figure 3.5, Tables 3.7, 3.8) | Decided in the summary: Wazuh as SIEM, a custom self-hosted HTTP/DNS webhook listener (Python or Node.js/Express), Cowrie as the SSH honeypot, Redis as the state store, LogPrécis for Tier-1, a local 4-bit quantized SLM | Partial | Versions are Not Recorded; the four-part descriptions and both comparison tables are not written. |
| 3.11 Technical Feasibility (Table 3.9) | — | Missing | Written section. |
| 3.12 Standards (Table 3.10) | CONTEXT.md lists MITRE ATT&CK, MITRE D3FEND and NIST SP 800-53 (SC-26) | Partial | Standard numbers, editions and citations, and the relevance of each. |
| 3.13 Design Constraints (Table 3.11) | The ISF budget is Not Recorded, so the economic constraint cannot be quantified yet | Missing | Written section. |
| 3.14 Chapter Summary | — | Missing | 150–250 words. |

## Chapter IV — Cost Analysis

| Section | What the repo has | Status |
|---|---|---|
| 4.1–4.10, Tables 4.1–4.6, Figure 4.1, Equations (4.1)–(4.3) | Nothing. No prices, quotations or budget exist in the repo. The summary's ISF budget fields are all Not Recorded. The only prices anywhere are Thinkst Canary's commercial figures, which the summary records twice with different values | Missing |

Every figure in this chapter needs a dated source. Nothing can be written from the repo as it stands.

## Chapter V — Time Plan

| Section | What the repo has | Status |
|---|---|---|
| 5.1–5.4, Table 5.1, Figure 5.1 | No schedule, no durations, no assigned activities, no academic calendar | Missing |

The template's 14-week schedules are illustrative and must be replaced with the approved academic calendar. The submission date is Not Recorded in this repo.

## Chapter VI — Conclusion and Future Work

| Section | What the repo has | Status |
|---|---|---|
| 6.1 Conclusion | Depends on a record of GRAD I work, and `updates/` is empty | Missing |
| 6.2 Future Work + Table 6.1 | The summary's open items (demo environment, remaining deliverables, final stack) indicate the shape of GRAD II work | Partial |

## References and appendices

| Item | What the repo has | Status |
|---|---|---|
| References (IEEE) | Zero references | Missing |
| Appendix E (code and software documentation) | The code repository does not exist yet; CONTEXT.md says it will come later | Partial |
| Appendices A, B, C, D, F, G, H | Nothing. G is the standards and constraints evidence table | Missing |

## What blocks what

- The **deadline**, the **supervisor's name**, the **academic program name**, the **approved chapter map** and the **academic year** are all Not Recorded. They block the cover page, 1.10 and the time plan.
- **Objectives (1.5)** block the Chapter II mapping table and 2.9.
- **Research gaps (2.8)** block 2.9 and the "uniqueness" claims in 1.8.
- **The Mermaid diagram decisions** block 3.3, 3.4 and 3.5.
- **The demo-environment decision** blocks 3.9 and the GRAD II plan in 6.2.
- **`updates/` is empty**, so the abstract, 6.1 and the "what is built" line in `../../CONTEXT.md` cannot be written yet.
