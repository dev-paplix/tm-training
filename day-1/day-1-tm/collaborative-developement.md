# Collaborative Development with GitHub Copilot

This training teaches how to use GitHub Copilot in a team setting: shared conventions, consistent code reviews, and safe collaboration practices. It includes prompts, review checklists, and exercises.

## Goals

- Use Copilot to accelerate team workflows without lowering code quality.
- Align prompts and output with team standards.
- Reduce review churn by catching issues early.
- Keep security, performance, and maintainability in focus.

## Prerequisites

- GitHub Copilot enabled in VS Code.
- Familiarity with Git workflows and pull requests.
- Basic knowledge of the project structure.

## How to use this training

- Read each section, then follow the prompt under "Try with Copilot".
- Always review Copilot output for correctness, security, and style.
- Prefer small, incremental changes and frequent tests.

---

## 1) Establish team standards

### Objective
Use Copilot with a clear, shared definition of done.

### Steps
1) Define naming conventions, architecture patterns, and testing expectations.
2) Document them in a short checklist.

### Try with Copilot
Prompt:

"Create a short team coding standards checklist for this Laravel app: naming, validation, authorization, and tests. Keep it under 12 bullets."

### Review checklist
- Standards are concise and actionable.
- Covers security and tests.
- Agrees with existing code.

---

## 2) Use Copilot to draft PR descriptions

### Objective
Generate consistent PR descriptions and risk notes.

### Steps
1) Summarize your changes in 3 to 5 sentences.
2) Ask Copilot to produce a PR template.

### Try with Copilot
Prompt:

"Given this change summary, draft a PR description with sections: Summary, Testing, Risks, and Screenshots."

### Review checklist
- Includes relevant tests.
- Mentions breaking changes.
- Lists known risks.

---

## 3) Design small commits

### Objective
Use Copilot to plan small, reviewable commits.

### Steps
1) Describe the feature at a high level.
2) Ask for a commit plan.

### Try with Copilot
Prompt:

"Propose a small-commit plan for adding a Project resource with controller, model, and tests."

### Review checklist
- Each commit is independently buildable.
- Tests are included early.

---

## 4) Code reviews with Copilot

### Objective
Use Copilot to pre-review your own code.

### Steps
1) Select a changed file.
2) Ask Copilot to review it for risks and missing tests.

### Try with Copilot
Prompt:

"Review this file for correctness, security risks, and missing tests. Keep feedback short and actionable."

### Review checklist
- Fixes are concrete and small.
- Security risks are highlighted.
- Testing gaps are clear.

---

## 5) Pairing: copilot as a navigator

### Objective
Use Copilot to ask better questions during pair programming.

### Steps
1) Write a clear intention statement.
2) Ask Copilot to propose options and tradeoffs.

### Try with Copilot
Prompt:

"We need to add audit logging for updates. Propose 2 to 3 approaches and their tradeoffs in Laravel."

### Review checklist
- Options are feasible.
- Tradeoffs include performance and complexity.

---

## 6) Handling merge conflicts

### Objective
Use Copilot to resolve conflicts safely.

### Steps
1) Review conflicts manually first.
2) Ask Copilot to suggest a safe merge.

### Try with Copilot
Prompt:

"Given these conflict sections, propose a merge that preserves both changes and keeps tests passing."

### Review checklist
- Conflict resolution matches intended behavior.
- Tests compile and pass.

---

## 7) Shared prompts for common tasks

### Objective
Create a shared prompt library.

### Steps
1) Identify frequent tasks: tests, routes, models, docs.
2) Draft reusable prompts.

### Try with Copilot
Prompt:

"Create 8 reusable Copilot prompts for this Laravel project: controllers, routes, models, tests, and docs."

### Review checklist
- Prompts are short and specific.
- Each prompt specifies output format.

---

## 8) Keep security visible

### Objective
Make security reviews part of everyday prompts.

### Steps
1) Add security constraints to prompts.
2) Require validation and authorization steps.

### Try with Copilot
Prompt:

"Draft a controller action to update a Project. Include validation, authorization, and prevent mass assignment."

### Review checklist
- Uses validated data only.
- Authorization is present.
- Mass assignment is controlled.

---

## 9) Reduce N+1 and performance issues

### Objective
Make performance guidance part of team prompts.

### Steps
1) Identify common list views.
2) Enforce eager loading and pagination.

### Try with Copilot
Prompt:

"Refactor this index method to use eager loading, withCount, and pagination."

### Review checklist
- N+1 avoided with with() or withCount().
- Pagination is included.

---

## 10) Use Copilot to update docs

### Objective
Keep documentation current as code changes.

### Steps
1) Summarize code changes.
2) Ask Copilot to update docs.

### Try with Copilot
Prompt:

"Update the docs for the new Project endpoints, including routes, payloads, and errors."

### Review checklist
- Docs match real routes.
- Examples are correct.

---

## 11) Testing discipline

### Objective
Ensure tests are part of every change.

### Steps
1) Require tests in prompts.
2) Ask Copilot to generate them early.

### Try with Copilot
Prompt:

"Add feature tests for the Project endpoints. Include both happy path and authorization failures."

### Review checklist
- Tests cover edge cases.
- Auth failures are asserted.

---

## 12) Branch naming and commit messages

### Objective
Standardize branch names and commits.

### Steps
1) Use a prefix and short summary.
2) Keep commit messages actionable.

### Try with Copilot
Prompt:

"Given this task, suggest 3 branch names and 5 commit messages following conventional commits."

### Review checklist
- Branch names are short and clear.
- Commit messages are consistent.

---

## 13) Code ownership and files of concern

### Objective
Identify high-risk areas and reviewers.

### Steps
1) List critical files and modules.
2) Assign reviewers or owners.

### Try with Copilot
Prompt:

"List the critical files in a Laravel app that should have designated reviewers and why."

### Review checklist
- Includes auth, billing, config, and migrations.

---

## 14) Review checklist template

Use this as a baseline for PR reviews:

- Does the change have tests?
- Are validation and authorization present?
- Is any sensitive data exposed?
- Are queries efficient and paginated?
- Does the change align with team conventions?

---

## 15) Prompt patterns that work well

Short prompts often work better than long paragraphs. Examples:

- "Refactor this method for testability."
- "Add validation and authorization to this endpoint."
- "Write a minimal feature test for this route."
- "Summarize this change for a PR."

---

## 16) Common mistakes to watch

- Copilot may skip tests or validation.
- It might overlook team conventions.
- It can introduce over-engineering.

---

## 17) Capstone exercise

### Scenario
Your team is adding a "Milestone" feature:

- Model, migration, and controller.
- Routes and policies.
- Feature tests and docs.
- PR description and risk notes.

### Try with Copilot
Prompt:

"Plan and implement the Milestone feature in small commits. Include tests, docs, and a PR description."

### Checkpoints
- Each commit is reviewable.
- Tests pass after each commit.
- Docs updated alongside code.

---

## Notes and next steps

- Always read Copilot output before saving.
- Start with small prompts, then refine.
- For large changes, ask for a plan or outline first.

If you want, add a section on "Your team standards" and list naming, testing, and security rules for Copilot to follow.
