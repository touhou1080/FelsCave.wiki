# Client Meetings — Fels Cave Experience

## Table of Contents
- [Sprint 1](#sprint-1)
  - [Week 1](#sprint-1-week-1)
  - [Week 2](#sprint-1-week-2)
  - [Week 3](#sprint-1-week-3)
- [Sprint 2](#sprint-2)
  - [Week 1](#sprint-2-week-1)
  - [Week 2](#sprint-2-week-2)
  - [Week 3](#sprint-2-week-3)
- [Sprint 3](#sprint-3)
  - [Week 1](#sprint-3-week-1)
  - [Week 2](#sprint-3-week-2)
  - [Week 3](#sprint-3-week-3)
- [Sprint 4](#sprint-4)
  - [Week 2](#sprint-4-week-2)
  - [Week 3](#sprint-4-week-3)
- [Sprint 5](#sprint-5)
  - [Week 1](#sprint-5-week-1)
  - [Week 2](#sprint-5-week-2)
- [Sprint 6](#sprint-6)
  - [Week 1](#sprint-6-week-1)
  - [Week 2](#sprint-6-week-2)

<a id="sprint-1"></a>
## Sprint 1

<a id="sprint-1-week-1"></a>
### Sprint 1-Week 1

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
### Sprint 1-Week 2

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
### Sprint 1-Week 3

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
### Sprint 2-Week 1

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
### Sprint 2-Week 2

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


<a id="sprint-2-week-3"></a>
### Sprint 2-Week 3

**Location:** HIVE (ANU)  
**Attendance:** Stakeholder (Mem Wilson), Project Team  


## What Results Has Our Team Delivered

- Presented the current cave model and an in-cave exhibition demo in Unity (first-person walkthrough).  
- Demonstrated the **basic interaction logic** for murals (trigger zones + UI prompt flow).  
- **Note:** Current cave visuals are not ideal; mural textures/details are not yet displayed in the scene.  


## Feedback from the Client (Mem Wilson)

- The Unity in-cave exhibition direction is appropriate.  
- For **Sprint 3**, focus on **a single mural first** — the first mural about the **cave’s chief** — to ensure depth and quality before scaling.  
- Mem will provide:  
  - Mural description  
  - Guide dialogue  
  - Cave background story  
- Deliver a **high-resolution version of the first mural** within Sprint 3.  

## Agenda

- Integrate the first mural (chief) assets and interactions into Unity.  
- Plan the guide narration flow and content placement in-scene.  
- Define quality targets for high-resolution mural capture and rendering.  
- Align all development work with **CARE principles** and prepare related documentation.  

---

## Discussion Points

- **Sprint 3 Focus:** Deliver a polished, high-definition first-mural experience with visuals, interaction, and narration.  
- **Content Pipeline:** Await Mem’s textual content; team prepares placeholders and integration hooks.  
- **Mini-game Concept:** Develop a “ritual to light the cave” as an onboarding/activation mechanic.  
- **CARE Alignment:**  
  - Follow CARE principles during development.  
  - For final submission, include:  
    1. Contributor attributions  
    2. How CARE guided the project  
    3. 1–2 reflective questions per CARE principle  
    4. A statement on project usage and permissions  
- **Documentation:** Provide a “how to develop this project” guide in the final deliverables.  

---

## Action Items

| Action | Responsible | Due Date |
| ------- | ------------ | -------- |
| Integrate **first mural (chief)**: import high-res texture, create interaction hotspot, and display detail UI | Project Team | End of Sprint 3 |
| Provide **mural description**, **guide narration**, and **cave background story** | Mem Wilson | End of Sprint 3 |
| Produce **high-resolution mural assets** (capture, optimize), ensuring crisp readability in-scene | Project Team | End of Sprint 3 |
| Implement **mini-game: ritual lighting the cave** (simple sequence + feedback) | Project Team | End of Sprint 3 |
| Draft **CARE alignment plan**: map principles to design decisions; list 1–2 questions per principle | Project Team | End of Sprint 3 |
| Improve **cave visuals** (lighting, materials, performance) and ensure mural visibilityy | Project Team | End of Sprint 3 |
| Prepare **developer documentation** (“How to develop this project” build & content guide) | Project Team | End of Sprint 6 |
| Maintain **contributor attribution log** for final submission | Project Team | End of Sprint 6 |



<a id="sprint-3"></a>
## Sprint 3

<a id="sprint-3-week-1"></a>
### Sprint 3-Week 1

**Location:** HIVE (ANU)
 **Attendance:** Stakeholder (Ash), Project Team

## What Results Has Our Team Delivered

- Imported the **low-resolution cave model** into Unity and enabled a **first-person walkthrough**.
- Implemented **basic gameplay logic**:
  1. Player movement in Unity;
  2. Object interaction to **display images and related text** in-scene.

> Note: High-resolution model still too heavy for direct use; interaction flows are basic (no dialogue yet).

## Feedback from the Client (Ash)

- Direction is on track; keep iterating in Unity.
- Prioritise getting a **performant high-res slice** of the cave into Unity to validate framerate.
- Start prototyping a **minimal dialogue flow** to test narrative beats.

## Agenda

- Plan **mesh slicing** pipeline for the high-res cave so it can be imported and run in real time.
- Define a **baseline dialogue system** (simple UI + trigger zones) for scene narration.

## Discussion Points

- **Content Pipeline:** Move from low-res to **sliced high-res** meshes; test LODs and baking lightmaps.
- **Interaction MVP:** Keep UI simple and readable; ensure images/text pop up reliably at hotspots.
- **Risk:** File sizes and memory footprint; mitigate with mesh segmentation and texture compression.

## Action Items

| Action                                                       | Responsible        | Due Date            |
| ------------------------------------------------------------ | ------------------ | ------------------- |
| Slice high-res model for Unity import | Project Team       | The end of Sprint3 |
| Prototype basic **dialogue** (trigger → subtitle panel)      | Project Team       | The end of Sprint3 |
| Validate interaction hotspots (image + text display) on low-res scene | Project Team       | The end of Sprint3 |

------

<a id="sprint-3-week-2"></a>
### Sprint 3-Week 2

**Location:** HIVE (ANU)
 **Attendance:** Stakeholders (Ash, Chris, Mem), Project Team

## What Results Has Our Team Delivered

- Demonstrated the **high-resolution cave model** imported into Unity (initial pass).
- Continued integrating **core interaction logic** (movement, hotspot prompts, image&text display).

> Note: Brightness and material tuning still needed; further **slicing** of the high-res mesh required for performance.

## Feedback from the Client (Cris, Mem, Ash)

- **Cris:** Provided detailed **Fels Cave background** and context to inform narration and exhibition logic.
- **New Concept (Future Scope):** A **boat-ride approach experience** to Fels Cave with historical narration (to be considered **after** the cave scene is solid).
- **Mem & Ash:** Proceed with current cave scene; improve readability (materials and lighting).

## Agenda

- Continue **slicing** the high-res model for stability and FPS.
- **Adjust materials and lighting** for better visibility and texture readability.
- Maintain progress on the **dialogue flow** and trigger-based narration (align with Cris’ content).

## Discussion Points

- **Narrative Integration:** Start mapping Cris’ background info into short, subtitled beats; keep future boat-ride concept in backlog.
- **Visual Quality:** Increase luminance and contrast of key materials.


## Action Items

| Action                                                       | Responsible                 | Due Date            |
| ------------------------------------------------------------ | --------------------------- | ------------------- |
| Further **slice** and optimise high-res model; verify FPS on target hardware | Project Team                | End of Sprint 3  |
| **Tune materials and brightness**; ensure murals and rock details read clearly | Project Team                | End of Sprint 3  |
| Draft initial **narration script** based on Cris’ inputs; wire into dialogue UI | Project Team & Cris         | End of Sprint 3 |
| Park the **boat-ride prelude** concept in note (scope after cave scene) | Project Team & Stakeholders | End of Sprint 3  |


<a id="sprint-3-week-3"></a>
### Sprint 3-Week 3

**Location:** HIVE (ANU)  
**Attendance:** Stakeholders (Ash, Mem), Project Team

## What Results Has Our Team Delivered
- The **high-resolution cave model** is now **working with the game logic**.
- **Murals are clear** in the scene. When visitors click a hotspot, an **HD mural image** and **short text** appear.
- The **dialogue system** is live. Visitors can talk with the **guide NPC**. The guide can **lead visitors to a mural**.
- A **boat model** runs **outside the cave** as a **prototype** for a future boat-ride intro.

We still need a **lighting pass** for best mural reading. We also need **performance tuning** on the target PC.

## Feedback from the Client (Ash, Mem)
- Very positive. The client said we did **great work**. They want us to **focus on optimisation and polish next semester**.
- Keep the **boat-ride idea**, but it is **secondary**. The cave scene must be **stable and high quality** first.

## Agenda
Prepare a **Next-Semester Optimisation Plan**:
- **Game flow & triggers**,  
- **UI content & readability**,  
- **Visual quality & performance**,  
- **Bug fixes & QA**.

## Discussion Points
- **Game Logic** 
- **UI**
- **Visual Quality**
- **Boat Prelude**

## Action Items

| Action                                                                 | Responsible                 | Due Date              |
| ---------------------------------------------------------------------- | --------------------------- | --------------------- |
| **Game Logic:** Simplify triggers; check guide-to-mural path (navmesh, waypoints, collisions).        |  Project Team         | Next Semester  |
| **UI:** Short, clear captions; check **font size** and **contrast**; time the **subtitles** well.|  Project Team                  | Next Semester  |
| **Visual Quality:** Lighting pass for murals; add **LODs**, **occlusion culling**, and **texture streaming**; consider **light baking**.|  Project Team          | Next Semester  |
| **Boat Prelude:** keep optional until cave scene is polished.|  Project Team          | Next Semester  |


<a id="sprint-4-week-2"></a>
### Sprint 4-Week 2

**Location:** HIVE (ANU)  
**Attendance:** Stakeholders (Ash, Chris), Project Team

## What Results Has Our Team Delivered

### 1. Pre-Cave Boat Tour
- **NPC Navigation:** Implemented a wooden boat rowed by an NPC that transports users to the cave entrance.
- **Dynamic Narration:** The NPC provides a background introduction to Fels Cave during the journey. The rowing speed and dialogue are synchronized to ensure the narration concludes exactly as the user arrives at the island.

### 2. Cave Interior Interaction & Logic
- **Lighting Sequence:** The scene starts in total darkness. The NPC prompts the user to find a light source, triggering a UI guide to pick up coconut leaves.
- **Animation & Triggers:** Successfully implemented "pickup" and "clapping" animations. Once the user performs the strike action, the cave illuminates, and a confirmation prompt appears.
- **Mural Exploration:** The NPC guides the user to the murals. Interactive frames now appear when approaching a painting; clicking them opens a high-definition version with a detailed text description.

### 3. Web Deployment & Front-end
- **Performance Optimization:** Initial web testing is complete. While the PC version runs smoothly, we are addressing mobile performance bottlenecks by compressing the 3D model (target: reducing the current **2GB** size to a mobile-optimized range).
- **Front-end Progress:** UI design and front-end page construction are proceeding as planned.

## Feedback from the Client (Ash, Chris)
- The stakeholders expressed high satisfaction with the progress, particularly the immersive "dark-to-light" interaction and the synchronized boat tour intro.

## Agenda
**Content Integration & Deployment Preparation:**
- Transition from placeholder text to official historical narratives.
- Finalize asset compression for mobile accessibility.
- Confirm web hosting credentials for final delivery.

## Discussion Points
- **Script Refinement:** Moving from team-written prompts to stakeholder-approved historical content.
- **Technical Constraints:** Balancing 3D model quality with mobile browser loading speeds.
- **Server Infrastructure:** Requirements for official web deployment.

## Action Items

| Action | Responsible | Due Date |
| :--- | :--- | :--- |
| **Pre-Cave Boat Tour:** Provide official NPC commentary/historical script. | Stakeholders (Ash, Chris) | March 26 |
| **Cave Painting:** Provide detailed textual descriptions for HD mural pop-ups. | Stakeholders (Ash, Chris) | March 26  |
| **Tour Guide Dialogue:** Provide conversational scripts for NPC-led navigation. | Stakeholders (Ash, Chris) | March 26  |
| **Web Domain & Server:** Provide official credentials/details for final deployment. | Stakeholders (Ash, Chris) | April 30 |
| **Optimization:** Continue 3D model compression (2GB → [Target] MB). | Project Team | Sprint5 |
| **Front-end:** Finalize UI development and integrate with the web build. | Project Team | Sprint5 |



<a id="sprint-4-week-3"></a>
### Sprint 4-Week 3

**Location:** HIVE (ANU)  
**Attendance:** Stakeholders (Ash), Project Team

## What Results Has Our Team Delivered

### 1. Pre-Cave Boat Tour Optimization
- **Natural Navigation:** Refined the boat’s movement speed and trajectory to ensure a more fluid and natural arrival at the cave entrance.
- **Atmospheric Adjustment:** Improved the transition between the open sea and the cave approach to enhance immersion.

### 2. Cave Interior & Interaction
- **Cultural Interaction Logic:** Successfully implemented the "Coconut Leaf Lighting" sequence. This interaction is grounded in local customs and mythology, where users use coconut leaves to illuminate the dark cave.
- **Visual Refinement:** Added occluders and additional environmental details to the 3D cave model, significantly improving the visual depth and realism of the interior space.

### 3. NPC Guidance System
- **Instructional Logic:** Fully implemented the NPC guide’s logic to direct users through the experience. The NPC now actively prompts users on where to go and how to interact with the environment (e.g., triggering the lighting sequence).

## Feedback from the Client (Ash)
- **High Satisfaction:** Ash expressed great satisfaction with the current progress, particularly the implementation of the lighting mechanics and the optimized boat tour.
- **Validation:** The stakeholder reviewed the latest updates and the technical progress documented on the [GitHub Issues](https://github.com/touhou1080/FelsCave/issues) and approved of the current direction.

## Agenda
**Content Integration & Sprint 5 Planning:**
- Detailed presentation of the Sprint 5 roadmap to the stakeholder.
- Discussion on moving from prototype interactions to finalized narrative content.
- Addressing technical requirements for the upcoming development cycle.

## Discussion Points
- **Sprint 5 Goals:** Alignment on the key deliverables for the next phase, including further asset refinement and interaction polishing.
- **Narrative Integration:** Ensuring the local myths and customs (like the coconut leaf lighting) are accurately represented in the final script.
- **Performance Benchmarks:** Maintaining visual quality while ensuring the model remains optimized for web deployment.

## Action Items

| Action | Responsible | Due Date |
| :--- | :--- | :--- |
| **Sprint 5 Roadmap:** Finalize the task breakdown and assign roles for the next sprint. | Project Team | March 9 |
| **Model Optimization:** Continue refining cave model to ensure stable frame rates in web builds. | Project Team | Sprint 5 |
| **PBI Update:** Update the GitHub Project board to reflect Sprint 5 priorities discussed in the meeting. | Project Team | March 9 |


<a id="sprint-5-week-1"></a>
### Sprint 5-Week 1
**Location:** HIVE (ANU)  
**Attendance:** Stakeholder (Ash), Project Team

## What Results Has Our Team Delivered

### 1. Cave Interior Interaction & Visuals
- **Lighting Animation Optimization:** Refined the "coconut leaf lighting" sequence. The animation is now significantly smoother, and a hand model with corresponding animations has been integrated to enhance the first-person immersion.
- **Mural Restoration:** Identified and fixed low-resolution segments of the cave murals, ensuring consistent visual quality across all interactive paintings.

### 2. NPC Guide & Interaction Logic
- **Character Overhaul:** Replaced the temporary dog model with a new human NPC guide model to better align with the project's narrative and historical context.
- **Guidance Logic Refinement:** Further optimized the NPC's instructional triggers and movement logic within the cave.
- **Boat Tour Streamlining:** Removed the NPC guide from the boat tour segment and optimized the transition to focus on the environment and atmosphere during the approach.

### 3. Progress Review & Planning
- **Stakeholder Showcase:** Demonstrated the latest build to Ash, including the new hand animations and the human NPC guide. 
- **Sprint 5 Roadmap:** Presented the objectives and planned tasks for the upcoming Sprint 5.

## Feedback from the Client (Ash)
- **High Satisfaction:** Ash expressed great satisfaction with the current development progress, the visual improvements to the lighting mechanics, and the strategic direction for the next sprint.
- **Validation:** The implementation results and the roadmap (as documented in [GitHub Issues #1080](https://github.com/touhou1080/FelsCave/issues)) were formally reviewed and approved.

## Agenda
**Sprint 5 Transition & Content Polishing:**
- Finalize the transition of all placeholders to high-fidelity assets.
- Review and refine the script for the new human NPC guide.
- Prepare for the final integration of historical narratives provided by stakeholders.

## Discussion Points
- **Character Consistency:** Ensuring the new human NPC guide's animations and dialogue match the intended tone of the Fels Cave experience.
- **Technical Performance:** Monitoring the impact of the added hand model and high-res mural fixes on web-based loading times.
- **Sprint 5 Priorities:** Aligning team capacity with the remaining high-priority PBIs.

## Action Items

| Action | Responsible | Due Date |
| :--- | :--- | :--- |
| **NPC Script Update:** Revise dialogue prompts to better suit the human guide model. | Project Team | Sprint 5 |
| **Performance Check:** Verify that mural fixes haven't significantly increased the total build size. | Project Team | Sprint 5 |
| **Content Approval:** Finalize the narrative content with Ash for the upcoming integration. | Stakeholder (Ash) | Sprint 5 |
| **Content upload:** Stakeholder hopes to be able to convert the current project's display effect into a video and upload it to YouTube. | Project Team  | Sprint 5 |



<a id="sprint-5-week-2"></a>
### Sprint 5-Week 2

**Location:** HIVE (ANU)  
**Attendance:** Stakeholders (Ash, Chris), Project Team

## What Results Has Our Team Delivered

### 1. Cave Interior & Interaction Optimization
- **Enhanced UI Guidance:** Optimized instruction prompts and hint logic to ensure users clearly understand how to perform specific actions and interactions within the cave.
- **Movement Mechanics:** Successfully implemented character walking effects to increase the realism and immersion of the first-person experience.
- **Guidance Logic Refinement:** Further smoothed the NPC's instructional flow to minimize user confusion during transitions.

### 2. Environment & Visuals
- **Exterior Scenery Update:** Modified the landscape outside the cave based on actual historical and geographical content to ensure environmental accuracy.
- **Model Progress:** Stakeholders reviewed the partially completed exterior models and confirmed the current visual direction is correct.

### 3. Systematic Improvements
- **Bug Fixes:** Identified and resolved an issue related to the NPC model's exit logic (NPC Exit Bug).

## Feedback from the Client (Ash, Chris)
- The stakeholders are pleased with the visual progress and the optimization of the guidance system.
- Emphasis was placed on ensuring the project remains accessible via web browsers on mobile (iOS/Android), with a contingency plan to move to a native App if web performance is insufficient.

## Agenda
**Content Finalization & Technical Validation:**
- Finalize the script for all text boxes (Boat tour, Dialogue, Murals).
- Conduct comprehensive cross-platform testing (Web vs. App) on mobile devices.
- Integrate cultural assets (Music, NPC identity confirmation).

## Discussion Points
- **Cultural Authenticity:** The choice between a dog or human NPC model will be deferred to local community members for final confirmation.
- **Web Feasibility:** Discussion on whether the current 3D compression allows for a smooth mobile web experience or if an App-based delivery is required.
- **User Experience Gaps:** Identifying moments where users may feel "lost" between NPC instructions and adding supplementary cues.

## Action Items

| Action | Responsible | Due Date |
| :--- | :--- | :--- |
| **Content Script:** Provide detailed text for boat tour, dialogue, and murals. | Stakeholders (Ash, Chris) | April 30 |
| **Cultural Confirmation:** Confirm NPC model (Dog vs. Human) with local residents. | Stakeholders (Ash, Chris) | April 30 |
| **Local Music:** Provide authentic audio tracks for integration. | Stakeholders (Ash, Chris) | April 30 |
| **Documentation:** Provide templates formats for the project document. | Stakeholders (Ash, Chris) | April 30 |
| **AI Voiceover:** Generate AI-based voice for the boat guide narration. | Project Team | Sprint 6 |
| **Cross-Platform Testing:** Test performance on iOS/Android; evaluate Web vs. App. | Project Team | Sprint 5 |
| **UX Improvement:** Implement subtitle speed control and bridge instruction gaps. | Project Team | Sprint 5 |
| **Project Documentation:** Draft the comprehensive project document based on templates. | Project Team | April 30 |

<a id="sprint-6-week-1"></a>
### Sprint 6-Week 1

**Location:** HIVE (ANU)  
**Attendance:** Stakeholders (Ash, Chris), Project Team

## What Results Has Our Team Delivered

### 1. Multimedia & Cinematic Refinement
- **Video Content Redo:** Successfully re-rendered and updated key video segments to improve visual clarity and narrative impact within the cave experience.
- **Visual Consistency:** Ensured that the newly integrated video content matches the lighting and environmental aesthetic of the 3D cave model.

### 2. Platform Migration
- **Mobile Porting:** Initiated the comprehensive migration of project logic from the desktop environment to mobile platforms.
- **Performance Verification:** Verified that the core 3D assets and optimized shaders are functional on mobile web browsers (WebGL).

## Feedback from the Client (Ash, Chris)
- The stakeholders are pleased with the quality of the updated video content and the team's progress in adapting the experience for mobile accessibility.
- Confirmation was provided that all finalized historical scripts and textual assets will be delivered to the team by April 30.

## Agenda
**Asset Finalization and Technical Transition:**
- Finalize the delivery timeline for all textual content (Boat tour, Dialogue, Murals).
- Review the technical requirements for touch-based navigation vs. traditional mouse/keyboard controls.

## Discussion Points
- **Content Deadline:** Both the team and stakeholders agreed that April 30 is the definitive cutoff date for all narrative and textual assets to ensure integration before the final delivery.
- **Mobile Immersion:** Strategies to maintain high immersion on mobile devices, focusing on UI visibility and loading speeds.

## Action Items

| Action | Responsible | Due Date |
| :--- | :--- | :--- |
| **Content Scripts:** Provide finalized text for boat tour, murals, and NPC dialogue. | Stakeholders (Ash, Chris) | April 30 |
| **Mobile UI Mapping:** Develop the initial layout for touch-screen navigation prompts. | Project Team | Week 2 |
| **Optimization Check:** Perform initial stress tests on mobile browsers for the new video assets. | Project Team | Week 2 |

---

<a id="sprint-6-week-2"></a>
### Sprint 6-Week 2

**Location:** HIVE (ANU)  
**Attendance:** Stakeholders (Ash, Chris), Project Team

## What Results Has Our Team Delivered

### 1. Content Integration and Audio Enrichment
- **Text Implementation:** Successfully integrated all finalized historical scripts provided by Chris into the Unity UI system, replacing all placeholder content.
- **Voiceover Integration:** Added and synchronized professional-grade voiceovers for the video content to enhance storytelling and educational value.

### 2. Mobile Navigation and Control Optimization
- **Virtual Joystick System:** Implemented a virtual joystick for mobile devices, allowing users to navigate the 3D environment smoothly via touch screens.
- **Logic Calibration:** Optimized the movement physics to ensure fluid navigation on mobile platforms, preventing "jitter" or collision errors.

### 3. User Guidance and Experience (UX)
- **Interactive Prompts:** Added comprehensive on-screen guidance and "hint" logic to help users understand how to trigger the lighting ritual and follow the NPC guide.
- **Flow Optimization:** Improved the transition logic between the boat arrival and cave entry to prevent user confusion.

## Feedback from the Client (Ash, Chris)
- The stakeholders expressed high satisfaction with the "fluidity" of the mobile joystick controls.
- The voiceover integration was praised for adding significant depth to the historical narrative.

## Agenda
**Final Refinement and Deployment Readiness:**
- Conduct cross-platform verification of audio-visual synchronization.
- Perform a final "Bug Scrub" on the mobile navigation logic across different smartphone models.

## Discussion Points
- **Frictionless Navigation:** Identifying potential areas where a first-time user might feel "lost" and addressing them with supplementary UI cues.
- **Audio Balancing:** Ensuring that the voiceovers and background ambient sounds are correctly balanced for mobile speakers.

## Action Items

| Action | Responsible | Due Date |
| :--- | :--- | :--- |
| **Final Bug Scrub:** Identify and resolve any minor UI clipping or interaction logic errors. | Project Team | Week 3 |
| **Deployment Manual:** Draft a step-by-step guide for stakeholders regarding project hosting. | Project Team | April 30 |
| **Technical Truth Document:** Finalize the comprehensive project documentation for handover. | Project Team | April 30 |