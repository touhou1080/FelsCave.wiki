
***

# Sprint 3 — Personal Retrospective

## Xinyu Yang
## _What Went Well_

* **Project Board Consolidation:** Successfully migrated scattered Product Backlog Items (PBIs) and Milestones into a single GitHub Project ("Team Planning"), providing the team with a single source of truth for project scope and status.
* **Clearer Workflow:** Introduced a 4-stage status workflow ("Ready for Consideration", "Ready for Refinement", "Ready for Implementation", "Done"), which made the grooming and hand-off processes more explicit and standardized.
* **Improved Traceability:** Established clear links between PBIs&Issues&Commits, enabling us to quickly audit the entire process from decision to implementation.
* **Role Clarity:** Clarified the Assignee, Milestone, Size, Estimate, and Status for each PBI, effectively reducing confusion over task ownership.
* **Standardized Meeting Records:** Created uniform templates for Tutor, Stakeholder, and internal Team meetings, ensuring updates are consistent and easily searchable.
* **The unity test went smoothly:**I tested the logic and effect of the unity-related implementation.


## _What Could Have Gone Better_

* **Status Noise:** I moved the same card across multiple columns in a short period. This created "noise" in the status signal and may have confused other team members about the true state of the task.
* **Insufficient Test Depth:** While the core logic was tested, negative and edge cases were not systematically enumerated or tested.

## _What I Could Try Differently Next Time_

**1. Tighten the Workflow:**
  * **Regulate Status Changes:** Limit arbitrary card movement. Only move cards when a substantive state change occurs, and add a brief note (e.g., in a comment) when doing so.

**2. Normalize Estimation:**
  * **Hold a Calibration Session:** Schedule a 1-hour estimation calibration meeting. Use 3-4 completed PBIs as "reference anchors" to build a team consensus on the meaning of each Size/Estimate value, enabling accurate velocity tracking in the future.

**2.Further study of unity skills**
  * **Develop animation effects:** The next sprint will try to help develop animation effects

---

## **Yuxi Liu**
## _What went well_
In this sprint, my main task was to make a CARE principle alignment plan. During the making process, I seriously learned what the principles represent, and carefully design the goals and reflective questions as well as practice suggestions. Plan is detailed and my teammates are willing to abide by it when they are doing their own parts of task. I believe this plan could make our work better benefit the indigenous community.
## _What could have gone better_
The making of CARE plan is too late since we had already finished a large amount of work before making of this plan. This let the beginning of our team's work have a little bit deviation from the CARE principle.
## _What I Could Try Differently Next Time_
next sprint we must comprehensively comply with the CARE principles when we make our work. besides, maybe I can try to do more work related to software developing and 3D modelling which could allow me learn more practical programming skills, though making CARE plan is a great job.

---

## **Hongyue Yu**
## _What went well_
Communicate with stakeholder to get what they are satisfied, what they want to see or test in the future.
So we optimise the cave model to get a higher resolution texture, a more suitablt vertex count.
Appending a surrounding scene about the sea and islands, as a introduction to the cave exploration.
## _What could have gone better_
A more appropriate division of labor
## _What I Could Try Differently Next Time_
Integrating the perspective of tourists during the development process

---

## **Jianing Liu**
## _What went well_
In this sprint, I was mainly responsible for the UI interaction part in Unity. I implemented the logic that allows players to interact with objects and trigger pop-up image introductions, making the exhibition information more intuitive and visually engaging. In addition, I integrated the Dialogue Editor system, enabling NPCs to interact naturally with the player. Through these implementations, our scene became more interactive and narrative-driven, enhancing user engagement in the cave environment.
## _What could have gone better_
Some UI elements still lacked transition effects or animation feedback, which made interactions feel slightly abrupt. Additionally, the dialogue system could be further improved to better synchronize player control states during the conversation.
## _What I Could Try Differently Next Time_
Collaborate more closely with the modeling team to ensure consistent lighting and presentation between models and UI pop-ups.

---


## **Yam Lau**

## _What went well_

In this sprint, my main task was to import and publish a 3D cave model built from Reality Scan into Unity, and make it accessible on both computer and mobile browsers through WebGL. During the process, I learned how to manage Unity packages, fix build errors, and use Python to host a local web server. After troubleshooting multiple compiler and networking issues, I successfully ran the model in browser and verified it on my phone. This task helped me gain hands-on experience with Unity build systems, web deployment, and basic networking concepts.

## _What could have gone better_

At the beginning, I spent too much time resolving version conflicts and understanding Unity’s build settings. The WebGL support module installation failed several times, and I only realized later that it needed to be installed as an additional module from Unity Hub. Also, the mobile version kept reloading because the build was too large, which could have been avoided with earlier optimization.

## _What I Could Try Differently Next Time_

Next sprint, I will start testing builds earlier and focus on optimizing file size for mobile devices. I also plan to explore Unity Play or cloud hosting to make sharing my WebGL projects easier and more efficient.

---
## **Zhongwei Zhang**

### _What Went Well_
- **Dialogue System Understanding:** Learned the basic principles of dialogue tree construction and how branching dialogues can be structured in Unity.  
- **Outline Shader Implementation:** Successfully created an outline effect using Shader Graph, improving familiarity with material and rendering pipelines.  
- **Improved Unity Proficiency:** Became more confident and efficient in using Unity’s interface(such as Editor and Rendering Setting) and tools during this sprint.

### _What Could Have Gone Better_
- **Lighting Adjustment:** Spent more time than expected fine-tuning lighting parameters due to limited prior experience.  
- **Unsuccessful Texture Experiment:** Attempted to adjust texture brightness to improve scene visibility, but the approach was ineffective.  
- **Redundant Dialogue Tree Development:** Tried to build a dialogue tree system from scratch before realizing that there is reliable open-source frameworks already.

### _What I Could Try Differently Next Time_
- **Enhance Shader Graph Expertise:** Deepen understanding of Shader Graph to better optimize custom outline and lighting effects.  
- **Adopt Efficient Asset Management:** Explore Git LFS or other version control solutions(such as Plastic) suitable for large Unity assets to improve workflow efficiency.


---

## **Dongkai Wang**

### _What Went Well_
I successfully completed the texture baking process for the vertex-colored model and carried out initial optimization. The mural section uses high-resolution materials and high-poly models, while the rock areas use lower-resolution textures. In addition, I reviewed my previous knowledge of shaders and became more familiar with some of Blender’s basic operations. I also gained a better understanding of the OBJ file format.

### _What Could Have Gone Better_
The seams between the segmented parts of the model were not handled very well, and the overall material appeared slightly too dark. These issues should have been addressed during my workflow.

### _What I Could Try Differently Next Time_
When encountering problems, I should communicate with my teammates in a timely manner and work together to find solutions instead of being overly confident in solving them on my own.