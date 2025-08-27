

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




<html>
<body>
<!--StartFragment--><h1 data-start="86" data-end="103">Product Backlog</h1>
<p data-start="105" data-end="235"><strong data-start="105" data-end="116">Legend:</strong> ✅ Ready for implementation · 🔧 Ready for refinement · 💡 Ready for consideration<br data-start="198" data-end="201">
<strong data-start="201" data-end="213">Sprints:</strong> 🟩 S1 · 🟨 S2 · 🟦 S3</p>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="_tableWrapper_1rjym_13 group flex w-fit flex-col-reverse">
ID | Title | Sprint | Phase | Status | Prio | SP | Deps
-- | -- | -- | -- | -- | -- | -- | --
PBI-01 | Evaluate photogrammetry software | 1 | 🟩 S1 | ✅ | High | 5 | —
PBI-02 | Stakeholder interviews & needs | 1 | 🟩 S1 | ✅ | High | 3 | —
PBI-03 | Project plan (milestones/risks) | 1 | 🟩 S1 | ✅ | High | 3 | PBI-02
PBI-04 | Clean & fix initial 3D models | 2 | 🟨 S2 | ✅ | High | 5 | PBI-01
PBI-05 | Full pipeline CR2→mesh→texture | 2 | 🟨 S2 | ✅ | High | 8 | PBI-01
PBI-06 | Unity walkable scene | 2 | 🟨 S2 | ✅ | High | 5 | PBI-04,PBI-05
PBI-07 | Basic interaction (hover/click/NPC) | 2 | 🟨 S2 | ✅ | Med | 3 | PBI-06
PBI-08 | Mini-game integration | 2 | 🟨 S2 | 🔧 | Med | 5 | PBI-06,PBI-07
PBI-09 | Basic usability/perf test | 2 | 🟨 S2 | ✅ | High | 3 | PBI-06–08
PBI-10 | Web page & WebGL deploy | 2 | 🟨 S2 | ✅ | High | 5 | PBI-06
PBI-11 | Post-deploy checks | 2 | 🟨 S2 | ✅ | Med | 2 | PBI-10
PBI-12 | 3D model polish | 3 | 🟦 S3 | ✅ | High | 5 | PBI-04,PBI-05
PBI-13 | Re-run workflow & publish | 3 | 🟦 S3 | ✅ | High | 3 | PBI-12,PBI-10
PBI-14 | Prototype VI/backend test | 3 | 🟦 S3 | 🔧 | Med | 5 | PBI-10,PBI-06
PBI-15 | Risk fallback: reconstruction | 3 | 🟦 S3 | 💡 | Med | 5 | —
PBI-16 | Multi-LOD export (L/M/H) | 3 | 🟦 S3 | ✅ | High | 5 | PBI-12
PBI-17 | Unity perf benchmarks | 3 | 🟦 S3 | ✅ | High | 3 | PBI-06,PBI-16
PBI-18 | Level design polish | 3 | 🟦 S3 | ✅ | Med | 5 | PBI-06
PBI-19 | E2E functional/perf acceptance | 3 | 🟦 S3 | ✅ | High | 8 | PBI-13,16–18

</div></div><!--EndFragment-->
</body>
</html>

