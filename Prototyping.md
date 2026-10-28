[Home](Home) · [Weekly Studio Reflections](Weekly-Studio-Reflections) · [User Research](User-Research) · [Prototyping](Prototyping) · [Teamwork, Project Planning, and Collaboration](Teamwork-Project-Planning-and-Collaboration) · [AI Use](AI-Use) · [Ethical Considerations](Ethical-Considerations)

---

# Prototyping

## Focus: Access History

*Making camera access visible and connecting records to permissions.*

## Why: a motion event is not an access record

Our research raised questions that a conventional motion-event list could not fully answer: who viewed a camera, when they viewed it, and what they were allowed to see. The later findings document records interest in login or activity history and uncertainty about shared access. These accounts motivated an access-history concept. Unexpected lights or alerts were reasons to investigate; they were not proof of unauthorised viewing.

## What: my prototype contribution

I contributed to parts of the prototype, with the history section recorded explicitly in Week 11 and further prototype improvement in Week 12. This page focuses on that contribution. The surrounding eufy-style interface and wider AIRIS features provide shared project context. Their inclusion here does not imply that I independently designed or implemented the whole system.

The reviewed local prototype provides an **Events → Access History** route, date and time filtering, viewer records, and related permissions. It is a coursework demonstration with sample data, rather than an extension connected to a real CCTV account.

## Background research: information linked to action

[Geeng and Roesner (2019)](https://doi.org/10.1145/3290605.3300498) provide a relevant account of interactions and control in multi-user smart homes. For our prototype, the design implication was to show which person had access and what that access involved. Their study does not evaluate our history interface or its four visibility modes.

[Schaub et al. (2015)](https://www.usenix.org/conference/soups2015/proceedings/presentation/schaub) treat privacy notice design as a set of choices about how and when information is presented. This supports examining the placement of explanations near relevant decisions. In this case, a record can lead to permission details instead of leaving the user with information and no next step.

## How: the interaction demonstrated

**Events → Access History → select date → inspect viewer and visit → inspect permissions → change a simulated future-access setting**

| Interface element | Purpose | Important boundary |
| --- | --- | --- |
| Camera Events / Access History tabs | Distinguish captured events from activity involving access. | A movement alert is not evidence that someone viewed the footage. |
| Date and time controls | Narrow the history being inspected. | The demonstration uses a fixed sample period. |
| Viewer and visit details | Show the person, camera, time, and live or recorded viewing. | Sample identities and visits are fictional demo records. |
| Permission details | Connect the observed visit to access settings. | Historical access and current permission are different states. |
| Visibility choices | Explore Original view, Hide faces, Hide whole person, or No access. | The interface does not perform real video masking. |

## Work example: a sample record from the prototype

The following is a readable extract of the demo data in the local history module:

| Demo date | Viewer | Camera | Action | Time |
| --- | --- | --- | --- | --- |
| 21 October 2026 | Emma | Living Room | View recording from 09:00–09:05 | 10:32 |
| 21 October 2026 | Emma | Living Room | Live view | 08:40 |
| 21 October 2026 | James | Front Door | Live view | 08:15 |

**These rows are simulated interface content, not participant behaviour or real surveillance logs.** They demonstrate why live access time and the time of the recording being watched must be distinguishable.

The prototype documentation also states that permission changes apply to future simulated access and do not rewrite earlier logs. This is a useful distinction to preserve: removing someone's access now should not make their previous visit disappear from the history.

## What this artefact establishes

The artefact makes a proposed interaction concrete. A reader can examine how records, dates, people, and settings relate. It does not establish that the real product provides the necessary logs, that the design prevents unauthorised access, or that users understand it without assistance. Production authentication, authorisation, reliable logging, and video processing would require backend work.

## Critical reflection: draft for my review

The main strength is connecting a question about past access with a visible route to inspect future permissions. The risk is giving users more certainty than the record supports. An access history is only useful if the meaning, source, and completeness of each event are clear. An empty list must not automatically imply that no access ever occurred.

I would next test whether participants can distinguish a motion event from an access event, explain the difference between viewing time and recording time, and predict what a permission change affects. Those tasks would evaluate the interaction more directly than asking whether the page looks useful.

## Evidence and remaining additions

**Reviewed artefacts:** prototype README; history/data.js; the shared findings document; my Week 11–12 notes.

**To attach:** screenshots of the date filter, expanded visit, and permission state before and after a change, labelled with the prototype version. The precise code and design responsibilities should be matched to version history before claiming sole implementation.

## Development Across Versions

The work developed through related but distinct artefacts. The earlier label concepts explored how to present privacy information. The later app prototype explored how users might inspect access and act on permissions. These versions addressed different questions and should not be treated as a single experiment.

| Phase | Design question | Artefact and contribution context |
| --- | --- | --- |
| Research to parameters | Which privacy practices should be visible? | Literature, interview findings, and product comparisons supported the shared parameter framework. |
| A/B/C concepts | How should facts and summaries be presented? | A used facts, B used ratings, and C used a visual profile. My work included multiple tests; methods are documented on the User Research page. |
| Integrated app concept | Where should privacy support appear during everyday use? | The project moved towards privacy information, permissions, and history within the existing app context. |
| Access History refinement | How can a user inspect a visit and review permissions? | My Week 11–12 contribution focused on history and further prototype improvement. |

## Why These Changes Needed Further Evaluation

The connection between research and a feature is a design rationale, not proof that the feature works. For example, requests for login history justify exploring access records, but do not establish that our date filter or permission wording is understandable. A suitable next test would ask a participant to find a specific visit, explain what the record proves, and predict what a permission change affects.

## Examples to Present in an Interview

I can explain the distinction between motion events and camera access, the difference between recording time and viewing time, and why a current permission change should not rewrite historical records. Version-labelled screenshots and the corresponding source files should accompany these explanations. Individual implementation claims still need to match the project's revision history.

## Figma UI Evidence

[Open my Access History UI in Figma](https://www.figma.com/design/VltMi5gQKe9sfibiUJXZUG/7380history)

The file contains the Today overview, an expanded Emma visit record, a Yesterday state, four viewing-permission states, and a saved-permissions confirmation. These screens show the proposed flow from inspecting camera access to reviewing and changing what a shared viewer can see.

| UI evidence | What it communicates | Design question |
| --- | --- | --- |
| Today and Yesterday | Access records organised by date. | Can users find a visit on the intended day? |
| Emma expanded | Live viewing and recording visits for a named shared viewer. | Can users distinguish viewing time from the time of the recording? |
| Original view / Hide faces / Hide whole person / No access | Four proposed visibility states with visual previews. | Can users predict the effect of each option? |
| Permissions saved | Feedback after updating the setting. | Is the affected person and future-access scope clear? |

The Figma UI is design evidence. Its visual previews do not establish working video masking or security enforcement. The final implemented prototype is a separate artefact; its screenshots should be version-labelled rather than presented as identical to this Figma design.
