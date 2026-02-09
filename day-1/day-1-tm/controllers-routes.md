# Controllers and Routes with GitHub Copilot

This training teaches how to use GitHub Copilot to build clean controllers and routes in this Laravel project. It includes prompts, review checklists, and small exercises.

## Goals

- Generate controllers and routes quickly while keeping code readable.
- Use REST conventions and route model binding correctly.
- Keep controllers thin by moving logic into models, services, and form requests.
- Avoid common pitfalls: over-fetching, missing validation, and insecure actions.

## Prerequisites

- Laravel app in this folder is set up and dependencies are installed.
- You have GitHub Copilot enabled in VS Code.
- Basic understanding of HTTP, routing, and controllers.

## How to use this training

- Read each section, then follow the prompt under "Try with Copilot".
- Always review Copilot output for correctness, security, and style.
- Prefer smaller prompts and iterate.

## Project orientation

Key files and folders used in this training:

- routes/web.php
- routes/console.php
- app/Http/Controllers
- app/Http/Requests
- app/Models

---

## 1) Basic route and controller

### Objective
Create a controller action and route using REST conventions.

### Steps
1) Create a controller in app/Http/Controllers.
2) Add a route in routes/web.php.

### Try with Copilot
Prompt:

"Create a UsersController with an index method returning a view 'users.index'. Add a GET /users route that points to it."

### Review checklist
- Controller name and namespace are correct.
- Route uses controller class syntax.
- View name exists or is created.

---

## 2) Route model binding

### Objective
Use implicit binding to reduce boilerplate.

### Steps
1) Add a show method that accepts a model.
2) Add a route with a model parameter.

### Try with Copilot
Prompt:

"Add a show method to UsersController that accepts User $user and returns a view 'users.show'. Add a route GET /users/{user}."

### Review checklist
- Parameter name matches the route placeholder.
- Type-hinted model is correct.
- Controller action remains small.

---

## 3) Resource controllers

### Objective
Generate resource routes and scaffold methods.

### Steps
1) Create a resource controller.
2) Register resource routes.

### Try with Copilot
Prompt:

"Generate a ProjectsController with index, create, store, show, edit, update, destroy. Add Route::resource for projects."

### Review checklist
- Routes follow REST conventions.
- Methods exist with correct signatures.
- Use route names like projects.index.

---

## 4) Form request validation

### Objective
Use Form Requests to keep controllers thin.

### Steps
1) Create a request class in app/Http/Requests.
2) Inject it into a controller method.

### Try with Copilot
Prompt:

"Create StoreProjectRequest with rules for name (required, max 255) and description (nullable, string). Use it in ProjectsController@store."

### Review checklist
- Controller uses $request->validated().
- Validation rules are correct.
- Request is authorized appropriately.

---

## 5) Redirects and flash messages

### Objective
Return consistent redirects with success messages.

### Steps
1) Add a store action that creates a model.
2) Redirect with a session flash message.

### Try with Copilot
Prompt:

"In ProjectsController@store, create the Project from validated data and redirect to projects.show with a success message."

### Review checklist
- Uses validated data, not raw input.
- Redirects to a named route.
- Flash message is consistent.

---

## 6) Authorization in controllers

### Objective
Use policies or gates for secure actions.

### Steps
1) Add authorize calls in update/destroy.
2) Keep authorization close to sensitive actions.

### Try with Copilot
Prompt:

"Add authorization checks to ProjectsController@update and @destroy using $this->authorize."

### Review checklist
- Policy exists and matches model.
- Authorization happens before changes.

---

## 7) API controllers and resources

### Objective
Return JSON with API resources.

### Steps
1) Create a resource class.
2) Return it from a controller.

### Try with Copilot
Prompt:

"Create an API controller that returns a paginated list of users using UserResource."

### Review checklist
- Uses Resource::collection for lists.
- Paginates with ->paginate().
- Avoids exposing sensitive fields.

---

## 8) Route groups and middleware

### Objective
Group routes for auth and prefixes.

### Steps
1) Create a route group with middleware.
2) Add nested routes inside.

