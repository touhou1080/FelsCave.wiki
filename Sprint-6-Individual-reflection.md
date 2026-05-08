## Xinyu Yang

### What went well

During this final sprint, I successfully pivoted from core development to a high-level quality control and project wrap-up role. I took the lead in playtesting the experience from a user-centric perspective, which allowed me to identify several friction points in the mobile navigation. As a result, I directed the implementation of explicit UI guidance prompts and interactive hints that significantly lowered the learning curve for the "Lighting Ritual" and NPC engagement. I also oversaw the successful dual-platform release, ensuring the Android APK was published as a high-performance alternative to the WebGL build. Furthermore, I contributed significantly to the "Technical Truth" documentation, specifically authoring the system architecture and the step-by-step deployment guide to ensure a professional and seamless handover to the stakeholders.

### What could have gone better

A major challenge this sprint was the realization that the stakeholders would not be providing official server credentials or web domain access for direct deployment. While we had a contingency plan, this required a late-stage reallocation of effort toward creating an even more detailed "Deployment & Maintenance" manual rather than performing the live deployment ourselves. Additionally, while we ultimately solved the performance issues on devices like the iPhone 14, the extensive time required for shader optimization and memory management meant that the final "Bug Scrub" was performed closer to the deadline than I had originally planned, leaving less buffer time for aesthetic polish.

### What I could try differently next time

In future projects with external clients, I would prioritize "Infrastructure & Access" discussions much earlier in the project lifecycle to confirm deployment permissions before the final sprint begins. This would avoid a late-stage shift in documentation scope. I would also implement a formal "User Experience Stress Test" phase earlier in the development cycle to catch logic gaps before the final UI is finalized. Finally, I plan to establish a "Feature Freeze" at least one week prior to handover to dedicate a full block of time exclusively to final polish and cross-platform verification, ensuring that technical debt is fully cleared before the project is delivered.

## jianing Liu
### What went well

This sprint mainly focused on the HUD UI system. I added on-screen guidance to help players understand the controls more easily. On PC, the HUD shows movement, camera control, interaction, and mural exit instructions. On mobile, it shows joystick movement and right-side screen dragging for camera control. The HUD also changes based on the player’s current situation, such as showing interaction hints only when an interactable object is available.

### What could have gone better

The HUD still needs more testing on different devices. Some UI elements may need better positioning or scaling, especially on mobile screens. Also, the interaction hints need to be carefully linked with the interaction system so they appear and disappear at the correct time.

### What I could try differently next time

Next time, I could design the HUD layout earlier before implementing it. I should also test the UI more often on both desktop and mobile. This would help make the controls clearer and improve the overall player experience.