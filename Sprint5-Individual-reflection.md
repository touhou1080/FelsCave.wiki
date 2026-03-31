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