### Try with Copilot
Prompt:

"Create a route group with auth middleware and prefix /dashboard. Add routes for projects index and show."

### Review checklist
- Middleware is correct for auth.
- Named routes are consistent.
- Paths are clean and predictable.

---

## 9) Route constraints

### Objective
Use constraints to validate route params.

### Steps
1) Add whereNumber or regex constraint.
2) Keep parameter names aligned.

### Try with Copilot
Prompt:

"Add a route for /reports/{year}/{month} with numeric constraints and a ReportsController@index action."

### Review checklist
- Constraints match expected formats.
- Controller signature matches parameters.

---

## 10) Single action controllers

### Objective
Use invokable controllers for simple endpoints.

### Steps
1) Create a controller with __invoke.
2) Register it in routes.

### Try with Copilot
Prompt:

"Create an invokable controller that shows a health status JSON response. Add a /health route."

### Review checklist
- Controller has __invoke.
- Route uses controller class only.
- Response is JSON with status 200.

---

## 11) Pagination and filters

### Objective
Build clean index actions with filters.

### Steps
1) Add optional filters via query params.
2) Keep filtering logic readable.

### Try with Copilot
Prompt:

"Add filters for 'status' and 'owner' to ProjectsController@index using query params. Paginate 15."

### Review checklist
- Filters are optional and safe.
- Uses query builder or scopes.
- Pagination preserved.

---

## 12) Error handling and 404s

### Objective
Return proper errors with not found logic.

### Steps
1) Use findOrFail or route binding.
2) Return appropriate responses for APIs.

### Try with Copilot
Prompt:

"Refactor this controller to use route model binding and return 404 JSON for missing resources."

### Review checklist
- Uses binding or findOrFail.
- API responses include proper status codes.

---

## 13) Keep controllers thin

### Objective
Move business logic out of controllers.

### Steps
1) Identify large methods.
2) Move logic into a service or model method.

### Try with Copilot
Prompt:

"Extract the report-building logic into a ReportService and inject it into the controller."

### Review checklist
- Controller calls service methods only.
- Service class is testable.
- Dependencies are injected via constructor.

---

## 14) Route naming conventions

### Objective
Use consistent route names for maintainability.

### Steps
1) Use ->name() or resource routes.
2) Update references in views.

### Try with Copilot
Prompt:

"Name the user routes with users.* and update the view links to use route('users.index') etc."

### Review checklist
- Named routes are used everywhere.
- Links use route() helper.

---

## 15) Testing controllers and routes

### Objective
Use feature tests to verify endpoints.

### Steps
1) Create tests in tests/Feature.
2) Use HTTP assertions.

### Try with Copilot
Prompt:

"Write a feature test for GET /projects that asserts status 200 and view name projects.index."

### Review checklist
- Uses RefreshDatabase if needed.
- Asserts correct status and view.

---

## 16) Prompt patterns that work well

Short prompts often work better than long paragraphs. Examples:

- "Create a resource controller for tasks."
- "Add auth middleware group for /dashboard."
- "Use route model binding for Project."
- "Refactor index to use scopes and pagination."

---

## 17) Common mistakes to watch

- Copilot may skip validation. Always add Form Requests or validate().
- It might put heavy logic in controllers. Move it out.
- It may use array access on Request; prefer $request->input().

---

## 18) Capstone exercise

Build a small feature end-to-end using Copilot.

### Scenario
Add a "Task" resource under projects:

- Nested routes: /projects/{project}/tasks.
- Controller: TasksController with index, store, destroy.
- Validation: StoreTaskRequest.
- Authorization: only project owner can create or delete.

### Try with Copilot
Prompt:

"Create nested task routes under projects. Implement TasksController index, store, destroy with validation and authorization."

### Checkpoints
- Nested routes include project binding.
- Authorization uses policies.
- Tests confirm access control.

---

## Notes and next steps

- Always read Copilot output before saving.
- Start with small prompts, then refine.
- For large changes, ask for a plan or outline first.

If you want, add a section on "Your team standards" and list naming, testing, and security rules for Copilot to follow.
