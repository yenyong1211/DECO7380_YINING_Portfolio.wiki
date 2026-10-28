[Home](Home) · [Weekly Studio Reflections](Weekly-Studio-Reflections) · [User Research](User-Research) · [Prototyping](Prototyping) · [Teamwork, Project Planning, and Collaboration](Teamwork-Project-Planning-and-Collaboration) · [AI Use](AI-Use) · [Ethical Considerations](Ethical-Considerations)

---

# User Research

*From a broad privacy topic to questions about access, understanding, and control.*

## Why: the problem I investigated

At the beginning of the project, “home CCTV privacy” was too broad to guide a specific design. My research contribution helped investigate what users actually needed to understand: where recordings were stored, who could access them, and what choices they could make. These questions gave the project a more focused direction than a general aim to make CCTV “more private”.

The distinction matters because an interface can display more information without helping someone make a decision. Our work therefore considered both the availability of privacy information and its relationship to practical actions, such as checking shared access.

## What: my contribution

I contributed to topic discussions, background and literature research, stakeholder identification, interview questions, interviews, and findings analysis. In Weeks 6–8, I continued research as we narrowed the scope and strengthened the evidence. In Week 11, my weekly record identifies four further interviews.

The findings discussed below belong to the shared project evidence base. The later analysis covers six transcripts, P15–P20; that does not mean I personally conducted all six. My four interviews must be matched to their participant identifiers before final submission.

## How: linking evidence to a focused problem

I helped bring together three kinds of material: users' accounts, academic literature, and product or policy documentation. They answered different questions. Interviews described users' understanding and difficulties. Literature helped interpret the problem beyond our own sample. Product documentation described published capabilities and conditions, rather than proving what users understood.

The later findings document provides the following examples, paraphrased here:

| Evidence in the project records | Interpretation | Design implication |
| --- | --- | --- |
| P15 wanted clearer information about storage and company access, but found privacy information difficult to locate. | Discoverability is part of transparency. | Make relevant privacy information accessible from the existing app. |
| P16 had shared a camera with a family member but was unsure what that person could see or change. | Completing an invitation does not establish permission understanding. | Show people, devices, and allowed actions explicitly. |
| P15 wanted login history; P18 wanted more detailed activity records. | Motion events do not answer every question about account or camera access. | Explore a separate access-history view. |
| P16 preferred short text with pictures or icons and access to more detail. | Layered information is worth testing. | Provide a concise summary with optional detail; measure comprehension separately from preference. |

These are examples from an existing analysis, not new interviews conducted for this portfolio.

## Background research: what it adds

