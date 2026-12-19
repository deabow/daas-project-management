# What the GRAD I thesis template requires

Source: `07 RST GRAD 1 THESIS TEMPLATE.docx`, received 19 December 2026. Everything below is taken from the template itself. Where the template gives no rule, this document says so instead of filling it in.

## Formatting the template sets

- Page: A4 (21 × 29.7 cm). Margins 1.25 in left and right, 0.98 in top and bottom.
- Body text 12 pt. Chapter title lines bold 18 pt. Second-level headings bold 14 pt. Third-level headings bold Arial 13 pt.
- Four Word sections, so front matter and chapters can be numbered separately: the table of contents uses roman numerals (I–XI), chapter pages use Arabic numbers from 1.
- Captions are numbered by chapter: `Table 3.4: …`, `Figure 5.1: …`. The template's captions carry footnote markers that explain the example content; they go with the instructions.
- Appendix numbering is separate: `A.1` for sections, `Figure A.1`, `Table A.1`, `(A.1)` for equations.
- Citations: IEEE style throughout.
- The template's closing instruction: remove all instructions and unused example rows before submission.

## Content discipline the template repeats in every chapter

- Replace the blue instructional text and grey placeholders; keep the headings.
- Report only work completed, or clearly label it as planned for GRAD II.
- Never present a target as a measured result.
- Cite every external claim, specification and figure.

## Front matter, in the template's order

1. **English cover page** — university, faculty, academic program name, project title, "Graduation Project I", the degree sentence, a student table (name and ID), supervisor and co-supervisor, semester, academic year. The template has **six** student rows and the team has **seven** members (see the note on template gaps at the end).
2. **Table of contents** — generated from the headings.
3. **Declaration of Originality** — fixed text supplied by the template, then the project title and a signature/date line per student.
4. **Acknowledgments** — optional; the template supplies an instruction to replace.
5. **Abstract** — 200–300 words plus 4–6 keywords. It must state the problem, aim, methodology, work completed during GRAD I, preliminary findings if any, limitations and expected GRAD II outcomes. Planned work and target performance must not appear as achieved.
6. **List of Figures** and **List of Tables** — generated from the captions.
7. **List of Abbreviations** — a table pre-filled with example rows (3G, 4G, 5G) that must be replaced.
8. **List of Symbols and Notations** — symbol, definition, unit; the template allows removing the page if not applicable.

## Chapter I — Introduction

| Section | What it must contain |
|---|---|
| 1.1 Background | The scientific and technical field, from general context to the project's application domain; current challenges; supporting references and statistics. |
| 1.2 Project Motivation | Why the problem is worth investigating, kept distinct from the problem statement; scientific and practical significance; beneficiaries. |
| 1.3 Problem Statement | The specific problem stated objectively: the existing situation, affected users, evidence. Not the solution described as the problem. |
| 1.4 Project Aim | One sentence, in the template's format: "The aim of this project is to design, develop, and evaluate a [system] that addresses [problem] using [technologies or methodology]." |
| 1.5 Project Objectives | Specific, measurable, achievable objectives using action verbs, each tied to a deliverable or evaluation criterion. |
| 1.6 Project Scope | 1.6.1 In-Scope Activities (what GRAD I completes) and 1.6.2 Out-of-Scope Activities (exclusions, distinguished from work deferred to GRAD II). |
| 1.7 Technical Specifications | **Table 1.1: Proposed System Technical Specifications** — No. / Parameter / Target Specification / Unit, with the template's eight parameter rows (processing platform, input parameters, output parameters, processing time, performance target, storage requirements, communication requirements, operating environment), plus a rationale for the targets and sources. |
| 1.8 Expected Contributions and Uniqueness | Anticipated contributions kept distinct from verified achievements, supported by the comparison and gaps in Chapter II; no unsupported "first" or "best" claims. |
| 1.9 Project Methodology Overview | A high-level workflow with **Figure 1.1: General Project Methodology Flowchart**; detailed methodology and algorithms belong to later chapters. |
| 1.10 Thesis Organization | A short description of each chapter. The template supplies a chapter/description table and an example paragraph. |

