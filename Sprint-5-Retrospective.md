What Went Well

Environmental Realism and Visual Presentation Improved Significantly

This sprint, the team achieved strong progress in enhancing the environmental realism and overall visual quality of the project. Based on stakeholder-provided reference materials, we refined the surrounding environment of the cave so that it more accurately reflects the real geography and the cave’s historical location prior to the earthquake. At the same time, the model-related work was completed to a high standard, with key mural details preserved clearly for the user experience. We also improved scene presentation through visual solutions such as using a black skybox to hide seams between cave model components, which greatly strengthened immersion and overall polish.

NPC Interaction and Movement Became More Natural and Usable

The team also made meaningful improvements to the NPC system. On the interaction side, the dialogue experience was refined by introducing a space-key function that allows players to first skip the typing effect and then continue the conversation on the next press, supported by a clear on-screen prompt. On the presentation side, the original placeholder NPC concept was further developed into a more culturally appropriate human guide, improving narrative consistency and immersion. Technically, the team resolved several issues in the NPC movement pipeline by debugging the interaction between dialogue scripts, movement scripts, NavMeshAgent, and Animator settings. In addition, by combining root motion with NavMeshAgent, we reduced foot sliding and achieved more grounded and realistic movement behaviour.

Deployment and Testing Workflow Continued to Advance

Another major achievement this sprint was the team’s continued progress on deployment and platform testing. The Unity scene developed and modified by team members was successfully extracted and converted into a WebGL build, and the supporting website was updated with new functionality to load the WebGL experience. The team also carried out performance testing on both PC and mobile devices, which provided valuable evidence for evaluating the feasibility of the final delivery platform. These efforts helped us better understand both the strengths and the technical limitations of the current deployment pipeline.


What Could Have Gone Better

Mobile Performance Risks Were Identified Too Late

The most significant challenge this sprint remained performance on mobile devices. Although the WebGL build was successfully produced and integrated into the website, performance on mobile was still unsatisfactory, and Unity WebGL showed clear limitations in mobile browser environments. In retrospect, if testing and optimisation had started earlier, the team would have had more time to refine components, adjust build settings, and improve the loading experience. Because these issues became most visible during later-stage integrated testing, they created additional pressure near the end of the sprint and forced the team to consider contingency solutions, such as playing a recorded introduction video before users enter the cave.

Integration Issues Across Systems Took Longer Than Expected

A second area that could have gone better was the timing of system-level issue discovery. Several problems only became fully visible once multiple subsystems were connected together. For example, gaps in NPC instruction flow were only clearly identified during integrated UX testing, and debugging NPC behaviour took longer than expected because dialogue logic, input handling, movement scripts, animation systems, and test scripts all influenced one another. As a result, solving one problem often exposed another related issue elsewhere in the pipeline. This indicates that earlier end-to-end walkthroughs and staged integration checks would have reduced confusion and improved efficiency.

Terrain and Animation Complexity Increased Iteration Cost

The complexity of the cave terrain also created technical challenges for the NPC system. Due to uneven surfaces and height differences, NPCs occasionally showed jittering and unstable movement, suggesting that the current balance between root motion and NavMeshAgent still requires further tuning in non-flat environments. In addition, some custom animations had to be created from scratch because suitable assets were unavailable. While this provided more artistic control, it also slowed iteration, particularly when animation work and gameplay logic needed to be adjusted at the same time.

External Dependencies Still Introduced Uncertainty

As in the previous sprint, some important project dependencies remained outside the team’s direct control. Final historical scripts and local music from stakeholders were still pending, which increased uncertainty around final content integration and limited how far some front-end and interaction work could be completed with confidence. In addition, the unresolved question of whether the final experience should rely on WebGL delivery or require a native app pathway meant that some deployment decisions could not yet be finalized.

Action Items for Next Sprint

Action 1: Start Performance Testing and Optimisation Earlier

For the next sprint, the team should begin mobile and cross-platform performance testing much earlier in the development cycle. This includes introducing performance monitoring and debugging tools sooner, systematically reviewing asset complexity, and exploring website-side and WebGL build-setting optimisations before final integration. Earlier testing will reduce late-stage risk and provide more time for meaningful performance improvements.

Action 2: Use More Structured Staged Integration and UX Walkthroughs

The team should adopt a more staged approach when integrating complex systems such as dialogue, NPC movement, input logic, and animation. Before making changes, responsibilities across scripts should be mapped more clearly so that debugging can be carried out more systematically. In addition, earlier logic walkthroughs and blind UX testing sessions should be introduced to identify guidance gaps and interaction issues before they become embedded in the full system.

Action 3: Plan Earlier for Navigation Constraints and External Assets

For upcoming work, the team should assess terrain, collision, and navigation constraints earlier whenever NPC movement is involved, and prepare animation references in advance to reduce time spent on repeated iteration. At the same time, stakeholder-dependent assets such as historical scripts, tour text, and music should be tracked more aggressively with firmer internal deadlines, so that the team has enough buffer for final integration, testing, and deployment decisions.