[Emami-Naeini et al. (2020), *Ask the Experts*](https://doi.org/10.1109/SP40000.2020.00043), investigate the content of IoT privacy and security labels and propose layered presentation. This supports selecting and organising relevant information, but does not validate our own scoring formula.

[Geeng and Roesner (2019), *Who's in Control?*](https://doi.org/10.1145/3290605.3300498), examine interactions in multi-user smart homes. Their work helps explain why the account holder's authority should not stand in for every household member's understanding. It strengthens the case for clear sharing permissions rather than simply adding another policy page.

[Manandhar et al. (2022)](https://www.usenix.org/conference/usenixsecurity22/presentation/manandhar) examine smart-home privacy-policy availability, content, and coverage. For this project, that provides a reason to preserve source limitations and unknowns when summarising documentation. A missing statement is not evidence that a data practice never occurs.

## What changed in the project

The research supported a move from general privacy awareness towards a connected journey: find information, understand the relevant conditions, inspect permissions, and identify an available action. The label remained useful as a summary concept, while the later prototype explored management within the app.

## Critical reflection: draft for my review

A strength of this work was returning to evidence after tutor feedback rather than treating the first findings as final. A limitation was the uneven coverage of stakeholders. P18's commercial setting offered useful examples of complex permissions, but those needs cannot be treated as universal household requirements. People captured by cameras were also less directly represented than camera users.

If I repeated this research, I would keep a clearer decision log showing the source, interpretation, alternative explanation, and resulting design choice. I would also separate evidence from household users and commercial users throughout analysis.

## Evidence and remaining additions

**Reviewed artefacts:** Updated User Research Findings; Interview Findings and Prototype Iteration; the final report's research and stakeholder sections; my weekly notes.

**To attach:** a cropped stakeholder map, one anonymised coding example, and a dated findings comparison. These are still required to make the analysis and my individual role visible; their absence is not replaced by claiming sole authorship of the shared findings.

---

## Formative Testing: Privacy Labels

*Investigating how people interpret privacy facts, scores, and visual summaries.*

### Why: test understanding before judging the design

The label concepts translated complex data practices into a format users could compare. The question was whether the presentation helped people interpret access, storage, and controls. An attractive layout or a high confidence rating would not, by itself, show that a participant understood the information correctly.

### What: my contribution and the shared artefacts

I contributed to privacy research and carried out multiple tests during the project. My Week 8 notes describe the progression from research to privacy parameters, evidence collection, a scoring mechanism, simulated data, A/B/C options, and a second iteration. Week 9 records another test. The framework and concepts described here are shared project artefacts, not a claim that I independently created every parameter or every version.

### Background research and design rationale

[Emami-Naeini et al. (2020)](https://doi.org/10.1109/SP40000.2020.00043) support organising IoT privacy information into layers. That informed the distinction between a readable first view and access to more detailed explanations. Our numerical dimensions were an additional research design choice. The paper does not certify their weights, establish an overall privacy rating, or determine which of our three layouts is best.

### How: three presentation approaches

The ABC prototype document contains these alternatives:

| Concept | What the artefact presents | Question worth testing |
| --- | --- | --- |
| **A: Facts only** | Access, manufacturer access, storage, retention, and controls. | Can users locate and explain concrete facts without a numerical summary? |
| **B: Rating label** | Data Access Exposure and User Control, key facts, and a “Why this rating?” explanation. | Are the dimensions and their calculation understandable? |
| **C: Privacy profile** | A two-dimensional visual profile with supporting facts. | Can users interpret both axes and explain the position without confusing exposure with control? |

This table describes the existing design artefact. It is not a result claiming that C is superior to A or B.

### Work example: a two-stage testing method

The *Round 2 CCTV Privacy Label User Testing Protocol* contains 15 core questions and an observation sheet. Its structure makes the evaluation more specific than asking whether participants like the label.

| Stage | Example task, paraphrased from the protocol | Evidence to record |
| --- | --- | --- |
| Before the guide | Explain Exposure and Control and identify which direction is preferable. | Independent interpretation and misunderstandings. |
| Before the guide | Compare manufacturer access, storage, retention, and encryption across labels. | Accuracy, completion time, reading path, and requests for help. |
| Before the guide | Explain score ranges and question marks. | Whether unknown information is mistaken for an absent feature or no exposure. |
| After the guide | Explain the dimensions again and reconsider the product choice. | Changes in reasoning, interpretation, and confidence. |

The protocol also rotates product presentation order. This helps address order effects, although it does not remove learning from a within-session comparison.

### Evidence, interpretation, and proposed changes

The existing P1/P2 testing summary records different concerns: P1 questioned the basis and trustworthiness of ratings, while P2 needed clearer meanings and more specific access conditions. Those differences suggest separate design questions about **credibility** and **interpretation**. They should not be compressed into a single claim that users disliked scores.

The same record includes revised wording and researcher suggestions. Those suggestions are design proposals, not direct participant quotations or verified product facts. I therefore do not reproduce its example permission statements as current manufacturer guarantees.

| Issue identified in the record | Design response to investigate |
| --- | --- |
| Unclear basis for a score | Make factors, sources, and calculation accessible. |
| Opposite score directions | Place a clear directional explanation beside each dimension. |
| Vague manufacturer-access conditions | State the specific condition when documented; preserve “unknown” when it is not. |
| A visual summary can dominate the underlying facts | Keep key privacy facts visible and test whether participants use them. |

### Critical reflection: draft for my review

The testing materials are stronger when they separate task performance, interpretation, confidence, and preference. A participant may prefer a version while misunderstanding its score. Moderator explanations can also improve the second response, so improvement after a guide cannot be attributed to the initial label alone.

The report describes two rounds of six coded testing records, but participant overlap is not fully documented. I do not treat twelve records as twelve unique people or claim I conducted every session. The newest integrated prototype also has no verified complete usability evaluation in the reviewed materials.

If repeating the tests, I would preserve moderator interventions, exact version identifiers, and presentation order beside each observation. I would use consistent comprehension questions and retain negative cases instead of selecting only favourable responses.

### Evidence and remaining additions

**Reviewed artefacts:** ABC prototype; Round 2 testing protocol; P1/P2 summary; report methods section.

**To attach:** labelled screenshots of A/B/C, a blank observation-sheet excerpt, and an anonymised result excerpt tied to the sessions I personally conducted. Detailed participant counts and any performance comparisons need verification against the original records before submission.