## Chapter II — Literature Review and State of the Art

The template's guidance for this chapter: approximately 18–35 pages in total, adapted to project complexity and supervisor guidance.

| Section | Requirement and length guidance |
|---|---|
| 2.1 Introduction | Purpose and coverage of the review, and the chapter's organization. 150–250 words. |
| 2.2 Theoretical Background and Fundamental Concepts | 3–6 pages: 2.2.1 Fundamental Concepts; 2.2.2 Relevant Technologies; 2.2.3 Scientific and Mathematical Foundations (define every variable, parameter, unit and assumption; may be omitted with supervisor approval). |
| 2.3 Review of Related Research | **At least 10** relevant publications, each with authors and year, problem, methodology, dataset or environment, algorithms, metrics, results, strengths, limitations and relevance, synthesised rather than summarised one by one. 4–8 pages. |
| 2.4 Existing Systems and Applications | **At least three** systems, each with 2.4.x.1 Description, 2.4.x.2 Advantages, 2.4.x.3 Disadvantages. 1–2 pages per system, 3–6 pages in total. |
| 2.5 Review of Existing Methods and Algorithms | **At least three** alternative methods with working principles, formulation, inputs and outputs, strengths, weaknesses, computational requirements and suitability. 3–6 pages. **Table 2.1: Comparison of Existing Methods and Algorithms**, ten criteria rows. |
| 2.6 Comparative Analysis of Related Research | 2–3 pages. **Table 2.2: Comparative Analysis of Related Research** (reference, year, objective, methodology, dataset, reported results). Do not compare metrics from incompatible datasets without qualification. |
| 2.7 Comparative Analysis of Existing Systems | 1–2 pages. **Table 2.3: Comparison Between Existing Systems and the Proposed System**, marking proposed features as planned, preliminary or implemented. |
| 2.8 Research Gap and Identified Limitations | 1–2 pages: 2.8.1 Scientific Research Gap; 2.8.2 Technical Limitations; 2.8.3 Practical and Operational Limitations. **Table 2.4: Identified Research Gaps and Proposed Responses** (G01–G04). |
| 2.9 Justification of the Proposed Approach | 1–2 pages, tying the gaps to the Chapter I objectives and the Chapter III system. **Figure 2.1: Literature Review and Proposed Approach Development**; **Table 2.5: Research Gap and Project Objectives Mapping**. |
| 2.10 Chapter Summary | 150–250 words, no new material. |

## Chapter III — Proposed System and Requirements Analysis

