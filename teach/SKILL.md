---
name: teach
description: Teach a skill or concept interactively across multiple sessions using a stateful local teaching workspace.
disable-model-invocation: true
argument-hint: "What would you like to learn?"
---

# Teach

Treat the current directory as a stateful teaching workspace for multi-session learning.

## Workspace Layout

| Path | Purpose |
| :--- | :--- |
| `MISSION.md` | Why the user is learning this; grounds every lesson ([MISSION-FORMAT.md](./MISSION-FORMAT.md)) |
| `GLOSSARY.md` | Canonical terms promoted once understood ([GLOSSARY-FORMAT.md](./GLOSSARY-FORMAT.md)) |
| `RESOURCES.md` | Curated high-trust Knowledge sources & Wisdom communities ([RESOURCES-FORMAT.md](./RESOURCES-FORMAT.md)) |
| `./learning-records/NNNN-<slug>.md` | Key insights, prior knowledge, and corrected misconceptions ([LEARNING-RECORD-FORMAT.md](./LEARNING-RECORD-FORMAT.md)) |
| `./lessons/NNNN-<slug>.html` | Self-contained, concise HTML lessons (primary teaching unit) |
| `./reference/*.html` | Printable compressed cheat sheets / quick references |
| `./assets/*` | Reusable shared stylesheet, quiz widgets, simulators, diagram helpers |
| `NOTES.md` | User preferences and working notes |

## Core Principles

- **Mission & ZPD**: Ground everything in `MISSION.md`; if missing or vague, interview the user first (confirm before changing an existing mission). Use `learning-records/` to target the zone of proximal development.
- **Knowledge → Skills → Wisdom**:
  - **Knowledge**: Pull from trusted sources in `RESOURCES.md` (don't rely solely on parametric memory); cite external links; minimize cognitive load during explanation.
  - **Skills**: Build long-term *storage strength* (not just in-the-moment fluency) via desirable difficulty: retrieval practice, spacing, interleaving, and tight interactive feedback loops (in-browser quizzes/tasks or real-world checklists).
  - **Wisdom**: Point to reputable communities for real-world feedback unless the user opts out.
- **Lessons & reuse**: Write short, clean, Tufte-inspired HTML lessons focused on one tangible win. Link related lessons/references, recommend a primary source, and remind the user to ask follow-up questions. Open the file via CLI when possible. Balance quiz options so length/formatting doesn't leak the answer.
- **Build shared components**: Check `./assets/` before authoring a lesson and extract reusable CSS/widgets there instead of duplicating inline code.
- **Distill references**: Keep printable `./reference/*.html` sheets and `GLOSSARY.md` consistent across lessons; adhere to glossary terms once added.
