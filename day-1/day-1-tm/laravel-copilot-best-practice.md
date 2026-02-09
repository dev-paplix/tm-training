# Customizing Copilot for Laravel Best Practices

This training shows how to tune GitHub Copilot prompts and workflows so generated code follows Laravel best practices. It includes reusable prompt patterns, review checklists, and exercises to align output with team standards.

## Goals

- Make Copilot outputs consistent with Laravel conventions.
- Reduce security and performance regressions.
- Standardize prompts the team can reuse.
- Keep changes small, testable, and reviewable.

## Prerequisites

- GitHub Copilot enabled in VS Code.
- Basic Laravel knowledge (controllers, models, requests, policies).
- Familiarity with your team standards or coding rules.

## How to use this training

- Read each section, then use the prompt under "Try with Copilot".
- Always review suggestions before saving.
- Prefer iterative prompts that include constraints.

---

## 1) Start with a ruleset prompt

### Objective
Create a short ruleset you can reuse in prompts.

### Steps
1) Write 5 to 8 bullet rules that match your team practices.
2) Save them in a snippet or paste at the start of prompts.

### Try with Copilot
Prompt:

"Create a short Laravel coding ruleset for Copilot. Include validation, authorization, query performance, and tests. Keep it to 8 bullets."

### Review checklist
- Rules are concise and specific.
- Rules cover security and performance.
- Rules match existing codebase.

---

## 2) Enforce Form Requests

### Objective
Make Copilot consistently use Form Requests for validation.

### Steps
1) Add a rule: "Use Form Requests for validation." 
2) Ask Copilot to scaffold request classes.

### Try with Copilot
Prompt:

"Using Form Requests only, create StoreProjectRequest and UpdateProjectRequest. Add validation rules and authorize stubs."

### Review checklist
- Controllers call $request->validated().
- Rules are complete and realistic.

---

## 3) Standardize authorization

### Objective
Ensure all sensitive actions are authorized.

### Steps
1) Add a rule: "Authorize create/update/delete." 
2) Use policies or gates in controllers.

### Try with Copilot
Prompt:

"Update this controller to call $this->authorize for create, update, and delete actions."

### Review checklist
- Policy methods exist.
- Authorization happens before write operations.

---

## 4) Control mass assignment

### Objective
Make Copilot avoid risky mass assignment patterns.

### Steps
1) Add a rule: "Use $fillable with safe fields only." 
2) Ask for a safe list based on migrations.

### Try with Copilot
Prompt:

"Given these columns, choose safe $fillable for Project. Exclude admin-only fields."

### Review checklist
- Sensitive fields excluded.
- Uses $fillable or guarded consistently.

---

## 5) Avoid N+1 queries

### Objective
Make eager loading part of standard prompts.

### Steps
1) Add a rule: "Use with() or withCount() when looping relations." 
2) Ask Copilot to refactor queries.

### Try with Copilot
Prompt:

"Refactor this index query to avoid N+1. Use withCount and eager loading."

### Review checklist
- No extra queries per row.
- Pagination preserved.

---

## 6) Keep controllers thin

### Objective
Move logic out of controllers into services or models.

### Steps
1) Identify large methods.
2) Ask Copilot to extract logic.

### Try with Copilot
Prompt:

"Extract this report generation logic into a ReportService and inject it into the controller."

### Review checklist
- Controller is small and readable.
- Service class is testable.

---

## 7) Standardize API responses

### Objective
Use API resources for all JSON responses.

### Steps
1) Add a rule: "Use Resource classes for JSON." 
2) Ask Copilot to use Resource::collection.

### Try with Copilot
Prompt:

"Return a paginated list of users using UserResource::collection with pagination metadata."

### Review checklist
- Resource maps only safe fields.
- Pagination is preserved.

---

## 8) Add testing expectations

### Objective
Require tests in prompts.

### Steps
1) Add a rule: "Every feature includes tests." 
2) Ask for tests before or with code.

### Try with Copilot
Prompt:

"Generate feature tests for the Project endpoints (index, store, update, delete)."

### Review checklist
- Tests cover happy and failure paths.
- Uses RefreshDatabase when needed.

---

## 9) Use consistent naming

### Objective
Keep naming consistent across routes, views, and files.

### Steps
1) Define naming conventions (snake_case, kebab-case, etc.).
2) Ask Copilot to follow them.

### Try with Copilot
Prompt:

"Use route names projects.* and views under projects/ when creating controller actions."

### Review checklist
- Names match existing patterns.
- No conflicting names.

---

## 10) Reduce over-fetching

### Objective
Select only needed fields for list pages.

### Steps
1) Add a rule: "Avoid select * in list views." 
2) Ask Copilot to use select().

### Try with Copilot
Prompt:

"Refactor the users index query to select only id, name, email, created_at."

### Review checklist
- select() is used for lists.
- Fields match UI needs.

---

## 11) Reusable prompt templates

### Objective
Build prompt templates with slots.

### Template
Use this pattern for consistent results:

"Rules: [paste team rules]. Task: [task]. Output: [files, tests]. Constraints: [performance, security]."

### Try with Copilot
Prompt:

"Rules: Use Form Requests, authorize writes, eager load relations. Task: Add TasksController with index and store. Output: controller + request + tests. Constraints: paginate 15, no select *."

### Review checklist
- Output matches files requested.
- Constraints are followed.

---

## 12) Align with Laravel versions

### Objective
Avoid outdated patterns in Copilot output.

### Steps
1) Provide the Laravel version in prompts.
2) Specify preferred syntax.

### Try with Copilot
Prompt:

"Laravel 11 project. Use attribute casting and modern validation syntax. Update this controller accordingly."

### Review checklist
- Output matches your Laravel version.
- No deprecated methods.

---

## 13) Safe database changes

### Objective
Generate migrations with safe defaults.

### Steps
1) Add constraints and indexes.
2) Ask Copilot to include down() methods.

### Try with Copilot
Prompt:

"Create a migration for projects with name, description, is_active, owner_id (FK). Add indexes and a safe down()."

### Review checklist
- Foreign keys and indexes are present.
- down() is correct and reversible.

---

## 14) Consistent error handling

### Objective
Standardize how errors are returned.

### Steps
1) Define a JSON error shape for APIs.
2) Ask Copilot to follow it.

### Try with Copilot
Prompt:

"Use a JSON error shape {message, errors} for validation and not found responses. Update this API controller."

### Review checklist
- Error shape is consistent.
- Status codes are correct.

---

## 15) Security-focused prompt add-ons

Add these lines to prompts when needed:

- "Use $fillable with only safe fields."
- "Use authorize() for write operations."
- "Validate input with Form Requests."
- "Avoid exposing hidden fields."

---

## 16) Common mistakes to watch

- Copilot may use $guarded = []; for convenience.
- It might skip eager loading.
- It can forget to add tests or policies.

---

## 17) Capstone exercise

### Scenario
Create a "Team" feature following all best practices:

- Model, migration, and controller.
- Form Requests and policies.
- Resource class for API.
- Feature tests for CRUD.

### Try with Copilot
Prompt:

"Rules: Use Form Requests, authorize writes, eager load relations, avoid select *. Task: Implement Team CRUD with API resources and tests."

### Checkpoints
- Each layer follows the rules.
- Tests cover auth and validation.
- No N+1 queries in list endpoints.

---

## Notes and next steps

- Always review Copilot output before saving.
- Start with small prompts, then refine.
- For large changes, ask for a plan or outline first.

If you want, add a section on "Your team standards" and include your exact rules and linting configurations.
