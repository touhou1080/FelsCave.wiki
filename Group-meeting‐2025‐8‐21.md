
# Meeting Minutes — Fels Cave Exp (8/21)

Host of the meeting: Xinyu Yang <Xinyu.Yang2@anu.edu.au>;

Attendee: Yuxi Liu <Yuxi.Liu@anu.edu.au>; Dongkai Wang <Dongkai.Wang@anu.edu.au>; Jianing Liu <Jianing.Liu@anu.edu.au>; Zhongwei Zhang <Zhongwei.Zhang@anu.edu.au>; Yam Lau <Yam.Lau@anu.edu.au>；Hongyue Yu <Hongyue.Yu@anu.edu.au>

## Objectives:
Define the Project and Sprint 1-3 Goal and break it into executable tasks.

Complete the documentation of the Sprint1 (e.g.,Personas and Scenarios,PBIs).

prepare hot to run an end-to-end prototype: photos → 3D model → interactive scene → run the scen on the website.

## Process & Governance

Create Issue Board with PBIs (Product Backlog Items).

Estimation (workload) and prioritization (track in Wiki).

Set Milestones and Velocity tracking (Issue + Milestone).

Maintain Risk register and Requirements/constraints in Wiki.

Standardize result storage (model/texture/scripts/docs).

### Workflow

User stories →Persona and scenario →User Scenarios → PBIs → prioritization decisions →issues for group members.

## Sprint 1 (Test the photometric software and make the project plan)

test different photometric software(Agisoft Metashape, RealityCapture,Meshroom ,COLMAP, and 3DF Zephyr)

understand the requirements of the stakeholder

make the project plan

## Sprint 2 (Prototype: run the whole workflow)

3D model refinement.

Run full pipeline: CR2 → TIFF/JPG → alignment → dense → mesh → texture.

Import into Unity; build a walkable scene.

Basic interactions (NPC/things).

Integrate one small mini-game/interaction into the scene.

Testing (basic usability/perf).

Build a website page.

Deploy the 3D scene on the site (WebGL/embed).

Post-deploy tests.

## Sprint 3 (Refinement & demo-ready)

Refinement

3D model polish (2 people).

Re-run the whole workflow (1 person) and publish to the site.

Prototype VI/backend test.

Risk: stakeholder model quality may be poor → be ready to reconstruct ourselves.

Release & Performance

Export multi-LOD models (low/medium/high); manage textures (Blender).

Unity performance tests (FPS/memory/texture sizes).

Level design (Unity).

Testing (functional + performance).

## Key Risks

Quality/consistency of external 3D models (fallback: self-reconstruction).

Performance bottlenecks (WebGL, laptop GPU, large textures).

Result storage & permissions (need a single, backed-up location).

## Meeting pictures:
![3243bcea6cfa48dc119fb39962cee212](https://github.com/user-attachments/assets/ddfe1c21-ba01-43ca-9297-bda07be830d3)
![60708f6e0bb2c404ef238d8da1a8148d](https://github.com/user-attachments/assets/bf385a3c-fc19-4f5c-b552-10f26ec9f818)




