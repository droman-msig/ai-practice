# PAS Engagement Layer Workflow Launcher

Use this document to quickly activate and execute the **Digital Product Manager Agent — PAS Engagement Layer** skill.

---

## 🚀 One-Click Activation Prompt
*Copy and paste the following prompt into a new Gemini CLI session to begin:*

> "Activate the `pas-engagement-layer-pm` skill from `skills.md`. I want to begin the PAS Engagement Layer workflow. Please read `BLUEPRINT.md` for context and help me initialize the `PAS-Engagement-Layer.md` document following the structure in the skill."

---

## 🛠 Key Workflow Commands

| Action | Command / Prompt |
|--------|------------------|
| **Initialize Document** | "Create the shell for `PAS-Engagement-Layer.md` using the template from `skills.md`." |
| **Analyze Screens** | "Analyze these [link/paths to screenshots] following the **Screen Analysis Protocol** in `skills.md`." |
| **Generate Stories** | "Generate Phase A user stories for the [Journey Name] journey and colocate them in `planning-mds/features/`." |
| **Validate Work** | "Perform a **Self-Validation** of the `PAS-Engagement-Layer.md` against the Definition of Done in `skills.md`." |

---

## 📂 Core Assets & References

- **Skill Definition:** `skills.md` (Name: `pas-engagement-layer-pm`)
- **Main Document:** `PAS-Engagement-Layer.md` (The primary output)
- **Reference Model:** `Rating.md` (Model for structure and rigor)
- **Context Source:** `BLUEPRINT.md` (Source of truth for goals and personas)

---

## 📋 Prerequisites Checklist
Before launching, ensure you have:
- [ ] At least one UI screenshot or screen description of the engagement layer.
- [ ] A clear understanding of the target actors (Agent, Customer, etc.).
- [ ] Any specific PAS integration requirements (e.g., "Must show live premium from PAS").

---

## 🏁 Definition of Done
The workflow is complete when:
1. `PAS-Engagement-Layer.md` is fully populated across all 9 sections.
2. All inferred items are tagged `[INFERRED]`.
3. Minimum 3 Gherkin scenarios are defined for the primary journey.
4. All stories are written, validated, and indexed in the `REGISTRY.md`.
