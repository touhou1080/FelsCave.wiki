# Sprint 3 – Week 1: First Team Meeting Plan
Oct.9

## Objectives

- Align this week’s deliverables and ownership.
- Set up a GitHub Project Board for a unified view of progress.
- Lock dependencies (Mem and Cris’s text) and define fallbacks.

## Agenda

1. Align Sprint goals & acceptance criteria.
2. Project Board setup & column/view conventions.
3. Break down 5 work packages & assign owners.
4. Risks & dependencies check.

## Action Items (Meeting Decisions)

| ID   | Task                                                         | Key Outputs                                                  | Acceptance Criteria                                          | Assignees                               |
| ---- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | --------------------------------------- |
| 1    | Create GitHub **Project Board**                              | Create project; add fields (Priority/Status); import issues; set labels/milestones & automation. | A single view that **clearly shows current project status** with owners and filters. | Xinyu Yang                              |
| 2    | Improve cave visuals (lighting/materials/performance) and ensure mural visibility. | Lighting pass (exposure/tone mapping/shadows); replace hi-res materials; basic performance check (FPS/bake/culling). | **Mural is clearly visible**; **materials are high resolution** (before/after screenshots attached). | Honyyue Yu; Dongkai Wang                |
| 3    | Draft **CARE alignment** plan (map principles → design decisions; 1–2 questions per principle). | Create doc/table: CARE → decision → open questions; include examples from current build. | **Completed CARE document** linked to project context with question list. | Yuxi Liu                                |
| 4    | Import **high-res texture** for first mural (Chief) and validate in scene. | Gather asset → import to Unity → bind material/scale/UV check → readability test (1–3 m). | **Chief mural is clearly readable** (clarity screenshot/short video included). | Hongyue Yu; Dongkai Wang                |
| 5    | Add mural description, guide narration, cave background story. If text not available this week, implement logic & placeholders. | Trigger zones & UI panel; subtitle/audio pipeline; ScriptableObject content; placeholder fallback. | **Narrative logic implemented** and content is swappable; demo video attached. | Zhongwei Zhang; Jianing Liu; Xinyu Yang |

## Definition of Done

- Acceptance checklist ticked inside the Issue with evidence links.

## Risks & Mitigations

- **External content dependency:** If assets/text are delayed, ship with placeholders and swappable data; switch to final assets next sprint.
- **Visibility vs performance:** Prioritize mural readability first; optimize performance iteratively after visibility baseline is met.