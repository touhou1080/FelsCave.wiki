## Requirements

### Core experience
1. Deliver a stable cave scene in Unity with first-person navigation and hotspot interactions.
2. Show high-definition mural images and concise text when the visitor triggers a hotspot.
3. Provide a minimal dialogue flow with a guide character who can lead the visitor to at least one mural via a reliable path.

### Visual quality and readability
4. Complete a lighting pass that makes murals clearly readable.
5. Set baseline UI readability: minimum body text size 24 pixels, contrast ratio at least 4.5 to 1 for captions and labels.
6. Ensure material and ground transitions are visually consistent in the cave.

### Performance and build
7. Desktop target: at least 60 frames per second at 1080p, initial load under 10 seconds, memory within budget defined by the team.
8. WebGL target: at least 30 frames per second at 720p, initial load under 15 seconds, memory within budget defined by the team.
9. Implement asset slicing, levels of detail, occlusion culling, texture compression, and streaming where beneficial.
10. Provide working builds for desktop and WebGL that pass smoke tests for load, first interaction, guide to mural path, and peak memory.

### Content, compliance, and documentation
11. Integrate the first mural with final text, dialogue, and background context provided by stakeholders.
12. Prepare an asset ledger with source and license, a contributor credit list, and a short CARE alignment note in the final documentation.
13. Provide a developer guide that covers scene structure, asset pipeline, content import steps, and build instructions.

### Optional scope
14. Boat-ride prelude remains optional. Begin only after the core scene meets the performance and readability gates stated above.
15. VR remains exploratory. Deliver a brief feasibility note and a minimal prototype if time allows, without affecting the core delivery.

## Project-level acceptance criteria

- Hotspot at the first mural shows a high-definition image and text with no blur or aliasing when the camera is within two meters.
- Three consecutive successful guide runs from spawn to the mural with zero collisions on the target desktop machine.
- No visible seams on ground materials under the standard exposure preset used for demos.
- Desktop build achieves the stated frame rate, load time, and memory targets. WebGL build achieves the stated frame rate, load time, and memory targets.
- The asset ledger, contributor credits, and CARE note are included with the release package.
- A new developer can set up and run the project in less than 30 minutes using the developer guide.

## Constraints

1. The dataset is fixed. No new on-site capture will be available. Use the stakeholder supplied model and validate quality during integration.
2. No budget is available. Use only stakeholder provided assets or legally usable assets with clear licenses.
3. Team hardware is limited. Performance work must follow the defined budgets and rely on slicing, compression, and streaming.
4. Exhibition and demo hardware may vary between the development workstations used in the HIVE and external devices. Define minimum and recommended specifications and test across a small matrix.
5. Repository and build size must remain manageable. Use large file storage where needed and keep binary assets organized by module.
6. The semester timeline limits capacity. Optional items cannot reduce the quality of the core scene.

---
