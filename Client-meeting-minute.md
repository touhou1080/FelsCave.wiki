# Client Meetings — Fels Cave Experience

## Table of Contents
- [Sprint 1](#sprint-1)
  - [Week 1](#sprint-1-week-1)
  - [Week 2](#sprint-1-week-2)
  - [Week 3](#sprint-1-week-3)
- [Sprint 2](#sprint-2)
  - [Week 1](#sprint-2-week-1)
  - [Week 2](#sprint-2-week-2)


<a id="sprint-1"></a>
## Sprint 1

<a id="sprint-1-week-1"></a>
### Week 1

**Location:** HIVE

 **Attendance:** Stakeholder (Ash Lenton,Christopher Ballard, Kit Nelson), Project Team

 **Agenda**

- Confirm project baseline and delivery targets
- Review dataset scope and missing geometry
- Clarify supporting materials

**Discussion points**

- **Baseline confirmed:** 3D reconstruction; video-game–style simulation; web client delivery.
- **Dataset:** Focused on cave paintings; **ground surface is missing** → team can model absent terrain.
- **Materials:** Slides on Fels Cave and technical documents will be provided to support implementation.

**Action Items**

| Action                                             | Responsible  | Due Date     |
| -------------------------------------------------- | ------------ | ------------ |
| Share slides and technical docs to team repository | Stakeholder  | Next meeting |
| Draft modelling plan (method, tools, estimate)     | Project Team | Next meeting |

------

<a id="sprint-1-week-2"></a>
### Week 2

**Location:** HIVE

 **Attendance:** Stakeholder (Ash Lenton,Christopher Ballard, Kit Nelson), Project Team

 **Agenda**

- First playable target in engine
- Interpretive content (labels)
- Gamification & tour concepts
- VR options

**Discussion points**

- **Engine target:** Fully realised cave model in Unity for navigation and context.
- **Interpretation:** Information pop-ups at key rock-art motifs (museum label style).
- **Gamification:** Consider NPCs (tour-guide role).
- **Platforms:** Explore VR options; plan for audiences (community, tourists, researchers, site managers) and outputs (web, mobile).

**Action Items**

| Action                                                       | Responsible  | Due Date     |
| ------------------------------------------------------------ | ------------ | ------------ |
| Make the plan for the first Semester                         | Project Team | Next meeting |
| Use different software to generate one part of the whole model, and decide use which software based on the effect of the model. | Project Team | Next meeting |

------

<a id="sprint-1-week-3"></a>
### Week 3

**Location:** HIVE

 **Attendance:** Stakeholder(Ash Lenton,Christopher Ballard), Project Team

 **Agenda**

- 3D model source decision
- Level-of-detail approach
- Early gameplay

**Discussion points**

- **Model source:** Stakeholder can provide 10 GB simplified 3D model. Two approaches:

  1. Generate model per section, merge in Blender; or
  2. Directly use provided model.

- **Build strategy:** Create low-poly base for performance; import to Unity; use high-resolution textures mesh only for painting areas. Build from ground up and merge incrementally. 

  Priority area captured (Wed morning) to guide quality bar.

- **Experience:** Add early gameplay elements (soundscape, lighting, companions(pets), NPCs).

**Decisions**

- Proceed with provided simplified model as baseline; keep sectional reconstruction as fallback for missing areas.

**Action Items**

| Action                                                    | Responsible  | Due Date     |
| --------------------------------------------------------- | ------------ | ------------ |
| Obtain and validate 10 GB model; document import pipeline | Tech Lead    | Next meeting |
| Try using a hypothetical standard to generate models      | Project team | Next meeting |

------




<a id="sprint-2"></a>
## Sprint 2

<a id="sprint-2-week-1"></a>
### Week 1

**Location:** HIVE

 **Attendance:** Stakeholder (Ash Lenton,Mem Wilson, Kit Nelson), Project Team

**What results has our team delivered**

Everyone generate the part of the whole model through RealityScan, according to the standard as follows:

- Target triangle count: 300000
- Custom maximal resolution: 1024x1024
- Export format: Model: .obj + Texture: .jpg/png

**Feedback from the client**

The content the project team have worked on has already gotten off to a good start.

 **Agenda**

- NPC guide look
- Content requests from stakeholder

**Discussion points**

- **Experience alignment:** Map learning goals to in-cave interactions.
- **Art & NPC:** Define terrier dog NPC look as the guide. Prepare painting assets + descriptions.
- **Stakeholder inputs :**
   – Descriptive texts for paintings(Mem Wilson)
   – Dialogue lines for terrier NPC
   – full-view video to help merge generated components.

**Action Items**

| Action                                                       | Responsible  | Due Date     |
| ------------------------------------------------------------ | ------------ | ------------ |
| Dialogue lines for terrier NPC（texts, dialogue）            | Mem Wilson   | 10.2         |
| Descriptive texts for paintings                              | Mem Wilson   | 10.2         |
| full-view video to help merge generated components.          | Stakeholder  | Next meeting |
| use blender to merge models generated by each individual into a single model | Project team | Next meeting |
| generate a Unity demo                                        | Project team | Next meeting |

------

<a id="sprint-2-week-2"></a>
### Week 2

**Location:** HIVE

 **Attendance:** Stakeholder (Ash Lenton), Project Team

**What results has our team delivered**

- Everyone generate the part of the whole model through RealityScan, according to the standard as follows: 

  **PS:** The model generated last week had difficulty reflecting detailed parts (such as murals), so the generation parameters of the model were increased and the model was regenerated.

  - Target triangle count: 100000  
  - Custom maximal resolution: 8124x8124
  - Export format: Model: .obj + Texture: .jpg/png
-  We try to merge the model generated by each individual into a single model, but found our computer cannot merge such a large model.
- Therefore, in order to study how to import models into Unity and how to use Unity to enable us to control a character walking in a cave, we used the simplified model provided by kit.
- As a result, we showcased a unity demo (basic game scene containing a cave model) to the stakeholders, where the character moves through the cave from a first-person perspective.

**Feedback from the client**

The project team's basic game model made in Unity is perfect.

 **Agenda**

- Import detailed cave model to Unity
- Plan interaction features
- Quality targets

**Discussion points**

- **Next tasks:** Detail UI; painting & video media integration; tour-guide narration; expand gameplay.
- **Quality:** Team will attempt a higher-definition re-generation using a new device while keeping current scene as a stable baseline.

**Action Items**

| Action                                                       | Responsible  | Due Date            |
| ------------------------------------------------------------ | ------------ | ------------------- |
| Formulate next tasks: develop interaction functions,such as detail UI, Paintings and Videos. A tour guide to introduce the cave. More gameplay parts. | Project Team | The end of Sprint 2 |
| Import the better cave model in Unity and display the visiting effect | Project Team | The end of Sprint 2 |




