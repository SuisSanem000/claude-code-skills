# Claude Code Skills & Context Architecture

> A comprehensive guide to understanding, implementing, and leveraging **Claude Code Skills** and persistent context—designed for seamless, professional development right inside **Antigravity IDE**.

---

## 📌 Overview

As AI-assisted software engineering evolves from simple chat responses to autonomous agent workflows, structuring context and instructions is critical. Anthropic introduced a modular architecture for managing agent behavior using **Persistent Context Files** (`CLAUDE.md`) and **Dynamic Workflows** (**Claude Code Skills**).

This repository and guide break down what Claude Code Skills are, how they are structured, and most importantly—**how to apply these principles directly within Antigravity IDE** without needing separate desktop apps or external interfaces.

---

## 💡 What are Claude Code Skills?

In modern AI coding workflows, overloading the system with massive prompts or giant instruction manuals degrades performance and exhausts context windows. Anthropic solved this by separating **Standing Knowledge** from **Task-Specific Execution**.

### 1. Standing Context (`CLAUDE.md`)
The `CLAUDE.md` file acts as the project's permanent "brain" or instruction manual. Placed in the root directory, it provides standing rules, architectural guidelines, code styling, and project constraints that the AI agent references continuously.

### 2. Claude Code Skills (`.claude/skills/`)
**Skills** are modular, on-demand, multi-step procedures designed for specific, repeatable tasks (e.g., performing a security audit, executing a database migration check, or writing unit tests according to strict company standards). 

* **Progressive Disclosure:** Unlike standing context, skills use *progressive disclosure*. The detailed instructions for a skill are only loaded into active context when that specific skill is invoked, saving token space and keeping the agent focused.

---

## ⚡ Key Differences: `CLAUDE.md` vs. Skills

| Feature | `CLAUDE.md` (Standing Context) | Claude Code Skills (`.claude/skills/`) |
| :--- | :--- | :--- |
| **Primary Purpose** | Define project rules, architecture, tech stack & conventions | Automate repeatable, multi-step execution tasks |
| **Context Loading** | Loaded automatically at the start of every session | Loaded on-demand only when invoked |
| **Best For** | Coding styles, repo boundaries, build commands, tech stack info | Code reviews, migrations, refactoring routines, deployment checks |
| **File Format** | Standard Markdown (`CLAUDE.md`) | Markdown with YAML frontmatter (`SKILL.md` or `<skill-name>.md`) |
| **Scope** | Global project rules | Modular, single-purpose workflows |

---

## 🛠️ How to Implement Claude Code Skills

Implementing skills involves structuring your repository with dedicated markdown definition files.

### 📁 1. Directory Structure

Place your skill definitions inside a `.claude/skills/` directory at the root of your project:

```text
my-project/
├── .claude/
│   └── skills/
│       ├── code-review.md
│       ├── db-migration.md
│       └── security-audit.md
├── CLAUDE.md
├── src/
└── package.json
```

---

### 📝 2. Anatomy of a Skill File

A skill file combines **YAML frontmatter** (for metadata and parameters) with **Markdown instructions** (defining the step-by-step procedure).

#### Skill Specification Format:
```markdown
---
name: code-review
description: Performs a thorough code review against project standards and outputs a checklist.
user_prompt: "Review the recent changes in the repository."
---

# Code Review Skill

## Objective
Analyze recent code changes for security, performance, readability, and adherence to team standards.

## Execution Steps
1. Identify modified files in the working directory.
2. Check for common vulnerabilities (SQL injection, unsafe innerHTML, unhandled promises).
3. Verify type safety and adherence to TypeScript strict mode.
4. Ensure code formatting matches project conventions defined in `CLAUDE.md`.

## Output Requirements
Provide a bulleted summary of findings categorized by:
- 🔴 Critical Issues (Must fix before merging)
- 🟡 Warnings / Optimization Opportunities
- 🟢 Clean Implementations & Compliments
```

---

## 🌐 Real-World Application in Antigravity IDE

You do **not** need the Claude desktop application or a separate terminal interface to utilize these principles. **Antigravity IDE** is built for advanced agentic coding and natively supports local file context, autonomous tool execution, and modular workflows.

Here is how you apply this knowledge directly inside **Antigravity IDE**:

---

### 🚀 Workflow 1: Native Repository Context in Antigravity

When you work inside Antigravity IDE, the agent automatically reads your workspace files. By keeping standard `CLAUDE.md` and `.claude/skills/` files in your git repository:
1. **Team Standardization:** Your entire team benefits from the same rules regardless of the IDE they use.
2. **Instant Understanding:** Antigravity analyzes your repository structure and respects the guidelines in `CLAUDE.md` during regular coding tasks.

---

### 🎯 Workflow 2: Triggering Skills in Antigravity

To execute a skill defined in your repo using Antigravity, simply reference the skill file in your chat or prompt.

#### Example Prompts in Antigravity:
* *"Antigravity, execute the `.claude/skills/code-review.md` skill on `src/components/UserProfile.tsx`."*
* *"Follow the steps in `.claude/skills/db-migration.md` to create a new user table migration."*

Antigravity will inspect the target skill file, parse the execution steps, use its native file editing and terminal tools, and carry out the workflow autonomously.

---

### 🔌 Workflow 3: Leveraging Antigravity Native Plugins & Agent Skills

In addition to repository-level markdown skills, Antigravity IDE supports native **Plugins** and **Agent Skills** located in your environment (`~/.gemini/config/plugins/`).

* **Workspace Skills vs. System Plugins:** Use `.claude/skills/` for project-specific routines (e.g., custom API specs for this repo). Use Antigravity Plugins for cross-project tools (e.g., Firebase integrations, Chrome DevTools debugging).
* **Pair Programming Advantage:** Antigravity provides visual tools, background tasks, and interactive previews that allow you to watch the agent perform multi-step skill routines in real-time.

---

## 📋 Quick-Start Boilerplate Templates

Below are starter files you can copy and drop into your workspace today.

### 📄 1. Sample `CLAUDE.md` (Project Root)

```markdown
# Project Guidelines & Context

## Tech Stack
- Frontend: React 19, TypeScript, Vite
- Styling: Vanilla CSS with custom design tokens
- Testing: Vitest, React Testing Library

## Coding Rules
- Always enforce strict TypeScript interfaces.
- Prefer functional components and custom hooks.
- Write clean, self-documenting code with meaningful variable names.

## Key Commands
- Build: `npm run build`
- Dev Server: `npm run dev`
- Test: `npm test`
```

### 📄 2. Sample `.claude/skills/unit-test-gen.md`

```markdown
---
name: unit-test-gen
description: Generates comprehensive unit tests for a specified file.
---

# Unit Test Generation Skill

## Procedure
1. Inspect the target source file and identify exported functions and edge cases.
2. Create a corresponding test file under `src/__tests__/`.
3. Write mock implementations for all external dependencies.
4. Add assertions covering happy paths, null/undefined inputs, and async errors.
5. Execute `npm test` using the terminal tool to verify that all generated tests pass.
```

---

## 🤝 Summary

By organizing your development environment into **Standing Context (`CLAUDE.md`)** and **Modular Skills (`.claude/skills/`)**, you achieve maximum precision, efficiency, and consistency from your AI assistant—all while staying seamlessly in **Antigravity IDE**.
