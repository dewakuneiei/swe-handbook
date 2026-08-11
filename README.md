# Software Engineering's Handbook

📁 Folder Structure

This repo follows the **Software Development Life Cycle (SDLC)**. Each folder is one phase.

```
swe-handbook/
├── 01-planning-and-requirements/
├── 02-system-design/
│   ├── api-url-design-techniques.md
│   ├── database-design.md
│   └── architecture-patterns.md
├── 03-development/
│   ├── code-style-conventions.md
│   ├── git-workflow.md
│   └── code-review-checklist.md
├── 04-testing/
├── 05-ci-cd-deployment/
├── 06-monitoring-and-observability/
├── 07-maintenance-and-scaling/
└── README.md
```

🧭 How to Use This Repo

- Folders are numbered **01 to 07**. This is the order of a normal project — from planning to maintenance.
- Each folder has `.md` files. One file = one topic (example: `api-url-design-techniques.md`).
- Want to learn a topic? Open the folder for that phase, then pick a file.
- Want to add new knowledge? Put your `.md` file in the correct folder. If no file fits, create a new one.
- File names use **kebab-case** (lowercase + hyphens), like folder names. Example: `git-workflow.md`, not `GitWorkflow.md`.
