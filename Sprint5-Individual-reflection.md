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
