# Sprint 6 Group Retrospective

**Project:** Fels Cave Experience  
**Date:** May 8, 2026

**What Went Well**

*   **Enhanced User Experience & Guidance:** 
    During this final sprint, we successfully transitioned from core development to a high-level quality control phase. We implemented a dynamic HUD UI system that provides adaptive on-screen guidance for both PC and mobile users. By adding a virtual joystick and interactive hints for the "Lighting Ritual," we significantly lowered the learning curve. Additionally, the integration of AI-generated voiceovers for the boat tour added professional narration, fulfilling our goal of creating an immersive educational experience.

*   **Platform Stability & Optimization:** 
    The team achieved a major milestone by resolving mobile WebGL rendering issues. We refactored the project’s input handling using Unity’s new Input System, allowing for a unified interface across keyboard, controller, and touch screens. To ensure 100% accessibility, we successfully published a high-performance Android APK as a native alternative to the WebGL build. Technical documentation confirmed our success in optimizing 3D assets from 2GB to 200MB while maintaining visual fidelity.

*   **Comprehensive Handover Preparation:** 
    We prioritized the "Technical Truth" documentation to ensure project sustainability. This included detailed manuals for the system architecture, 3D asset pipelines, and Node.js website deployment. These documents provide the stakeholders with a clear, step-by-step roadmap to host, update, and maintain the application independently.

**What Could Have Gone Better**

*   **Stakeholder & Infrastructure Blockers:** 
    A significant challenge was the late-stage realization that official server credentials would not be provided. This required a quick reallocation of resources to pivot our strategy from "Direct Deployment" to a "Comprehensive Handover Model." While we mitigated this by creating a detailed manual, it added pressure to the final integration timeline.

*   **Refactoring & Integration Complexity:** 
    The process of refactoring scattered input logic into a unified system was more time-consuming than expected. Additionally, identifying "guidance gaps" and narrative hitches occurred during late-stage integrated testing, which pushed the final "Bug Scrub" closer to the deadline. This left less buffer time for final aesthetic polishing.

*   **Testing & Budget Constraints:** 
    Due to budget and hardware limitations, cloud server hosting was not feasible, meaning the project currently runs in a local web environment. We also identified that while UI adaptation was successful, more frequent testing across a wider variety of mobile screen aspect ratios earlier in the sprint could have streamlined the layout adjustment process.

**Action Items & Lessons Learned (Project Conclusion)**

*   **Prioritize Infrastructure Early:** 
    In future projects with external clients, "Infrastructure and Access" (server credentials, hosting permissions) should be confirmed at the project's start to avoid late-stage changes in delivery scope.

*   **Early UX Stress Testing:** 
    Implementing formal "User Experience Stress Tests" and "Blind Testing" earlier in the development cycle would help identify interaction logic gaps before final assets are integrated, reducing the need for iterative corrections during the build process.

*   **Data-Driven UI & Input Abstraction:** 
    Adopting a more data-driven approach for UI prompts and a clearer input abstraction layer from Day 1 would simplify platform expansion and reduce manual maintenance when supporting multiple devices.

*   **Strict Feature Freeze:** 
    Establishing a mandatory "Feature Freeze" at least one week before handover is essential. This allows the team to dedicate a full block of time exclusively to cross-platform verification and final technical debt clearance, ensuring a highly stable final product.