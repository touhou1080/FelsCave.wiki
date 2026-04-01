**What Went Well**

* **This sprint, we made solid progress in improving the cave environment, NPC interaction, and deployment workflow. Based on stakeholder reference materials, we refined the surrounding environment of the cave so it better matches the real geography and historical records. We also improved the overall visual presentation by preserving important mural details and using scene-level solutions to make the environment feel more polished and immersive.

* **We also improved the NPC system from both technical and user-experience perspectives. Dialogue interaction became smoother through the addition of a skip/continue input flow with a clear on-screen hint. NPC movement was further refined through debugging across dialogue, movement, animation, and navigation systems, and the use of root motion with NavMeshAgent helped make movement feel more natural and realistic.

* **In addition, the team continued advancing deployment and project coordination. We successfully converted the updated Unity scene into a WebGL build, expanded the website to support loading the experience, and carried out testing on both PC and mobile. At the same time, stakeholder feedback remained positive, and planning for the next sprint helped keep the team aligned for final integration and delivery.

**What Could Have Gone Better**

* **The main issue this sprint was mobile performance. Although the WebGL version was successfully built and deployed, performance on mobile devices was still not ideal. These limitations were identified relatively late, which reduced the time available for optimisation and led the team to discuss fallback solutions such as using a recorded introduction video before users enter the cave.

* **Another challenge was that some problems only became obvious during integrated testing. NPC guidance gaps, input conflicts, and movement issues were harder to identify early because multiple scripts and systems were affecting the same behaviour. In addition, uneven cave terrain and the need for custom animations increased iteration time and made tuning more difficult. External dependencies such as stakeholder-provided scripts and music also continued to create uncertainty for final integration.

**Action Items for Next Sprint**

* **Start mobile and cross-platform performance testing earlier, and introduce performance monitoring and optimisation earlier in the sprint.

* **Use more staged integration and earlier UX testing so issues in dialogue, NPC movement, and interaction flow can be identified before full system integration.

* **Track stakeholder-dependent assets more closely and evaluate terrain, navigation, and animation constraints earlier to reduce repeated iteration during final development.