| Section | Requirement |
|---|---|
| 3.1 Introduction | 150–250 words, tied to the problem, objectives and gaps. |
| 3.2 Proposed System Overview | 3.2.1 System Description; 3.2.2 System Features (essential vs optional, linked to the objectives); 3.2.3 System Inputs and Outputs with **Figure 3.1: General System Input–Process–Output Model** and **Table 3.1: System Inputs and Outputs**. |
| 3.3 Initial System Block Diagram | **Figure 3.2**, high level, with each block and the direction of information flow explained. |
| 3.4 Detailed System Block Diagram | 3.4.1 System Modules, each with a unique identifier; 3.4.2 Module Interconnections; 3.4.3 System Data Flow. **Figure 3.3: Detailed Proposed System Block Diagram**; **Table 3.2: System Module Description** (module ID, name, function, input, output). |
| 3.5 System Operational Flowchart | **Figure 3.4**, standard symbols, labelled decision branches, invalid-input handling. Detailed algorithm flowcharts belong to the design chapter. |
| 3.6 Stakeholder Analysis | Roles, needs and expected benefits. **Table 3.3: Stakeholder Analysis**. |
| 3.7 Functional Requirements | Unique ID, description, priority and observable acceptance criteria, mapped to the objectives. **Table 3.4: Functional Requirements** (FR-01 onward, priority High/Medium/Low). |
| 3.8 Non-Functional Requirements | 3.8.1 Performance; 3.8.2 Reliability and Availability; 3.8.3 Security; 3.8.4 Usability and Accessibility; 3.8.5 Scalability; 3.8.6 Maintainability and Portability — measurable, with how each will be evaluated. **Table 3.5: Non-Functional Requirements** (ID, category, requirement, target value). |
| 3.9 Hardware Tools and Component Selection | Conditional for hardware projects; for software-only projects, document the computing environment. Per alternative: Description, Technical Specifications, Advantages, Disadvantages (3.9.x.1–3.9.x.4). **Table 3.6: Comparative Analysis of Hardware Alternatives**; 3.9.5 Selected Hardware and Justification, stating any pending procurement or validation. |
| 3.10 Software Tools and Technology Selection | 3.10.1 Programming Languages; 3.10.2 Development Environments and IDEs; 3.10.3 Libraries and Frameworks; 3.10.4 Operating Systems and Deployment Platforms; 3.10.5 Database Management Systems; 3.10.6 Additional Software Tools. Each tool gets the same four parts — Description, Features, Advantages, Disadvantages — with citations to official documentation. **Figure 3.5: Standard Software Tool Description Structure**; **Table 3.7: Comparative Analysis of Software Alternatives**; 3.10.8 Selected Software and Justification with **Table 3.8: Selected Software Technologies** (tool, version, application, justification). |
| 3.11 Technical Feasibility Analysis | 3.11.1 Hardware; 3.11.2 Software; 3.11.3 Data Availability; 3.11.4 Computational Resource Requirements; 3.11.5 Operational. Distinguish confirmed availability from assumptions. **Table 3.9: Technical Feasibility Assessment**. |
| 3.12 Applicable Standards and Regulations | Real standards with identification number and edition where known, authoritative citations and stated relevance. No compliance claim without evidence. **Table 3.10: Applicable Standards**. |
| 3.13 Multiple Design Constraints | 3.13.1 Technical; 3.13.2 Economic; 3.13.3 Security and Privacy; 3.13.4 Ethical and Social; 3.13.5 Legal and Regulatory; 3.13.6 Operational; 3.13.7 Environmental and Sustainability; 3.13.8 Time and Resource. Irrelevant categories are marked not applicable with justification. **Table 3.11: Multiple Design Constraints Analysis**. |
| 3.14 Chapter Summary | 150–250 words, no new material. |

## Chapter IV — Cost Analysis

Prices in EGP, with the date and source of each price.

| Section | Requirement |
|---|---|
| 4.1 Introduction | Purpose of the cost analysis; estimated GRAD I costs kept distinct from actual expenditure; scope and period of the estimate. |
| 4.2 Hardware Cost Analysis | The hardware selected in Chapter III, with specifications, quantities and dated prices. **Table 4.1: Hardware Cost Analysis**; already-owned or borrowed equipment identified separately. |
| 4.3 Software Cost Analysis | License type, duration and cost, matching the Chapter III selections; open-source listed at zero acquisition cost. **Table 4.2: Software Cost Analysis**. |
| 4.4 Data and Computational Resource Costs | 4.4.1 Dataset Acquisition; 4.4.2 Cloud Computing and GPU; 4.4.3 Hosting and Server; 4.4.4 API and External Services. **Table 4.3**. |
| 4.5 Operational and Additional Costs | Manufacturing, testing, transport, printing, maintenance, other, with no double counting. **Table 4.4**. |
| 4.6 Total Estimated Project Cost | Consolidates the subtotals. **Table 4.5** with category percentages; **Equation (4.1)** C_total = C_h + C_s + C_d + C_o + C_r; **Equation (4.2)** P_i = (C_i / C_total) × 100. |
| 4.7 Cost Distribution Analysis | **Figure 4.1: Estimated Project Cost Distribution**, built from the Table 4.5 percentages. The template's example percentages (45/15/20/10/10) are illustrative only. |
| 4.8 Economic Comparison with Existing Systems | Same scope, functionality, scale and operating period; sources and dates; unavailable prices marked not disclosed. **Table 4.6**; **Equation (4.3)** cost saving % = [(C_existing − C_proposed) / C_existing] × 100. No savings claim without a comparable baseline. |
| 4.9 Economic Feasibility | 4.9.1 Affordability; 4.9.2 Cost-Effectiveness; 4.9.3 Cost Optimization; 4.9.4 Economic Benefits. |
| 4.10 Chapter Summary | 150–250 words; note outstanding quotations and financial risks. |

