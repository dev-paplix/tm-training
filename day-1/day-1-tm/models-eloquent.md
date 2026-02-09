# Models and Eloquent with GitHub Copilot

This training teaches how to use GitHub Copilot to work with Laravel Models and Eloquent in this project. It mixes guidance with hands-on prompts and small exercises. Use it as a workshop script or self-paced lab.

## Goals

- Build and improve Eloquent models faster with Copilot.
- Generate relationships, scopes, and accessors safely.
- Avoid common pitfalls: mass assignment, N+1 queries, and hidden performance costs.
- Write clean queries and tests with AI assistance.

## Prerequisites

- Laravel app in this folder is set up and dependencies are installed.
- You have GitHub Copilot enabled in VS Code.
- Basic understanding of PHP and Laravel.

## How to use this training

- Read each section, then follow the prompt under "Try with Copilot".
- Always review Copilot output for correctness, security, and style.
- Prefer smaller prompts and iterate.

## Project orientation

Key files and folders used in this training:

- app/Models/User.php
- database/migrations/*_create_users_table.php
- database/factories/UserFactory.php
- routes/web.php

If a file is missing, create it or adapt the exercise to your project.

---

## 1) Create or refine a model

### Objective
Use Copilot to implement a clean, well-defined Eloquent model with sensible defaults.

### Steps
1) Open app/Models/User.php.
2) Review existing properties, traits, and class docblock.
3) Add or refine fillable, casts, and hidden fields.

### Try with Copilot
Prompt:

"Update this User model to include fillable fields for name, email, and password; hide password and remember_token; cast email_verified_at to datetime. Use idiomatic Laravel style."

### Review checklist
- Are you using $fillable or $guarded consistently?
- Are sensitive fields hidden?
- Are casts correct for dates and booleans?

---

## 2) Add a relationship

### Objective
Use Copilot to create a relationship method with correct return types.

### Steps
1) Identify related models you want (example: User has many posts).
2) Add a method with proper return type hints.

### Try with Copilot
Prompt:

"Add a hasMany relationship named posts() from User to Post. Include return type and import the relation class."

### Review checklist
- Return type is correct: HasMany, BelongsTo, etc.
- Uses the correct namespace for the related model.
- Method name matches Laravel conventions.

---

## 3) Create a scope for common queries

### Objective
Generate scoped queries that keep controllers clean.

### Steps
1) Pick a filter you expect to reuse (example: active users).
2) Add a local scope on the model.

### Try with Copilot
Prompt:

"Add a local scope scopeActive for users where is_active is true. Include type hints and use $query."

### Review checklist
- Scope is named scopeActive and called with User::active().
- Column name exists in the database or migration.

---

## 4) Accessors and mutators

### Objective
Generate accessors and mutators using modern attribute syntax.

### Steps
1) Choose a computed attribute (example: full_name).
2) Add an accessor using Attribute::make.

### Try with Copilot
Prompt:

"Add an accessor fullName that combines first_name and last_name using the Attribute class. Include import and return type."

### Review checklist
- Uses Attribute::make with get and set as needed.
- Accessor name matches attribute: fullName => full_name.

---

## 5) Mass assignment protection

### Objective
Validate Copilot output for security.

### Steps
1) Ask Copilot to add $fillable fields.
2) Manually check you did not allow unsafe fields (role, is_admin).

### Try with Copilot
Prompt:

"Given these table columns, list safe fillable fields for the User model: name, email, password, role, is_admin, email_verified_at."

### Review checklist
- Role and is_admin should usually NOT be mass assignable.
- Consider $guarded for sensitive fields.

---

## 6) Factories for test data

### Objective
Use Copilot to create realistic factories.

### Steps
1) Open database/factories/UserFactory.php.
2) Add optional states (example: unverified, admin).

### Try with Copilot
Prompt:

"Add states to UserFactory: unverified with email_verified_at null, and admin with is_admin true."

### Review checklist
- State names and fields align with migration columns.
- Defaults remain realistic.

---

## 7) Eloquent queries in controllers

### Objective
Generate clean query logic and avoid N+1 issues.

### Steps
1) Open a controller in app/Http/Controllers.
2) Ask Copilot to create a query with eager loading.

### Try with Copilot
Prompt:

"Create an index method that returns users with their posts and roles, orders by created_at desc, and paginates 15 per page."

### Review checklist
- Uses with() for relations.
- Avoids loading too much data.
- Pagination uses ->paginate(15).

---

## 8) Guard against N+1 queries

### Objective
Teach Copilot to use eager loading and constraints.

### Steps
1) Identify a list view that accesses related models.
2) Ask Copilot to optimize with with() or load().

### Try with Copilot
Prompt:

"Refactor this query to avoid N+1 when showing users and each user's posts count. Use withCount."

### Review checklist
- Uses withCount('posts').
- Avoids iterating with extra queries.

---

## 9) Query builder vs Eloquent

### Objective
Use Copilot to choose the right abstraction.

### Steps
1) Ask for a query using the query builder.
2) Ask for the Eloquent equivalent.

### Try with Copilot
Prompt:

"Show a query builder version and an Eloquent version that fetches verified users created in the last 30 days."

### Review checklist
- Both queries are equivalent.
- Dates use Carbon and are timezone-safe.

---

## 10) Soft deletes

### Objective
Add soft delete support and safe restore flows.

### Steps
1) Add SoftDeletes trait and migration column.
2) Ask Copilot for restore examples.

### Try with Copilot
Prompt:

"Add soft deletes to the User model and show how to query only trashed and restore."

### Review checklist
- Migration adds deleted_at.
- Model uses SoftDeletes and import.
- Query examples: onlyTrashed, withTrashed, restore.

---

## 11) Global scopes

### Objective
Generate a global scope for multi-tenancy or visibility.

### Steps
1) Create a scope class in app/Models/Scopes.
2) Register it in the model.

### Try with Copilot
Prompt:

"Create a global scope that limits queries to the current account_id. Add it to the User model."

### Review checklist
- Scope uses addGlobalScope.
- Account id is resolved safely (auth user or request).

---

## 12) Casting JSON and arrays

### Objective
Use Copilot to cast JSON fields to array or collection.

### Steps
1) Ensure a json column exists (example: settings).
2) Add cast and accessor as needed.

### Try with Copilot
Prompt:

"Add a settings json cast on the User model and an accessor that returns a default array when null."

### Review checklist
- Casts include 'settings' => 'array'.
- Accessor handles null safely.

---

## 13) Eloquent API resources

### Objective
Use Copilot to create clean API responses.

### Steps
1) Create a Resource class in app/Http/Resources.
2) Map model fields explicitly.

### Try with Copilot
Prompt:

"Create a UserResource that returns id, name, email, and created_at, with email only for the authenticated user."

### Review checklist
- Authorization logic is correct.
- Dates are formatted consistently.

---

## 14) Tests with factories

### Objective
Generate tests that validate scopes and relationships.

### Steps
1) Open tests/Feature or tests/Unit.
2) Ask Copilot to create a test using factories.

### Try with Copilot
Prompt:

"Write a test to confirm User::active() only returns users with is_active true. Use factories and assert count."

### Review checklist
- Tests are deterministic.
- Uses RefreshDatabase trait.

---

## 15) Performance tips to teach Copilot

When you prompt Copilot, include constraints and intent:

- "Use eager loading for any relations accessed in a loop."
- "Avoid selecting *; select only needed columns."
- "Prefer withCount for counts and avoid nested queries."

---

## 16) Prompt patterns that work well

Short prompts often work better than long paragraphs. Examples:

- "Create a scopeActive on User. Type hints."
- "Add belongsTo company() relation."
- "Use Attribute::make for fullName accessor."
- "Refactor to avoid N+1 in index method."

---

## 17) Common mistakes to watch

- Copilot may suggest $guarded = []; for convenience. That can be risky.
- It may assume column names that do not exist. Verify migrations.
- It might omit imports or use the wrong class namespace.

---

## 18) Capstone exercise

Create a new model and fully wire it up with Copilot.

### Scenario
Build a "Project" model with these features:

- Fields: name, description, is_active, owner_id.
- belongsTo owner (User) and hasMany tasks.
- scopeActive for active projects.
- Factory states: inactive, withOwner.
- API Resource that hides internal fields.

### Try with Copilot
Prompt:

"Create a Project model with fillable fields, casts, relationships, and a scopeActive. Add a factory with states inactive and withOwner."

### Checkpoints
- Verify migrations and columns match.
- Confirm relationships load correctly with eager loading.
- Add a unit test that asserts scopeActive works.

---

## Notes and next steps

- Always read Copilot output before saving.
- Start with small prompts, then refine.
- For large changes, ask for a plan or outline first.

If you want, add a section on "Your team standards" and list naming, testing, and security rules for Copilot to follow.
