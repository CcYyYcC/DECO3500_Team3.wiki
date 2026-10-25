# Design Process Overview

**Team 3 (GG) · DECO3500 Social & Mobile Computing · Semester 2, 2026**  
**Project:** Time Tokens & Time Tower


| Key material | Link |
| --- | --- |
| A2 Poster | [Final Poster](https://github.com/CcYyYcC/DECO3500_Team3/blob/main/design/poster/TimeTokens_A2_Poster.pdf) |
| A5 Brochure | [Time Tokens A5 Brochure](https://github.com/CcYyYcC/DECO3500_Team3/blob/main/design/poster/Time_Tokens_A5_brochure.pdf) |
| Final Prototype Video | [Demonstration Video](https://uq-my.sharepoint.com/:v:/g/personal/s4869678_uq_edu_au/IQAxGf4dGrujRqTYqOm0ecLvAa5v6z6tjhOLYUTiEq7bX1c?e=WLaKEZ) |
| Prototype & Deployment | [Prototype Documentation](https://github.com/CcYyYcC/DECO3500_Team3/tree/main/prototype) |
| Promotional Materials | [Exhibition Materials](https://github.com/CcYyYcC/DECO3500_Team3/tree/main/design/promotional) |
| Project Development Notebook | [Development Notebook](https://github.com/CcYyYcC/DECO3500_Team3/blob/main/process/DECO3500_Project_Development_Notebook.pdf) |


## Summary: from controlling play to reflecting on priorities

Our assigned domain was **Combatting Computer Game Addiction**. We initially considered ways to reduce gaming, but our research challenged the assumption that more hours automatically mean more harm. The important issue for some interviewees was whether gaming conflicted with their own priorities, not gaming itself. We therefore reframed the opportunity: **How might people become more aware of their activity choices without being judged or restricted?**

We developed **Time Tokens & Time Tower** for shared living spaces. Users choose a Study, Exercise or Gaming Token and flip it to start a time unit. The Token shows progress through an LED matrix; completed units contribute to a shared Tower as coloured activity records. The aim is to make time allocation tangible and socially visible, not to calculate productivity or diagnose addiction.

![Three Time Tokens and the shared Time Tower](https://raw.githubusercontent.com/CcYyYcC/DECO3500_Team3/main/design/interaction_flow/current-build-tower-and-tokens.jpg)
*Figure 1. The course prototype with three activity Tokens and a shared Tower.*

## 1. Research and design opportunity

We first explored reward loops, daily-game obligations, sunk costs and social commitments. Our original interview questions focused on MOBA players, but we could not justify limiting the study to one game genre. We revised them into **genre-agnostic, semi-structured interviews**, asking about motivations, stopping points, competing responsibilities and counter-examples. Five team members conducted **14 interviews** with people who had different gaming habits, including limited or no current play.

We organised the accounts into **seven story clusters**, then examined two contrasting stories in depth. **Story 1** suggested that restricting playtime does not necessarily change why someone wants to keep playing. **Story 5** showed that similar gaming hours can mean different things depending on a person's circumstances. Together, these stories shifted our focus from *reducing time* to *supporting deliberate priority choices*.


![Stories 1 and 5 leading to a design opportunity](https://raw.githubusercontent.com/CcYyYcC/DECO3500_Team3/main/research/analysis/design%20opportunity.jpg)

*Figure 2. Research synthesis connecting two refined stories to the design opportunity (Development Notebook, p. 7).*


Evidence: [User Research](https://github.com/CcYyYcC/DECO3500_Team3/wiki/User-Research) · [Interview records](https://github.com/CcYyYcC/DECO3500_Team3/tree/main/research/interviews)

## 2. Experience requirements

Our findings shaped three main requirements: **R1**, invite people to reconsider their priorities rather than impose gaming limits; **R2**, make activity allocation visible in a shared space without ranking people; and **R3**, use a simple physical gesture instead of repeated screen-based setup. Later testing also exposed a need for clearer state feedback, understandable time units and greater attention to privacy. These requirements were revisited rather than treated as fixed specifications.

Evidence: [Requirements](https://github.com/CcYyYcC/DECO3500_Team3/wiki/Requirements)

## 3. Concept exploration and decisions

We explored several directions through sketches, design-sprint activities and team discussion. **Sea Monster / Deadline Shark** made deadlines visible as an approaching threat; a related surfer concept used the same pressure metaphor. However, these ideas depended on measuring real-world task progress, which varied too much between activities. They also risked adding anxiety rather than encouraging reflection.

A **Revolver commitment** idea replaced measured progress with self-selected time units, but its weapon metaphor was unsuitable. **Conquest Wheel** retained planning and progression but introduced too many rules and moving parts. **Time as a Physical Landscape** was more direct: modular blocks represented planned and actual activity time. We kept its discrete, visible units while reducing the large physical timeline into smaller Tokens and one Tower.

![Physical Landscape concept](https://raw.githubusercontent.com/CcYyYcC/DECO3500_Team3/main/design/initial_concepts/05-physical-landscape.jpg)
*Figure 3. Physical Landscape helped shift the concept from pressure to visible time allocation (Development Notebook, p. 12).*

The theory exercises also influenced this shift. **Tangible Interaction** suggested replacing menus with physical manipulation (Ishii & Ullmer, 1997). **Slow Technology** informed gradual, ambient feedback (Hallnäs & Redström, 2001). A speculative **Responsibility Score** helped us identify the ethical danger of turning activity records into public judgements (Dunne & Raby, 2013).

Evidence: [Design Iterations](https://github.com/CcYyYcC/DECO3500_Team3/wiki/Design-Iterations) · [Concept frameworks](https://github.com/CcYyYcC/DECO3500_Team3/blob/main/design/frameworks/Miro_Design_Concepts.md)

## 4. Prototype development

The physical form was also simplified through iteration. A cylindrical Token could roll, while a twisting capsule added mechanical complexity. We selected a **rounded cuboid with two stable faces**, replaced three separate LEDs with an **8×8 matrix**, and used digital orientation sensing rather than a basic tilt switch. Further enclosure iterations reduced the Token from an early approximately 90 mm body to about **60 mm**, addressing cable clearance and component retention.

The demonstration compresses one hour into **eight seconds**. The intended cycle is **choose → flip → track → complete → transfer → reconsider**. Later internal development added wireless Token-to-Tower transfer and confirmation cues, although those additions should not be confused with verified long-term or natural multi-user use. The Tower presents individual records in two columns; one column can be driven by a simulated housemate. Side markers also support a planned-versus-recorded time comparison, carrying forward the Physical Landscape idea.

![Final interaction flow](https://raw.githubusercontent.com/CcYyYcC/DECO3500_Team3/main/design/interaction_flow/interaction-flip-track-transfer.jpg)
*Figure 4. The prototype's flip, timing and transfer-feedback sequence.*

Evidence: [Prototype build and usage](https://github.com/CcYyYcC/DECO3500_Team3/tree/main/prototype)

## 5. User evaluation and design iteration

The repository documents **two formative rounds**. Round 1 involved **three participants**, each using a Study Token and single-column Tower. Round 2, on **18 October**, involved **two participants** individually, using three Tokens and a two-column Tower with a **programmed housemate**. Both rounds used the eight-second demonstration.

The first round exposed unreliable flip recognition (**E1**), unclear block meaning (**E2**), ambiguous device states (**E3**), privacy concerns about displaying gaming (**E4**) and resistance to returning every hour (**E5**). E4 directly informed the move to **separate columns**. The second round showed that uncertainty remained around activity symbols, column ownership, state and transfer feedback; prompted social comparison also raised concerns about judgement.

We refined operation prompts and confirmation cues in later development, but should still test whether new users understand them without assistance. We also **kept the one-hour active restart** as a deliberate design choice: it offers a moment to reconsider an activity, although tests raised concerns about interruption and unrecorded partial hours. This is a design rationale, **not evidence that reflection improved**.

Evidence: [Round 1 and Round 2](https://github.com/CcYyYcC/DECO3500_Team3/tree/main/research/user_test) · [Combined evaluation analysis](https://github.com/CcYyYcC/DECO3500_Team3/blob/main/research/user_test/evaluation_analysis.md)

## 6. Outcome, limitations and next steps

The project demonstrates a tangible way to make completed activity time visible. However, neither evaluation round observed **two real housemates using the Tower together**, and an eight-second simulation cannot show the experience of an actual hour-long interruption. The study did not measure behaviour change. This accumulating display explores asynchronous social awareness rather than competition, but shared records may invite both conversation and unwanted comparison; optional disclosure and clearer activity legends require further work. USB-dependent operation also limits mobility in some settings.

Our next evaluation should involve two real users in their own shared space, followed by longer sessions testing the hourly checkpoint, feedback comprehension and privacy preferences.

## Who did what

| Team member | Main contribution |
| --- | --- |
| Bo Wang | Developed and refined Token–Tower interactions, including flip detection, timing, LED and vibration feedback, ESP-NOW communication, confirmation prompts, and shared time visualisation. Revised user evaluation protocols, organised and translated testing data, conducted NVivo thematic coding, and prepared qualitative and quantitative analyses. Organised the GitHub repository structure and documentation, and prepared the Design Process Overview by integrating research findings, design decisions, prototype development, and evaluation results. |
| Yiyang Qin | Conducted five in-depth interviews, analysed conflicts between gaming and everyday responsibilities, and developed user stories that helped shift the project from limiting gaming time to helping users decide how to spend their time. Compared and refined early concepts, helping shape the Time Tokens and Time Tower design. Handled component selection, budgeting, 3D modelling, printing, and assembly. Refined the size, internal layout, and structure through four rounds of fabrication and fitting, and documented the process through models, prototype photographs, and development records. |
| Yucheng Chen | Conducted early-stage user interviews and wrote up the transcripts that fed the first round of analysis. Owned the ethical analysis for the project, covering the ethical disclaimer worksheet, the consent and data-handling decisions for both evaluation rounds, the limits of what the team was willing to track, and the questions left unresolved; wrote the Ethical Considerations wiki page and revised it after Round 2. Built the project wiki from scratch, setting up the page structure, sidebar navigation and cross-links, and writing or editing the content across all pages. Managed the GitHub repository, restructuring it to match the assignment deliverables, repairing broken documentation links and image paths after the restructure, and keeping the weekly records and design material filed where they could be found. Produced the A2 poster copy and the A5 brochure text. |
| Zhaoguo Huang | Contributions focused on user research, evaluation planning and insight synthesis. Work included developing and revising testing protocols for Time Tokens and Time Tower, covering task scenarios, facilitator scripts, observation points and interview questions. Bilingual interview transcripts from three participants were reviewed and organised to identify issues around display clarity, recording in shared spaces, privacy and comparison pressure.
A further testing protocol was prepared to examine responses to simulated housemate records, activity switching and viewing the Tower while moving through shared spaces. These findings and evaluation questions supported proposed design improvements and project documentation. |
| Yuming Zhong | User research and interviews |

## References

- Dunne, A., & Raby, F. (2013). *Speculative everything: Design, fiction, and social dreaming*. MIT Press.
- Hallnäs, L., & Redström, J. (2001). Slow technology—Designing for reflection. *Personal and Ubiquitous Computing, 5*(3), 201–212. https://doi.org/10.1007/PL00000019
- Ishii, H., & Ullmer, B. (1997). Tangible bits: Towards seamless interfaces between people, bits and atoms. *CHI '97*, 234–241. https://doi.org/10.1145/258549.258715
