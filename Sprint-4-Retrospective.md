
**What Went Well:**
* **Agile Process Standardization:** We significantly optimized our backlog management. Every issue on GitHub is now strictly tied to a clear User Story. Furthermore, Acceptance Criteria have been refined into actionable checkbox lists, greatly clarifying the "Definition of Done".
* **Effective Stakeholder Engagement:** Successfully held an in-person sync meeting at The HIVE. We demonstrated the latest progress on the boat tour and cave interactions to our stakeholders (Ash & Chris), proactively outlined external dependencies (e.g., missing copywriting, server domains), and established clear delivery deadlines.
* **Core Feature & Performance Delivery:** The team achieved major technical and functional milestones this sprint:
    1. Delivered the smooth "dark-to-light" transition logic based on the coconut leaf interaction.
    2. Implemented the base roaming logic for the pre-cave boat tour (predefined path and synchronized arrival timing).
    3. Successfully implemented the NPC navigation logic within the cave.
    4. **Major Technical Breakthrough:** Through techniques like optimizing triangle counts and applying normal maps, we successfully compressed the 3D cave model from an extreme ~2GB down to ~200MB, completely resolving the WebGL loading bottleneck.

**What Could Have Gone Better:**
* **Late Technical Risk Identification:** Although we successfully compressed the 2GB model this sprint, this performance bottleneck was only exposed during mobile web testing. Had we treated this as a Technical Spike earlier in the sprint, the team would have faced much less pressure during the latter half.
* **Blockers from External Dependencies:** The detailed texts for the cave paintings and the tour guide dialogue scripts are still pending. This forced us to use placeholders for the front-end UI and NPC interactions, increasing the risk of rework later.
* **Version Control & Collaboration Conflicts:** Due to the unique nature of the Unity engine (binary/YAML underlying structures of Scenes and Prefabs), the team encountered severe merge conflicts during collaborative code submissions. This objectively hindered the smooth execution of our standard code review process.

**Action Items for Next Sprint:**
* **Action 1:** Research and establish specific collaboration standards for Unity (e.g., exploring Unity Smart Merge, or strictly requiring team members to split features into independent Prefabs to prevent multiple people from editing the same Scene simultaneously).
* **Action 2:** Once the merge pain points are resolved, strictly re-enforce the Pull Request (PR) and Code Review protocols.
* **Action 3:** Continuously track the pending textual and server assets requested from the stakeholders to ensure they are received early next sprint, eliminating external blockers.