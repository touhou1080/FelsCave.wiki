# Sprint 6 – Week 1: Multimedia Refinement & Mobile Porting

**Date:** Apr-24, 2026  
**Location:** HIVE (ANU)  
**Attendance:** Xinyu Yang, Zhongwei Zhang, Jianing Liu, Dongkai Wang, Hongyue Yu, Yam Lau, Yuxi Liu

## Objectives
* Execute the redo of cinematic video assets to meet high-fidelity standards for mobile.
* Complete the functional migration of interaction logic from PC to Mobile WebGL.
* Confirm the critical path for textual content integration based on the April 30 stakeholder deadline.

## Agenda
* **Video Production:** Reviewing the new cuts for the boat tour and cave intro; ensuring synchronization with the 3D environment.
* **Mobile Migration:** Transitioning the First-Person Controller and interaction Raycasts to touch-based inputs.
* **Content Tracking:** Final follow-up on the historical scripts required for the final UI pass.

## Meeting Decisions

| Task | Key Outputs | Acceptance Criteria | Assignees |
| :--- | :--- | :--- | :--- |
| **Cinematic Video Redo ** | * High-res re-rendered video files.<br>* Smoother transitions between scenes. | * Video resolution is optimized for WebGL streaming.<br>* Narrative flow is improved and logical. | Hongyue Yu |
| **PC to Mobile Logic Porting** | * Mobile-compatible interaction scripts.<br>* Optimized shader variants for mobile browsers. | * Core game logic (Lighting Ritual, NPC triggers) functions on iOS/Android browsers. | Dongkai Wang; Yuxi Liu; Yam Lau  |
| **Mobile UI Layout Drafting** | * Responsive UI wireframes for mobile.<br>* Placeholder touch-button mapping. | * UI elements do not overlap on 16:9 or 19.5:9 mobile screens.<br>* Text remains legible on smaller displays. | Zhongwei Zhang; Jianing Liu|
| **Stakeholder Content Tracking** | * Formal reminder sent to Ash/Chris.<br>* Inventory of missing text fields. | * Confirmation received that text will arrive by April 30.<br>* Placeholder system is ready for quick replacement. | Xinyu Yang |

---

## Discussion Points
* **Hardware Performance:** Initial tests show iPhone 15 works, but older models like iPhone 14 are showing frame drops; optimization of draw calls is required immediately.
* **Video vs. Performance:** The new video content must be compressed efficiently to ensure the WebGL build doesn't crash due to memory overhead.

## Action Items

| Action | Responsible | Due Date |
| :--- | :--- | :--- |
| **Video Compression:** Test different bitrates for mobile web compatibility. | Hongyue Yu | May 01 |
| **Mobile Migration:** Finish porting the NPC navigation logic to the mobile scene. | Zhongwei Zhang | May 01 |
| **Content Readiness:** Prepare the Unity Localization/String tables for Chris's text. | Jianing Liu | April 30 |