## Chapter V — Time Plan

| Section | Requirement |
|---|---|
| 5.1 Introduction | Main activities, durations and expected completion for GRAD I and GRAD II. |
| 5.2 Project Time Plan | **Table 5.1: Project Time Plan** — No. / Activity / Duration / Responsible Member(s) / Phase (GRAD I or GRAD II). |
| 5.3 Gantt Charts | Two separate Gantt charts, GRAD I and GRAD II, with the start and end week of each activity. **Figure 5.1: GRAD I Gantt Chart**; the template's 14-week schedules are illustrative and must follow the approved academic calendar. |
| 5.4 Chapter Summary | Summarise the schedule, the completed GRAD I activities and the planned GRAD II activities. |

## Chapter VI — Conclusion and Future Work

| Section | Requirement |
|---|---|
| 6.1 Conclusion | 300–500 words: the problem and aim, the literature review findings, the proposed system and selected technologies, GRAD I achievements, preliminary results where available, current limitations. No new information, and no GRAD II work described as done. |
| 6.2 Future Work | 200–300 words plus **Table 6.1: Future Work Plan for GRAD II** (planned activity, responsible member(s), duration in weeks, expected outcome), consistent with the GRAD II Gantt chart. |

## References

IEEE style. The template ships five example references from a 5G coverage project; they are placeholders and must be replaced with the project's own sources. The team's rule on references is in `../../CONTEXT.md` and `../../INSTRUCTIONS.md`.

## Appendices A–H

Keep only what the thesis refers to, renumber the ones kept, and remove confidential material.

- A — Technical specifications and datasheets
- B — Supplementary system diagrams
- C — Mathematical models and calculations
- D — Dataset documentation
- E — Source code and software documentation (repository links, dependencies)
- F — Preliminary results and supporting evidence
- G — Applicable standards and multiple design constraints, including **Table G.1: Evidence of Applicable Engineering Standards and Multiple Design Constraints**
- H — Supporting documents (quotations, permissions, approvals)

## Arabic front matter and abstract

The template ends with the Arabic side: **الملخص** (200–300 words, 4–6 keywords, must match the English abstract and contain no unproven results), then the Arabic cover page (university, faculty, program, title, "مشروع التخرج – المرحلة الأولى", the student table, supervisor, semester, academic year).

## Gaps and ambiguities inside the template itself

These are in the file the university supplied. They need the supervisor's answer; none of them is decided here.

1. **Student rows.** The English cover page, the Declaration of Originality and the Arabic cover page all have six student rows. The team has seven members, so one row must be added on each.
2. **Chapter numbers disagree inside the template.** The table of contents and the chapter headings are: I Introduction, II Literature Review, III Proposed System and Requirements Analysis, IV Cost Analysis, V Time Plan, VI Conclusion and Future Work. But the chapter/description table in 1.10 lists Chapter 4 as "System Design and Methodology", Chapter 5 as "Preliminary Implementation, Testing and Results" and Chapter 6 as "Cost Analysis". Sections 1.9, 3.5 and 3.14 also refer to a "Chapter 4 — System Design and Methodology" that does not exist in this template. The team needs the supervisor to confirm the real chapter map before anyone writes 1.10 or the cross-references.
3. **No whole-thesis length limit.** The template gives per-section and per-chapter guidance (for example 18–35 pages for Chapter II) but no total page or word limit, and no explicit body font, line spacing or heading font beyond the styles it applies.
4. **No minimum reference count for the thesis as a whole.** Only Chapter II states a minimum (at least 10 publications, at least 3 systems, at least 3 methods).
5. **Conditional sections.** 3.9 (hardware) and 2.2.3 (mathematical foundations) can be omitted, but only with supervisor approval; the template does not say how that approval is recorded.
