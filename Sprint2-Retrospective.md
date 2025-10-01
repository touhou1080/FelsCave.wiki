### Executive summary

In Sprint 2 we unblocked progress by regenerating photogrammetry assets, produced a first Unity demo, and tightened our stakeholder loop. We also surfaced process gaps—documentation standards in Unity, inconsistent versions, and uneven task granularity—that created avoidable rework. We now have clearer role strengths, a sharper understanding of stakeholder expectations (experience flow, NPCs, mural example, interaction steps), and a plan to fix the overheads in Sprint 3.

### What we delivered 

Model pipeline recovery: Re-generated assets due to accuracy,size,fusion issues; switched to earlier decimation RealityScan with texture-first fidelity to stay within tooling limits (Blender vertex ceiling).

Unity demo progress: Basic navigation and obstacle logic running; first import pass of OBJ assets into a traversable scene.

Stakeholder alignment: Weekly cadence improved; we captured demoed features, decisions, and their mapping to PBIs of Done.

Testing & issue flow: Ran key-path tests on UI + backend; turned findings into issues, prioritized optimizations inside the sprint.

### What we learned about each other

Photogrammetry & optimization: RealityScan (multiple members), vertex reduction trade-offs, texture preservation.

Unity foundations: First-time setup -> obstacle mechanics; UI integration and scene structure.

Systems: Task assignment based on skills; meeting notes that tie feedback -> PBIs.

Engineering enablement: Engine performance thinking for web (performance budgets, LOD mindset).

Takeaway: we now see natural “ownership lanes” forming (photogrammetry optimization, Unity gameplay & UI, testing). We’ll formalize these as rotating feature crews next sprint.

### Where we struggled (communication & overheads)

Unity repo structure not standardized: Scene ownership unclear; script placement inconsistent; testers lacked a “how to run” path.

Interface drift: UI proceeded without early interface contracts; dynamic asset handling (images&text) underspecified.

Terminology & version mismatch: Different names for the same concept; Unity version diverged; extra sync time.

Hardware constraints: School machine helped but still required model size discipline and earlier smoke tests.


### Sprint 3 focus

Vertical slice: load a lightweight cave scene, interact with at least one mural detail panel, and show a minimal UI flow.

Each feature crew delivers a runnable prototype with explicit inputs&outputs.
