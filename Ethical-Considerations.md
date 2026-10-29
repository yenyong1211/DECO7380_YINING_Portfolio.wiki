[Home](Home) · [Weekly Research & Reflection](Weekly-Research-&-Reflection) · [User Research](User-Research) · [Prototyping and Testing](Prototyping-and-Testing) · [Teamwork, Project Planning, and Collaboration](Teamwork-Project-Planning-and-Collaboration) · [AI Use](AI-Use) · [Ethical Considerations](Ethical-Considerations)

---

# Ethical Considerations

## Why Ethics Matters in This Project

Home CCTV creates a tension between feeling safe and respecting private life. The camera owner may want to check a room remotely, while a family member, housemate, visitor, or worker may not want to be watched. A person given viewing access may also prefer not to see another person’s private activities. For AIRIS, privacy therefore includes the ability to understand and negotiate observation, as well as protection against unauthorised access. This page connects those ethical questions to my research, Access History design, report writing, and project communication.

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

## Choosing Not to Be Seen

Owning a camera or accepting an app's terms should not be treated as permission to record everyone who enters its view. Visitors may not know that a camera is present, whether it records sound, or who can watch remotely. Family relationships also do not remove the need for personal boundaries. As an ethical design principle, entering a home should not automatically be interpreted as agreement to every form of recording and sharing.

Bernd et al. (2020) examine bystander privacy through domestic workers' experiences and highlight the power differences involved in home surveillance. This matters because a worker or guest may find it difficult to object to the person who controls the space. Their study provides context for this reflection; these perspectives were not fully represented in my own interviews.

For a future version of AIRIS, I would consider clear recording indicators, explanations for visitors, and ways for affected people to request a pause or a change in camera coverage. The design should also explain how a request is handled and what remains recorded. These are proposed safeguards, not features I have implemented or evaluated. A notice can improve awareness, but does not by itself give someone a practical way to refuse.

## Choosing Not to Watch Others

Permission to view a camera does not mean that someone wants to see every person or activity within its frame. For example, a shared viewer might want to check whether a pet is safe without seeing a housemate's private routine. This is an illustrative scenario, not a finding from my interviews. It raises a separate design question: can a viewer complete a legitimate task while seeing less personal information?

The viewing-permission states I designed in Figma explore original view, hiding faces, hiding the whole person, and no access. These states make different levels of visibility available for discussion. In a future design, a viewer could also choose a more restricted view for themselves, within the access granted to them. The preferences of the person being recorded would still need to be considered separately; a viewer's choice cannot substitute for that person's agreement.

Hiding a face alone may leave identity inferable from clothing, movement, location, or context. Hiding a person in one viewer's display also does not establish that the original video was never recorded or retained elsewhere. AIRIS should distinguish reduced visibility, restrictions on viewing, and stopping collection. My prototype demonstrates interface states, not verified anonymisation or video processing.

## Negotiating Shared Spaces and Unequal Control

The camera owner, the person being recorded, and an authorised viewer can have conflicting preferences. My ethical position is that an account owner's technical control should not be treated as the only perspective that matters. Geeng and Roesner (2019) describe the prominent role of device installers in multi-user smart homes. This provides a reason to examine who can change settings and whose objections may be overlooked.

For shared spaces, future research should explore agreements about camera placement, recording times, audio, retention, and remote viewing. Bedrooms, care situations, children, and visitors require particular attention to dignity and the ability to object. I would avoid assuming that one permission switch resolves disagreement between household members. The current owner-centred interface does not provide a complete process for negotiating these boundaries.

Access History also creates its own privacy risk: a detailed log can reveal a viewer's habits and become a means of monitoring their behaviour. An access entry should not be framed as evidence of wrongdoing. A future system would need to justify who can inspect logs, which details are necessary, and how long they are retained. Transparency about access should be balanced with the privacy of the people whose activity is logged.

## Honest Evidence and Uncertainty

[Manandhar et al. (2022)](https://www.usenix.org/conference/usenixsecurity22/presentation/manandhar) identify problems in smart-home policy coverage. This supports preserving unknowns when documentation does not resolve a question. Unknown access conditions should not become a claim of no access, and a numerical score should not appear to be an official safety certification.

Our prototype scores are research constructs. Their meaning, factors, and limits need explanation. Higher control does not automatically cancel greater exposure. The ethical issue is whether simplification helps understanding or hides the conditions a user needs to judge.

## Simulated Controls and Authentication

Access History uses demo records. Visibility choices and viewer verification are simulated interactions, not real masking, biometric recognition, or backend access enforcement. The local implementation documentation says no face photographs or biometric data are captured for the verification demonstration. This boundary should remain visible in the portfolio, final demonstration, and promotional material.

A simulated interface can communicate a proposal; it cannot establish that the real CCTV product supports the feature or that the design prevents unauthorised viewing. Future implementation would need technical validation and a separate examination of the data collected by any real verification system.

## Information, Choice, and Interruption

[Schaub et al. (2015)](https://www.usenix.org/conference/soups2015/proceedings/presentation/schaub) provide a framework for considering privacy notice presentation. For our design, concise explanations should remain revisitable and connected to relevant actions. Continuing past an introductory screen should not be described as explicit agreement to unrelated data practices.

## Critical Reflection

The project helped me recognise that privacy is also a relationship between people with different expectations and levels of control. Making information clearer is useful, but it cannot resolve every disagreement about being watched. The project also illustrates a tension between making privacy understandable and oversimplifying it. A label, permission switch, or access log can appear more definitive than the underlying evidence supports. My report and promotional work therefore needed to distinguish documented practices, participant interpretations, proposed interactions, and verified results.

If continuing the project, I would examine bystander needs more directly, verify the research-data arrangements, and test whether people understand the limitations of scores and simulated controls. These are future improvements, not completed procedures.

## Evidence to Include

Relevant examples are an anonymised research excerpt with permission confirmed, uncertainty wording beside a label score, a demo-data notice, and a permission-change explanation. The research and prototype pages provide the associated artefacts and rationale.

[← Prototyping and Testing](Prototyping-and-Testing) | [Home](Home)

## References

Bernd, J., Abu-Salma, R., & Frik, A. (2020). Bystanders’ privacy: The perspectives of nannies on smart home surveillance. In *10th USENIX Workshop on Free and Open Communications on the Internet (FOCI 20)*. USENIX Association. https://www.usenix.org/conference/foci20/presentation/bernd

Geeng, C., & Roesner, F. (2019). Who’s in control? Interactions in multi-user smart homes. In *Proceedings of the 2019 CHI Conference on Human Factors in Computing Systems* (Paper 268, pp. 1–13). https://doi.org/10.1145/3290605.3300498

Manandhar, S., Kafle, K., Andow, B., Singh, K., & Nadkarni, A. (2022). Smart home privacy policies demystified: A study of availability, content, and coverage. In *31st USENIX Security Symposium* (pp. 3521–3538). USENIX Association. https://www.usenix.org/conference/usenixsecurity22/presentation/manandhar

Schaub, F., Balebako, R., Durity, A. L., & Cranor, L. F. (2015). A design space for effective privacy notices. In *Eleventh Symposium on Usable Privacy and Security (SOUPS 2015)* (pp. 1–17). USENIX Association. https://www.usenix.org/conference/soups2015/proceedings/presentation/schaub
