## Yuxi Liu
### What went well
In this sprint, I successfully designed a web page which can load glb file and give user ability to view the model roundly by adjusting distance and angles with mouse and keyboard. It runs well both in PC and mobile devices.
### What could have gone better
I could have loaded Fels cave's 3D model instead of smaller temporary one if time permits. Now the ability of the web to hold big size models is still in question and waiting for test.
### What I could try differently next time
Add more features and functions to the web

## Zhongwei Zhang
### What Went Well
Visual Effects Implementation: Successfully implemented a smoke effect for falling coconuts leaf using a free Unity VFX package, which enhanced the environmental feedback and visual quality.

Shader Graph Optimization: Refined a custom Shader Graph by disabling the base mesh rendering (removing the default gray mesh) to focus exclusively on a semi-transparent outline effect. This achieved a cleaner, more stylized visual result for the highlighted objects.

Animation Technical Exploration: Proactively attempted to create custom skeletal animations for the coconut leaf swaying. Although not included in the final build, I successfully navigated the workflow from rigging to animation, gaining valuable technical experience.

Asset Integration & Adaptability: When custom asset production hit a bottleneck, I quickly pivoted to using Mixamo character animations, ensuring that the Sprint tasks were delivered on schedule.
### What Could Have Gone Better
Underestimation of Asset Requirements: While attempting to create first-person hand animations for the coconut leaf movement, I encountered difficulties due to a lack of compatible animation assets, which temporarily stalled development progress.

Suboptimal Camera Control Solution: I initially used a fixed-camera approach (similar to a cutscene) to handle the leaf-swaying sequence. However, implementing manual camera movement led to several technical issues regarding transition smoothness and positioning.

High Iteration Costs: Significant effort was invested in custom skeletal animations that were ultimately replaced. I should have validated the feasibility with a rapid prototype earlier in the process.
### What I Could Try Differently Next Time
Adopt Cinemachine Workflow: For any future requirements involving camera movement, POV switching, or cutscenes, I will prioritize using Cinemachine and Timeline. This will allow for professional-grade transitions (Dolly Paths, Blending) and significantly reduce debugging time.

Rapid Prototyping: Before committing extensive hours to complex custom assets (like rigging and skinning), I will use placeholders or primitive shapes to verify core mechanics and visual feel.

## Dongkai Wang
### What went well
In this sprint, my primary goal was to optimize the 3D model and textures so the project could run smoothly in a mobile web browser while maintaining acceptable visual quality.

To achieve this, I learned how to effectively reduce the triangle count of the model and lower texture resolution using Blender. I also learned the process of baking ambient occlusion and normal maps for the cave model. These techniques allowed us to significantly improve perceived visual quality while using a much lighter mesh and smaller textures.

Additionally, the provided photogrammetry data did not include the bottom section of the cave. I therefore created this missing portion myself and found appropriate rock textures to complete the floor of Felscave in a consistent and believable way.

### What could have gone better

During optimization, I tried using shaders I wasn’t very familiar with to improve the visual effect, which ended up costing quite a bit of time. In future work, I should prioritize approaches and techniques that I’m already comfortable with.

### What I Could Try Differently Next Time
Compared with simply optimizing the texture, Applying some lighting and post processing effect as well might be a good choice.

## HongYue Yu
### What went well
This sprint we exchange advice with StakeHolder, show what we have done and plan to do for this semester. 
My task is to implement the introduction of the project, it is a island scene about the FelsCave's surroundings. I coded a local man paddle a boat to take the visitor to the cave, while describing the history and background of the cave.
This is designed by stakeholder and our team, I think this part is necessary for the visitor to get to know the acknowledge before entering the cave.

### What could have gone better
The island scene is just a template, maybe it should be adjusted based on the real surroundings of the cave.
The paddling path, human model and animation is rough, just some resource from internet, which should be modified in the future.
The scene still contains huge resource, such as models, water and trees. To make true it can run on website, I will optimise the performace continuously.

## Jianing Liu
### What went well
This sprint I focused on implementing the interaction system between the player and NPC in the cave scene. I fixed several issues in the dialogue system so that conversations can be triggered correctly when the player interacts with an NPC. After the bug was fixed, the dialogue editor works properly again and the NPC can guide the player through the conversation flow.

