[Home](Home) · [Weekly Research & Reflection](Weekly-Research-&-Reflection) · [User Research](User-Research) · [Prototyping and Testing](Prototyping-and-Testing) · [Teamwork, Project Planning, and Collaboration](Teamwork-Project-Planning-and-Collaboration) · [AI Use](AI-Use) · [Ethical Considerations](Ethical-Considerations)

---

# Ethical Considerations

## Why Ethics Matters in This Project

Home CCTV affects people who operate the camera and people who are recorded. Our design work therefore raises questions about whose understanding and choices are represented, how evidence is communicated, and what a student prototype can responsibly claim.

## My Contribution and Scope

My confirmed work includes user research, testing, report integration, prototype work, and project communication. This page examines the ethical implications of that work. It does not claim that I independently authored the team's entire ethics section or implemented production security safeguards.

## Research Participants and Their Data

Interview and test materials need to be represented accurately and with appropriate permission. Published examples should use participant identifiers and omit identifying details. A quotation should match the source and retain its context. Summaries and corrected automatic transcripts should not be presented as verbatim statements.

The reviewed materials do not establish every session's consent and storage arrangements. I should verify these records before describing any consent procedure as completed. Full interview recordings and raw transcripts are not needed on a public portfolio to demonstrate my contribution; carefully selected, permitted, anonymised excerpts can show the evidence more appropriately.

## Household Authority and People Captured by Cameras

The person who installs or owns a camera may control the account, but other residents, shared viewers, and visitors can also be affected. [Geeng and Roesner (2019)](https://doi.org/10.1145/3290605.3300498) provide a useful background for considering unequal control in multi-user smart homes. For this project, that supports making permission scope visible and acknowledging that owner-centred interviews do not fully represent bystanders.

| Question | Design consideration | Remaining limitation |
| --- | --- | --- |
| Who can see a camera? | Show the viewer, device, and permission scope clearly. | A readable interface does not establish valid consent from everyone recorded. |
| What happens when access changes? | Explain the effect on future access and preserve historical records. | Revocation may not remove copies already downloaded. |
| Who can inspect access logs? | Consider the privacy of the people whose activity is logged. | The owner-only demo is a design choice that needs evaluation. |

## Honest Evidence and Uncertainty

[Manandhar et al. (2022)](https://www.usenix.org/conference/usenixsecurity22/presentation/manandhar) identify problems in smart-home policy coverage. This supports preserving unknowns when documentation does not resolve a question. Unknown access conditions should not become a claim of no access, and a numerical score should not appear to be an official safety certification.

Our prototype scores are research constructs. Their meaning, factors, and limits need explanation. Higher control does not automatically cancel greater exposure. The ethical issue is whether simplification helps understanding or hides the conditions a user needs to judge.

## Simulated Controls and Authentication

Access History uses demo records. Visibility choices and viewer verification are simulated interactions, not real masking, biometric recognition, or backend access enforcement. The local implementation documentation says no face photographs or biometric data are captured for the verification demonstration. This boundary should remain visible in the portfolio, final demonstration, and promotional material.

A simulated interface can communicate a proposal; it cannot establish that the real CCTV product supports the feature or that the design prevents unauthorised viewing. Future implementation would need technical validation and a separate examination of the data collected by any real verification system.

## Information, Choice, and Interruption

[Schaub et al. (2015)](https://www.usenix.org/conference/soups2015/proceedings/presentation/schaub) provide a framework for considering privacy notice presentation. For our design, concise explanations should remain revisitable and connected to relevant actions. Continuing past an introductory screen should not be described as explicit agreement to unrelated data practices.

## Critical Reflection: Draft for My Review

The project illustrates a tension between making privacy understandable and oversimplifying it. A label, permission switch, or access log can appear more definitive than the underlying evidence supports. My report and promotional work therefore needed to distinguish documented practices, participant interpretations, proposed interactions, and verified results.

If continuing the project, I would examine bystander needs more directly, verify the research-data arrangements, and test whether people understand the limitations of scores and simulated controls. These are future improvements, not completed procedures.

## Evidence to Include

Relevant examples are an anonymised research excerpt with permission confirmed, uncertainty wording beside a label score, a demo-data notice, and a permission-change explanation. The research and prototype pages provide the associated artefacts and rationale.