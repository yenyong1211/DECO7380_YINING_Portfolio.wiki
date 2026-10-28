[Home](Home) · [Weekly Studio Reflections](Weekly-Studio-Reflections) · [User Research](User-Research) · [Prototyping and Testing](Prototyping-and-Testing) · [Teamwork, Project Planning, and Collaboration](Teamwork-Project-Planning-and-Collaboration) · [AI Use](AI-Use) · [Ethical Considerations](Ethical-Considerations)

---

# User Research

## Overview

My research examined how people understand home CCTV data practices and how those concerns could inform a design. I read literature, wrote interview questions, conducted the initial five interviews in Week 4, and organised findings and contributed to the report in Week 5. A later set of three interviews explored current CCTV-app experiences. Prototype testing is documented separately on [Prototyping and Testing](Prototyping-and-Testing).

## Round 1: Initial Interviews

### Why I conducted the interviews

The early topic of CCTV privacy was broad. I wanted to investigate participants' understanding of storage, data flow, access, trust, and privacy information before deciding what the project should address. These questions helped move the work beyond discussing possible features.

### What I did and how

I read relevant literature, prepared the interview questions, and conducted five interviews. The question guide covered CCTV use, storage, access, privacy information, trust, transparency needs, and a mental-model activity. The questions and follow-ups provided a way to investigate both people's experiences and the explanations they gave for their understanding.

The initial records include different contexts, including current users and a potential buyer. This variation provided contrasting perspectives, but the five interviews cannot represent all home CCTV users. The interview documents also contain preliminary analysis, which should be distinguished from participants' statements.

### Key findings and design implications

The following points paraphrase the supplied P1–P5 records. They are interpretations of the accounts, not verified facts about manufacturers' actual data practices.

| Finding | Example from the records | Implication for the project |
| --- | --- | --- |
| Being able to use a camera does not necessarily mean understanding its data flow. | The records contain uncertainty about storage, retention, and how footage reaches the phone. | Explain the relationship between the camera, storage, and remote viewing. |
| Access involves conditions, not only a list of viewers. | Participants discussed permission, being informed, and circumstances in which company access might be acceptable. | State who may access information and under what documented conditions. |
| Privacy concerns can influence trust and purchasing. | The potential buyer in P3 described privacy as a reason for remaining undecided. | Explore useful information before purchase as well as during use. |
| Understanding varies between participants. | P5 described cloud storage and retention more confidently than some other participants. | Avoid presenting all users as having the same knowledge or needs. |
| Concise explanations may be worth exploring. | Some records describe preferences for clear summaries rather than long policy text. | Test information presentation rather than assume that short text improves understanding. |

### Evidence to include

- Initial interview-question guide.
- The five individual interview records, or the combined P1–P5 document.
- One anonymised example showing how a participant account was connected to a finding.

GitHub evidence links can be added after upload. The combined file and its five extracts describe the same interviews and must not be counted twice.

### Reflection

The interviews helped focus the problem, but the interpretation needed to remain close to the records. I would improve the process by keeping participant evidence, interpretation, and design implications together during analysis. I would also review which follow-up questions encouraged detailed accounts and which might have suggested an answer.

## Round 2: Follow-up Interviews

### Why further interviews were useful

The later interviews explored how people used their existing CCTV apps, what they found difficult, and what privacy information or controls they wanted. This provided a way to investigate practical situations such as sharing, checking notifications, and reviewing activity. These were experience interviews, not a validation of the final prototype.

### Method and evidence boundaries

The later guide asks about everyday usage, positive and negative experiences, privacy and user control, notifications, activity history, and design priorities. The three supplied English documents are lightly edited/paraphrased records. Their wording should not be described as certified verbatim audio transcription.

There is a numbering discrepancy: filenames 13, 14, and 18 have internal headings 18, 19, and 20 respectively. The Markdown conversions flag both identifiers rather than silently correcting them. Participant identification should be checked before adding quotations or linking a specific statement.

### What the three accounts added

| Account, identified by file | Experience described | Design question it raised |
| --- | --- | --- |
| CCTV_Interview_13_Transcript | A store user described several cameras and technical sharing or permission settings. | How can permission scope be understandable? The commercial setting should remain separate from household needs. |
| CCTV_Interview_14_Transcript | A household user described checking a dog and receiving unexpected motion alerts. | How should different event types and uncertain activity be explained? |
| CCTV_Interview_18_Transcript | A household user described occasional unexplained two-way-talk indicator activity. | Could activity information help investigate unexpected states without implying an intrusion? |

These accounts helped make the design questions more concrete. They do not prove that a privacy incident occurred or that the proposed history interface solves the problem.

### Evidence and reflection

The three interview records and the follow-up question guide can be linked here after upload. A limitation is that the store account differs from the household context. I would keep these differences visible and test resulting design ideas through independent tasks. The prototype page explains how access history and permission screens explored these questions.

## Literature Reading and Its Role

[Emami-Naeini et al. (2020), Ask the Experts](https://doi.org/10.1109/SP40000.2020.00043), inform the selection and layering of IoT privacy information. This supports examining what to show first and what to make available in detail; it does not validate our scoring formula.

[Geeng and Roesner (2019), Who's in Control?](https://doi.org/10.1145/3290605.3300498), provide context for control in multi-user smart homes. This helps explain why shared access and permission scope deserve attention, rather than assuming that an account owner's perspective represents every affected person.

[Manandhar et al. (2022)](https://www.usenix.org/conference/usenixsecurity22/presentation/manandhar) examine smart-home privacy-policy availability and coverage. Their work supports preserving unknowns when documentation does not resolve a data-practice question.

A useful literature-reading example should show the source, the relevant concept, my interpretation, and the decision it informed. Reading notes or an annotated excerpt can demonstrate that connection more clearly than a list of papers alone.

## From Findings to Design

The research supported exploring understandable privacy facts, explicit access conditions, and links to practical controls. The next page presents the label concepts, testing process, Access History UI, and limitations of the prototype.

[← Weekly Studio Reflections](Weekly-Studio-Reflections) | [Next: Prototyping and Testing →](Prototyping-and-Testing)
