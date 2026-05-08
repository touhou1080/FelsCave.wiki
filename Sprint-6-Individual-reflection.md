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


## Zhongwei Zhang
### What went well

This sprint, I focused on refactoring the project’s input handling system and improving UI adaptability across different devices. I reorganized the existing input logic and migrated it into Unity’s Input System, allowing keyboard, mouse, controller, and other device inputs to be managed through a unified interface.

By standardizing the input access layer in code, I reduced the dependency on device-specific input checks and made the control logic easier to maintain and extend. This also improved the consistency of player interactions across different platforms.

Another major improvement was the UI prompt system. I modified the prompt display logic so that the game can show different instruction text depending on the current input device. For example, keyboard users and controller users can now receive corresponding button prompts, which makes the interaction guidance clearer and more platform-friendly.

I also adjusted the UI layout to better support different screen aspect ratios and resolutions. By improving the layout structure and using more flexible UI adaptation settings, the interface can now remain more consistent across multiple devices and screen sizes.

### What could have gone better

One challenge I encountered was that the original input logic was scattered across different scripts, which made the refactoring process more time-consuming than expected. Some input behaviours were directly tied to specific devices, so they had to be carefully separated and rewritten to fit the new unified Input System structure.

Additionally, UI adaptation required more testing than expected. Different aspect ratios and resolutions exposed layout issues that were not obvious in the original development resolution. Some UI elements needed repeated adjustment to avoid overlapping, stretching, or being displayed in unsuitable positions.

The device-specific prompt system also required extra attention, because the displayed text had to stay synchronized with the actual input bindings. If the input binding changed but the prompt text was not updated correctly, it could confuse the player.

### What I could try differently next time

Next time, I would define a clearer input abstraction layer earlier in development, instead of allowing different systems to access device-specific inputs directly. This would make future platform expansion and input rebinding much easier.

I would also create reusable UI layout rules and test them on multiple common resolutions earlier in the sprint. This could help identify screen adaptation problems before the UI becomes too complex.

For the prompt system, I would consider building a more data-driven solution, where input prompts are automatically generated from the current control scheme and binding data. This would reduce manual maintenance and make the system more reliable when supporting multiple devices.

## Yuxi Liu

### what went well

In this sprint, I modified the node.js supported website to its final verssion which hold the function of loading introduction page, video and Unity WebGL build, while reduce the unnecessary function such as glb preview. I also finished the website documentation containing content like how to deploy the website from delivered zip file, and how to update the assets inside the web.

### what could have gone better

Due to budget limitation, we don't have the plan to deploy our website on a cloud server, which means our website may only run in a local web environment. 

### what I could try differently next time

If time and budget permits, I may try to learn how to apply for a cloud server and upload our website to it, so people connecting with different WiFi in different remote place could all have access to the website.

## Hongyue Yu
### What went well

I modify the island scene by adjusting the assigment of environment, the path points and the dialog. I generate a human voice in the content of new version background information about FelsCave by AI. Now the introduction is a boat journey with a aside describing.

## Dongkai Wang

### what went well
In this sprint, we collaborated to finish the project. I have tried to build the project on WebGL platform so that it could operate on a mobile phone browser. I looked up some technological documents and finally succeed, which is inspiring. And I have finished the Development Environment, Project Package and Unity Project Structure and 3D Reconstruction and Asset Pipeline parts in the handover document.

### what could have gone better
I should have made multiply builds to meet the different hardware level of different devices.
