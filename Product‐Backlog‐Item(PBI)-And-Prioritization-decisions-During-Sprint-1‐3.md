# Product Backlog (PBIs by Sprint, prioritized for implementation)

---

## Sprint 1 — Test photogrammetry software & project planning  
**Goal:** Decide workflow + project plan

### PBIs
1. **Evaluate photogrammetry software**  
   - Test Agisoft Metashape, RealityCapture, Meshroom, COLMAP, 3DF Zephyr  
   - Document the process  

2. **Understand stakeholder requirements**  
   - Conduct discussion/interview with stakeholders  
   - Record needs, expectations, constraints (accuracy, performance, access)  

3. **Create project plan**  
   - Define milestones, risks  
   - Project plan published in Wiki & reviewed by team

---

## Sprint 2 — Prototype workflow  
**Goal:** Produce first working prototype (end-to-end)

### PBIs
1. **Refine 3D models**  
   - Clean noisy scans, fix textures  
   - **DoD:** at least one “good enough” model exported  

2. **Run full pipeline (CR2 → TIFF/JPG → alignment → dense → mesh → texture)**  
   - Automate CR2 conversion  
   - Test alignment & texture quality  

3. **Import into Unity & build walkable scene**  
   - Add camera movement, navigation controls  
   - **DoD:** user can walk around the scene  

4. **Basic interactions (NPC/things)**  
   - Implement object click/hover or NPC placeholder  
   - **DoD:** at least one working interaction  

5. **Integrate one small mini-game**  
   - Example: collect objects, trigger sound, unlock hotspot  
   - **DoD:** mini-game runs without crash  

6. **Testing (basic usability & performance)**  
   - Check FPS, load time  
   - **DoD:** test report created  

7. **Website page & deployment**  
   - Build simple project page  
   - Deploy 3D model via WebGL/embed  
   - **DoD:** link accessible, tested on 2 browsers  

8. **Post-deploy tests**  
   - Verify stability, accessibility  
   - **DoD:** checklist complete, issues logged  

---

##  Sprint 3 — Refinement & demo-ready  
**Goal:** Deliver polished version for demo

### PBIs
1. **3D model polish (2 people)**  
   - Re-texture, clean geometry  
   - **DoD:** polished model uploaded  

2. **Re-run workflow & publish to site (1 person)**  
   - Update model on website  
   - **DoD:** latest version live & documented  

3. **Prototype VI/backend test**  
   - Connect backend if needed (data logging, user sessions)  
   - **DoD:** backend features tested & validated  

4. **Handle risk: stakeholder model quality**  
   - Be prepared to reconstruct models  
   - **DoD:** fallback reconstruction pipeline ready  

5. **Export multi-LOD models (low/med/high)**  
   - Manage textures in Blender  
   - **DoD:** 3 LODs available & documented  

6. **Unity performance tests**  
   - Benchmark FPS, memory, texture load  
   - **DoD:** performance report created  

7. **Level design (Unity)**  
   - Add lighting, props, layout polish  
   - **DoD:** improved level playable  

8. **Functional & performance testing**  
   - End-to-end test across devices  
   - **DoD:** bug list closed, final demo-ready build uploaded  