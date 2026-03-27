# Sprint 5 – Week 1: Task Alignment & Final Polishing

**Date:** Mar-20, 2026  
**Location:** HIVE (ANU)  
**Attendance:** Stakeholders (Ash, Chris), Project Team  

## Objectives
* Align project optimizations based on the latest stakeholder feedback (Ash & Chris).
* Assign ownership for Sprint 5 development, focusing on environmental fixes, NPC logic, and deployment readiness.
* Confirm delivery timelines for cultural assets (scripts, music) and evaluate technical feasibility (Web vs. App).

## Agenda
1. **Interaction & Animation:** Refinement of character walking effects, hand models, and lighting animation fluidity.
2. **Environment & Visual Fixes:** Patching 3D model gaps, modeling missing exterior rocks, and restoring mural clarity.
3. **NPC & Guidance Logic:** Replacing models (Dog vs. Human), closing instruction gaps, and adding AI-generated voiceovers.
4. **Technical & Deployment:** Cross-platform web testing (iOS/Android), server credentials, and project documentation standards.

## Meeting Decisions

| ID | Task | Key Outputs | Acceptance Criteria | Assignees |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **Exterior & Entrance Modeling (#46)** | 1. New rock models above cave entrance.<br>2. Updated exterior scenery. | 1. Entrance looks structurally complete and natural from the boat.<br>2. No visible skybox clipping or hollow areas. | Hongyue Yu |
| **2** | **Model Patching & Mural Clarity (#45)** | 1. Fixed slicing gaps/seams.<br>2. High-res texture restoration for murals. | 1. No visible cut marks in the environment.<br>2. Educational murals are clearly legible after optimization. | Dongkai Wang |
| **3** | **NPC & Animation Overhaul (#42, #44)** | 1. Human guide model + walking animations.<br>2. High-quality player avatar + hand models. | 1. NPC walks naturally (no gliding).<br>2. Lighting ritual animations (clapping/grabbing) are smooth. | Zhongwei Zhang |
| **4** | **Interaction Logic & UI Fixes (#41)** | 1. Optimized NPC dialogue triggers.<br>2. Subtitle speed control & text box positions. | 1. No instruction "gaps" where users feel lost.<br>2. Users clearly understand operation methods via UI hints. | Zhongwei Zhang; Jianing Liu |
| **5** | **Environment & Asset Polish (#43)** | 1. Realistic coconut leaf pile layering.<br>2. Integration of local music & AI voiceovers. | 1. Leaf pile looks dense and sits naturally on the floor.<br>2. Audio assets (provided by Ash) function correctly. | Zhongwei Zhang; Project Team |
| **6** | **Web Development & Deployment (#38, #39)** | 1. Web front-end interface.<br>2. Server/Domain credential verification. | 1. Responsive WebGL build tested on iOS/Android.<br>2. Contingency: Switch to App if Web performance fails. | Yam Lau; Yuxi Liu |
| **7** | **Content & Documentation (#37)** | 1. Finalized historical scripts.<br>2. Project handover documentation. | 1. All placeholders replaced with official stakeholder text.<br>2. Document follows the template provided by Ash. | Yam Lau; Xinyu Yang |

---

## Discussion Points
* **Cultural Confirmation:** The final identity of the guide (Human vs. Dog) is pending confirmation from local community members via the stakeholders.
* **Technical Constraint:** Mobile browser performance is a priority. If 3D model complexity prevents a smooth web experience on iOS/Android, the project will pivot to a native App delivery.
* **Instructional Gaps:** The team identified specific points in the NPC sequence where the user lacks direction; supplementary prompts will be added.

## Action Items

| Action | Responsible | Due Date |
| :--- | :--- | :--- |
| **Final Content:** Provide detailed text for boat tour, dialogue, and murals. | Stakeholders (Ash, Chris) | April 30 |
| **Local Assets:** Provide authentic music tracks and documentation templates. | Stakeholders (Ash, Chris) | April 30 |
| **Sprint 5 Development:** Complete NPC logic overhaul and model gap patching. | Project Team | Sprint 5 |
| **Platform Test:** Report on WebGL performance across mobile devices. | Project Team | April 15 |