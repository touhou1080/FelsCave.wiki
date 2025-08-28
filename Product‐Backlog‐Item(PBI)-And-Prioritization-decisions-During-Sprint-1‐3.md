# Product Backlog

**Legend:** RFI:Ready for implementation · RFR:Ready for refinement · RFC:Ready for consideration

| ID | Title | Sprint | Phase | Status | Prio | SP | Deps |
|---|---|---:|:--:|:--:|:--:|--:|--|
| PBI-01 | Evaluate photogrammetry software | 1 | S1 | RFI | High | 5 | — |
| PBI-02 | Stakeholder interviews & needs | 1 | S1 | RFI | High | 3 | — |
| PBI-03 | Project plan (milestones/risks) | 1 | S1 | RFI | High | 3 | PBI-02 |
| PBI-04 | Clean & fix initial 3D models | 2 | S2 | RFI | High | 5 | PBI-01 |
| PBI-05 | Full pipeline CR2→mesh→texture | 2 | S2 | RFI | High | 8 | PBI-01 |
| PBI-06 | Unity walkable scene | 2 | S2 | RFI | High | 5 | PBI-04,PBI-05 |
| PBI-07 | Basic interaction (hover/click/NPC) | 2 | S2 | RFI | Med | 3 | PBI-06 |
| PBI-08 | Mini-game integration | 2 | S2 | RFR | Med | 5 | PBI-06,PBI-07 |
| PBI-09 | Basic usability/perf test | 2 | S2 | RFI | High | 3 | PBI-06–08 |
| PBI-10 | Web page & WebGL deploy | 2 | S2 | RFI | High | 5 | PBI-06 |
| PBI-11 | Post-deploy checks | 2 | S2 | RFI | Med | 2 | PBI-10 |
| PBI-12 | 3D model polish | 3 | S3 | RFI | High | 5 | PBI-04,PBI-05 |
| PBI-13 | Re-run workflow & publish | 3 | S3 | RFI | High | 3 | PBI-12,PBI-10 |
| PBI-14 | Prototype VI/backend test | 3 | S3 | RFR | Med | 5 | PBI-10,PBI-06 |
| PBI-15 | Risk fallback: reconstruction | 3 | S3 | RFC | Med | 5 | — |
| PBI-16 | Multi-LOD export (L/M/H) | 3 | S3 | RFI | High | 5 | PBI-12 |
| PBI-17 | Unity perf benchmarks | 3 | S3 | RFI | High | 3 | PBI-06,PBI-16 |
| PBI-18 | Level design polish | 3 | S3 | RFI | Med | 5 | PBI-06 |
| PBI-19 | E2E functional/perf acceptance | 3 | S3 | RFI | High | 8 | PBI-13,16–18 |


# Sprint Board (End of Sprint 1)

**Columns:** Backlog → W.I.P → Done  
**Legend:** ✅ ready · 🔧 refine · 💡 consider

| Backlog — Unprepared | Backlog — For Kick Off | W.I.P — To Do | W.I.P — In Progress | W.I.P — Out | Done — Sprint 1 |
|---|---|---|---|---|---|
| **S2/S3（仍需澄清或按需触发）**<br>• PBI-14 🔧 Prototype VI/backend test<br>• PBI-15 💡 Risk fallback: reconstruction | **S2（下一轮准备启动）**<br>• PBI-04 ✅ Clean & fix initial 3D models<br>• PBI-05 ✅ Full pipeline CR2→mesh→texture<br>• PBI-06 ✅ Unity walkable scene<br>• PBI-07 ✅ Basic interaction (hover/click/NPC)<br>• PBI-08 🔧 Mini-game integration<br>• PBI-09 ✅ Usability & performance test<br>• PBI-10 ✅ Web page & WebGL deploy<br>• PBI-11 ✅ Post-deploy checks<br><br>**S3（已准备但非下一轮）**<br>• PBI-12 ✅ 3D model polish<br>• PBI-13 ✅ Re-run workflow & publish<br>• PBI-16 ✅ Multi-LOD export (L/M/H)<br>• PBI-17 ✅ Unity perf benchmarks<br>• PBI-18 ✅ Level design polish<br>• PBI-19 ✅ E2E acceptance | — | — | — | • PBI-01 Evaluate photogrammetry software<br>• PBI-02 Stakeholder interviews & needs<br>• PBI-03 Project plan (milestones/risks) |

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