In addition, I implemented an NPC guiding behavior that allows the NPC to lead the player to a specific location after a dialogue option is selected. This interaction is important for the visitor experience, because it helps guide users through the cave environment instead of letting them explore without direction. By combining the dialogue system with navigation behavior, the NPC can now provide instructions and physically move to demonstrate where the player should go next.

This feature improves the storytelling and guidance in the environment, which aligns with the stakeholder’s idea of creating a guided exploration experience for visitors.

### What could have gone better
The current interaction and NPC movement are still quite basic and could be improved to make the behaviour more natural. In addition, the system still needs further integration with other components such as behaviour graphs and more advanced interaction prompts.

In the future, I will continue refining the dialogue interaction and NPC navigation to create a smoother user experience.

### What I could try differently next time
Next time I would like to design the NPC behaviour and interaction flow earlier in the sprint. This could help reduce debugging time and make the system easier to extend when new features are added.


## Xinyu Yang

### What went well:

During this sprint, I primarily acted as the bridge for project management and internal/external communication, successfully driving the standardization of the team's agile development processes.

**Upgrading Agile Requirements Management:** I led the restructuring of our task tracking system on GitHub. Not only did I transform vague development tasks into value-driven User Stories, but I also refined the Acceptance Criteria into highly granular, checkable lists. This improvement allowed developers to clearly understand the "Definition of Done" and significantly enhanced the team's engineering discipline.

**Efficient Communication and Resource Allocation:** I organized various meetings and meticulously recorded the meeting minutes. Based on stakeholder feedback and current development progress, I facilitated in-depth discussions with the team to reasonably allocate hardcore tasks like "extreme model compression (2GB -> 200MB)" and "NPC navigation". Additionally, I compiled a list of missing external assets and proactively reached out to stakeholders to request them, effectively executing upfront risk management.

### What could have gone better:

**Blind Spots in Task Estimation:** When organizing task allocation, there was a lack of sufficient forward-looking buffer time for tasks involving underlying optimizations and unknown technical difficulties (such as the model compression solution). This put considerable sprint pressure on the developers.

**Objective Resistance in Enforcing Code Standards:** As the facilitator of project workflows, I found it extremely difficult to enforce standard Pull Request (PR) and Code Review practices. The root cause lies in the merge mechanism of Unity projects (the highly conflict-prone nature of Scenes and Prefabs). Because we did not establish a Unity-specific merge strategy early on, frequent code conflicts discouraged the team from submitting PRs, leading some members to compromise by committing directly or force-overwriting. This exposed my lack of experience in anticipating technical collaboration bottlenecks.

### What I could try differently next time:

**Enhancing agile tracking with external dependencies:** The next time a situation arises where stakeholders need to provide materials, I will align the deadline with them more promptly using a clear table or board, and set up an automatic reminder mechanism to avoid becoming a Sprint blocker due to external waiting.

## Lau Yam Chun

### What went well

This sprint I focused on researching the technical feasibility of deploying the game to the mobile web. Currently, the Unity WebGL build of the project is around 500 MB, which works on desktop browsers but cannot be loaded properly on most mobile browsers. I investigated the limitations of mobile browsers when loading large WebGL builds and explored possible approaches to reduce the loading pressure on mobile devices. This research helped the team better understand the technical constraints of deploying a Unity game to mobile web platforms.

In addition, I started experimenting with transferring parts of the website UI to React. The goal is to separate the web interface from the Unity build so that the surrounding website (such as menus, information panels, and other interface elements) can be handled by React instead of being fully embedded in Unity. This approach may improve the flexibility of the web interface and allow us to optimise how the game and website interact.

Overall, these tasks helped clarify some of the technical challenges of delivering the project on the web and explored possible directions for improving the web experience.

### What could have gone better

One challenge during this sprint was that the size of the Unity WebGL build is still very large, which limits its usability on mobile browsers. Although I was able to identify some of the technical issues, further investigation and optimisation strategies are still needed, such as asset compression, build size reduction, or alternative deployment methods.

Additionally, the integration between the Unity game and the React-based web interface is still at an early stage. More work is required to properly connect the two systems and ensure that communication between the web UI and the game functions smoothly.

### What I could try differently next time

Next time, I would like to explore optimisation strategies for reducing the Unity WebGL build size earlier in the development process. This could include researching build compression methods, asset management strategies, or alternative deployment solutions that better support mobile browsers.

I would also like to continue developing the React-based website interface and experiment with ways to integrate it more effectively with the Unity application. Establishing a clearer architecture between the web frontend and the game may help improve both performance and maintainability.