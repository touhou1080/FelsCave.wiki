## Jianing Liu
### What went well
This sprint, I worked on improving the NPC dialogue and movement system in Unity. I added a space key function so that players can skip the typing effect first and then continue the dialogue on the next press, which made the conversation flow more natural. I also added a small on-screen hint to tell players that they can use Space to skip or continue.

Another thing that went well was debugging the NPC movement logic. At first, the NPC was not moving as expected, but after checking the scripts, I found that the issue came from the interaction between NPCMover, TestNPC, NavMeshAgent, and Animator settings. After adjusting the logic, I was able to better understand how navigation, animation, and dialogue systems affect each other in Unity.

### What could have gone better
Some of the debugging took more time than I expected because the code structure was more complicated than I first thought. At the beginning, I focused on one script, but later found that other scripts were also influencing the same NPC behaviour. This made it harder to quickly locate the main issue.

Another thing that could have gone better is that I changed some parts step by step without fully checking the whole logic chain first. Because of that, after fixing one problem, I sometimes found another related issue, such as input handling conflicting with dialogue options or movement code not behaving as expected in the full system.

### What I could try differently next time
Next time, I would first map out which script is responsible for each part of the feature before starting to modify the code. For example, I would check in advance which script controls dialogue progression, which one controls movement, and which one is only used for testing or editor functions. This would make debugging more efficient.

I would also test each function in smaller stages. For example, I would first confirm that the dialogue input logic works correctly, then check that the NPC movement trigger is called properly, and finally connect everything together. This would reduce confusion and make the debugging process more organised.

## Yuxi Liu
### What went well
During this sprint, I successfully extracted the Unity scene created and modified by my teammates and converted it into a WebGL build. I also updated the website I developed by adding new features to support loading the WebGL program. In addition, I conducted performance testing on both PC and mobile devices.
### What could have gone better
The performance of the WebGL program on mobile devices was not satisfactory. If I had completed the testing earlier, my teammates would have had more time to refine and improve their respective components.
### What I could try differently next time
Next time, I could start testing earlier and explore optimizing the website and adjusting WebGL build settings. This may help improve performance, especially on mobile devices.

## Hongyue Yu
### What went well
I fetch some resource of surrounding environment of the cave from stakeholder, and modify the original island scene.
Now it is satisfied with the real geography state, and the location of the cave is similar to the records before the earthquake.

### What could have gone better
The scene contains some performance issue, especially on mobile device.
I found the unity webgl is not completely support to mobile website, so I have discussed with teammates and stakeholder.
The acceptable solution is record a video of the introduction part, playing it before visitor enter the cave.


## Zhongwei Zhang
### What went well

This sprint, I focused on improving environmental visuals and NPC movement systems in Unity. I used Blender’s cloth simulation to fix the floating issue of the coconut leaves, which made them behave more naturally and improved the overall scene realism.

Since there were no suitable animation assets available , I created custom animations myself. This allowed me to better control how the coconut leaves interact with the cave lighting and ensured the visual effect matched the intended atmosphere. 

Another major improvement was in NPC movement. By combining root motion with NavMeshAgent, I was able to eliminate foot sliding and achieve more grounded and realistic movement. This helped align animation and navigation more effectively and improved the overall quality of NPC behaviour.

### What could have gone better

Some issues arose due to the terrain complexity inside the cave. Because of uneven height differences, the NPC occasionally exhibited jittering or unstable movement. This indicates that the current setup between NavMeshAgent and root motion still needs further tuning, especially in non-flat environments.

Additionally, creating custom animations from scratch took more time than expected. While it provided flexibility, it also slowed down overall progress, particularly when iterating on both animation and logic at the same time.

### What I could try differently next time

Next time, I would spend more time evaluating terrain and navigation constraints earlier in the process. For example, I could simplify collision geometry or adjust NavMesh settings to better handle uneven surfaces before integrating animations.

I would also consider preparing or sourcing animation references in advance to reduce the workload of creating animations entirely from scratch. If custom animations are still required, I would plan them more systematically to avoid repeated iteration.


## Xinyu Yang

### What went well

This sprint, I focused on strategic leadership and project vision by identifying critical gaps in the user experience and translating them into actionable tasks for the development team. I recognized that the original 3D scanning process left the cave entrance structurally incomplete and caused visible slicing gaps after model compression; by communicating these visual requirements to my team, we successfully restored the environmental realism. I also spearheaded the overhaul of the NPC system, moving from a placeholder dog model to a culturally appropriate human guide, and directed the team to implement natural walking animations and immersive hand-model interactions for the lighting ritual. Furthermore, stakeholders Ash and Chris secure their high satisfaction with our current progress and the refined boat tour mechanics. Beyond immediate development, I successfully completed the comprehensive planning and task alignment for Sprint 6, ensuring a clear roadmap for the final handover and deployment phase.

### What could have gone better

One challenge I encountered was that the "guidance gaps" in the NPC instruction flow—moments where the user is left without direction—were only fully identified during integrated testing. This suggests that conducting earlier low-fidelity logic walkthroughs or "blind" testing sessions could have caught these narrative hitches sooner. Additionally, the project is currently facing a bottleneck regarding external dependencies, as we are still waiting for the finalized historical scripts and local music from the stakeholders, which adds pressure to our final integration timeline. The technical uncertainty between a WebGL deployment and a native App also remains a point of ambiguity; while we have established a contingency plan, the final decision is dependent on further performance benchmarks on mobile devices, which has slightly delayed finalizing the front-end infrastructure.

### What I could try differently next time

In future sprints, I would implement more rigorous UX stress-testing earlier in the development cycle to identify interaction logic gaps before the NPC animations and scripts are fully finalized. To manage external dependencies more effectively, I would establish firmer "hard deadlines" for stakeholder-provided assets like music and narrative content, allowing the team more buffer time for integration and testing. I also plan to refine my delegation framework by providing even more detailed User Stories and visual mockups during the initial conceptual phase; this would further streamline the bridge between my project vision and the team's technical implementation, reducing the need for iterative corrections during the build process.

## Dongkai Wang

### What went well
The model related work is well finished. The comprehensive visual effect satisfied our clients and all the important mural details are clearly visible. By implementing a black skybox, the seams between the cave model components are invisible to the user, which is a great leap for overall visual presentation. 

### What could have gone better

In this development project, I should introduce performance monitoring and debugging tools as early as possible. This way, I and other team members can dynamically monitor the current performance consumption, identify the points that urgently need optimization, and also view error messages on the mobile end.

### What I could try differently next time

While using a black skybox to hide the seams works, there appear to be better approaches that could genuinely eliminate the seams altogether—though they would involve significantly more work. If I face similar needs in future projects, I will improve my time management and make an effort to explore these methods.


