# Learning Portfolio – ADSO Group 3413974

> Working repository of **Juan José Horta Méndez**, apprentice in the **Software Analysis and Development (ADSO)** program at SENA.

This is where I keep, in an organized and version-controlled way, the planning material, weekly activities, training project, and evidence I produce throughout my training.

---

## 📌 General information

| Field | Detail |
|---|---|
| **Apprentice** | Juan José Horta Méndez |
| **Program** | Software Analysis and Development (ADSO) |
| **Group (ficha)** | 3413974 |
| **Institution** | Servicio Nacional de Aprendizaje – SENA |

---

## 🗂️ Repository structure

```text
ADSO-3413974/
├── 00-planning/                      # Planning and initial organization
├── 02-training-project/              # Training project organized by phases
├── 02-week/02-optional-activity/     # Optional activity – week 2
├── 03-execute/                       # Execution: uploaded files and evidence
├── 03-week/02-optional-activity/     # Optional activity – week 3
├── 04-week/02-optional-activity/     # Optional activity – week 4
├── 05-week/02-optional-activity/     # Optional activity – week 5
├── 06-week/                          # Week 6 material
├── docs/                             # Documentation and reports (logbook)
└── .gitignore
```

| Directory | Description |
|---|---|
| `00-planning` | Planning material from the start of the training process. |
| `02-training-project` | Documentation and development of the training project, split into phases. |
| `0X-week/02-optional-activity` | Optional activities for weeks 2, 3, 4, and 5. |
| `03-execute` | Execution files and evidence that I upload directly to the repository. |
| `06-week` | Material and activities for week 6. |
| `docs` | Report logbook and supplementary documentation, including technical test reports. |

---

## 🔄 Syncing with the base repository

This repository is a **fork** of `code-sena/ADSO-3413974`. Weekly content and the training project arrive by merging changes from the base repository (`code-sena:main`) into my `main` branch, and on top of that I add my own evidence and documents.

```bash
git remote add upstream https://github.com/code-sena/ADSO-3413974.git
git fetch upstream
git merge upstream/main
```

---

## 🧭 How I organize my evidence

- **By week and by activity**, following the folder numbering.
- **Markdown documents** whenever possible; PDF only for final deliverables.
- **Editable source files** alongside deliverables (diagrams, code, documents).
- **Descriptive commits** with prefixes such as `docs:`, `feat:`, or `fix:`.

---

## 🔁 Version control

All progress is tracked with **Git**, which lets me see how each piece of evidence evolved, go back to earlier versions, and demonstrate my work process.

```bash
git add .
git commit -m "docs: add general README"
git push origin main
```

---

## 🤖 Use of artificial intelligence

I use generative AI tools as **support for learning**: clarifying doubts, reviewing writing, structuring documents, and testing ideas.

My commitment:

1. **Understand** what I submit; I do not copy results without comprehending them.
2. **Review and adjust** all content according to the learning guides and the instructor's criteria.
3. **Take full responsibility** for the decisions, code, and documents I present.

---

<p align="center">
  <b>Juan José Horta Méndez</b> · ADSO · Group 3413974 · SENA
</p>
