# Project-Based Architecture Learning Path
## Companion to the Architecture, System Design & Design Principles Plan

---

## How This Works

Each phase has **one primary project** that you build incrementally, **four reinforcement projects** that drill the same concepts in different domains, plus **focused mini-exercises** that isolate specific skills. The primary project is the most detailed and should be done first. The reinforcement projects are shorter (1–2 weeks each) and deliberately target the areas where one project isn't enough repetition to build fluency. All projects are *different apps* — this forces you to practice setting up good architecture from scratch multiple times.

**Stack for all projects:** TypeScript, React, Next.js (App Router), Prisma or Drizzle, PostgreSQL, Vitest, Playwright.

---

## The Anti-Overengineering Discipline

This learning path teaches you patterns, abstractions, and architectural layers. That knowledge is dangerous without an equally strong instinct for *when not to use them*. The rules below apply to **every project in this document** and are as important as the architecture concepts themselves.

### Rule 1: Time-Box Everything. Ship at the Deadline.

Before starting any project, set a hard deadline. When time's up, stop. Whatever you have IS the deliverable. Write a short retrospective about what you cut and what you shipped.

- **Primary projects:** 2-week time-box per increment (as written)
- **Reinforcement projects:** 1-week time-box, strict. Not "1 week then polish." 1 week then stop.
- **Gap projects:** 2-week time-box

If the deadline arrives and you have a beautiful domain layer but no working UI — that's a failure of prioritization. You learned something valuable about shipping.

### Rule 2: Working Vertical Slice First, Always

For every project, the first thing you build is a **single feature that works end-to-end** — from UI to database and back. Not the domain layer in isolation. Not the perfect schema. One ugly, complete vertical slice.

For the finance tracker, this means: a user can create a transaction and see it in a list. One page, one form, one API route, one database table, one query. Get this working and deployed (even locally) within the first 15% of your time-box. Everything else builds on top of a working system.

**Why this fights overengineering:** It's very hard to gold-plate your repository interfaces when you have a working app asking you to build the next feature instead.

### Rule 3: Justify Every Abstraction in Writing

Before introducing any of the following, write one sentence in your `DECISIONS.md` explaining what **concrete, current pain** it solves:

- A new interface/abstraction layer
- A generic utility or helper function
- A design pattern (repository, factory, strategy, etc.)
- An event bus or message system
- A new shared/common module

If your justification contains the words "in case", "might need", "future", or "could be" — you don't need it yet. Build the simple thing. You can always extract the pattern later when the pain is real.

**Example of a good justification:** *"Extracted IPaymentGateway interface because I need to run service tests without hitting Stripe, and the fake implementation saves 3 seconds per test run."*

**Example of a bad justification:** *"Created IPaymentGateway interface in case we switch payment providers someday."*

### Rule 4: The YAGNI Audit (Do at Every Midpoint)

Halfway through every project time-box, stop building features and do this:

1. List every file, class, and function you've created
2. For each one, answer: "Is this being used by a feature that a user can interact with RIGHT NOW?"
3. If the answer is no — delete it. Not comment it out. Delete it. Git has your back.
4. Count how many things you deleted. Write the number down. Track this across projects.

Early on, you'll delete a lot. That's the lesson. Over time, you'll learn to not build it in the first place.

### Rule 5: Complexity Budget

Each project gets a complexity budget. Before you start, define:

- **Max files:** How many source files should this project have? Set a number. (A reinforcement project might be 15–25 files. A primary project 40–60.) If you're over budget, you're probably over-abstracting.
- **Max depth:** How many layers of indirection does a request pass through? If a button click traverses more than 4 layers (component → hook → API function → API route → service → repository), ask whether every layer is earning its keep.
- **Max dependencies:** How many npm packages are you installing? Each one is a decision with maintenance cost. Can you write the 20 lines yourself instead of importing a library?

These aren't rigid limits — they're forcing functions for awareness. When you exceed a budget, you should *know* you're doing it and *know why*.

### Rule 6: The Deletion Milestone

Every primary project has an explicit **deletion milestone** near the end. You will:

1. Identify the most "architecturally elegant" abstraction you built
2. Delete it entirely
3. Inline the logic directly where it's used
4. Evaluate honestly: is the code worse? By how much? Is it *actually* harder to work with, or just less aesthetically pleasing?

Sometimes the abstraction was justified and you'll revert. Sometimes you'll realize the simpler version is better. Both outcomes are the lesson.

---

## Phase 1: Foundations (Weeks 1–8)

### Concepts Covered
- Separation of Concerns & Layered Architecture
- SOLID Principles in TypeScript
- Domain Modeling & Data Modeling

---

### Primary Project: **Personal Finance Tracker**

A multi-user app where users track income, expenses, budgets, and see reports. This domain is rich enough to force real modeling decisions but simple enough to focus on architecture over features.

#### Why This Domain
- Natural entities with real relationships (accounts, transactions, categories, budgets)
- Business rules that belong in a service layer, not in UI or API routes (budget threshold alerts, category rollups, recurring transactions)
- Forces you to think about who owns what data (multi-user)

#### Build It In These Increments

**Week 1–2: Domain Layer Only (No UI, No API)**

Build the core domain as plain TypeScript classes and functions with zero framework dependencies. This is the most important exercise — it forces separation of concerns from day one.

- Define entity types: `User`, `Account`, `Transaction`, `Category`, `Budget`
- Define value objects: `Money` (amount + currency), `DateRange`, `TransactionType`
- Write domain logic as pure functions or service classes:
  - `categorizeTransaction(transaction, rules): Category`
  - `calculateBudgetRemaining(budget, transactions): Money`
  - `generateMonthlyReport(transactions, dateRange): Report`
- Write unit tests for ALL domain logic (Vitest, no mocking needed since no dependencies)
- **Checkpoint:** Can you run your entire domain test suite without a database, without Next.js, without React? If yes, you've achieved separation of concerns.

**Week 3–4: Data Layer**

Add persistence without touching domain logic.

- Define Prisma/Drizzle schema that maps to your domain entities
- Build repository classes that translate between DB records and domain entities:
  - `TransactionRepository.findByAccountAndDateRange(accountId, range): Transaction[]`
  - `BudgetRepository.findActiveBudgets(userId): Budget[]`
- Repositories return domain entities, NOT Prisma/Drizzle types — this is critical
- Write integration tests that test repositories against a real test database
- **SOLID focus:** Apply Dependency Inversion — your service layer depends on repository *interfaces*, not concrete implementations. Define `ITransactionRepository` as a TypeScript interface.

**Week 5–6: API Layer**

Add Next.js API routes that delegate to service classes.

- API routes should be thin — validate input, call service, format response
- Each route: parse request → validate with Zod → call service → return response
- Implement proper HTTP semantics:
  - `POST /api/transactions` → 201 Created
  - `GET /api/transactions?account=X&from=Y&to=Z` → 200 with array
  - `PUT /api/transactions/:id` → 200 with updated entity
  - `DELETE /api/transactions/:id` → 204 No Content
- **SOLID focus:** Single Responsibility — if any API route file is doing more than routing, something is wrong.

**Week 7–8: Presentation Layer**

Build the React frontend.

- Components that call your API and display data
- Keep ALL business logic out of components (no budget calculations in React)
- Forms with client-side validation (Zod schemas shared between client and server)
- **Checkpoint:** Delete your entire `app/` directory of React components. Does your API still work perfectly with curl/Postman? If yes, your layers are truly independent.

---

### Reinforcement Project 1A: **Recipe & Meal Planner**

A solo-user app where you plan weekly meals, manage recipes with ingredients, generate grocery lists, and track nutritional totals.

#### What This Reinforces
- **Domain modeling depth:** This domain is loaded with value objects — `Quantity` (amount + unit like "2 cups"), `NutritionalInfo` (calories, protein, carbs, fat), `ServingSize`. Getting these right as value objects rather than primitives is the core lesson.
- **Business logic in the domain layer:** Unit conversion (cups to ml, oz to grams), scaling a recipe from 4 servings to 6, aggregating nutritional info across a full meal plan — all of this is pure domain logic with zero UI or DB dependency.
- **Entity vs. value object distinction:** A `Recipe` is an entity (has identity, can be updated). A `Quantity` of "200g" is a value object (no identity, immutable, defined by its attributes). Practicing this distinction repeatedly is how it becomes intuitive.

#### Architecture Focus
- Build the domain layer first with 100% test coverage before adding any persistence
- `Recipe` entity contains `Ingredient[]`, each with a `Quantity` value object
- `MealPlan` aggregates multiple `Recipe` references across days of the week
- `GroceryListGenerator` service takes a `MealPlan` and produces a consolidated `GroceryList` (combining duplicate ingredients, summing quantities with unit conversion)
- Repositories should return domain types, not ORM types

#### Key Checkpoint
Write a test that creates a meal plan, generates a grocery list, and verifies that "2 cups flour" from one recipe and "1.5 cups flour" from another become "3.5 cups flour" on the list. This test should run with NO database and NO framework — just pure TypeScript.

---

### Reinforcement Project 1B: **Library Book Lending System**

A system for a small library: catalog books, register members, handle checkouts/returns, manage holds, and enforce lending rules.

#### What This Reinforces
- **Business rules as domain logic:** A member can hold max 5 books. A book on hold can't be checked out by someone else. Overdue books block new checkouts. Late fees accrue per day. These rules MUST live in a service or domain layer, never in an API route.
- **State transitions on entities:** A `Book` copy has states: available → checked-out → returned → available (or available → on-hold → checked-out → ...). Modeling valid transitions and rejecting invalid ones is a core domain modeling skill.
- **Separation of concerns under pressure:** The temptation will be to put "is this member allowed to check out?" logic in the API handler. Resist. Extract a `LendingPolicyService` that encapsulates all rules.

#### Architecture Focus
- Entities: `Book`, `BookCopy`, `Member`, `Checkout`, `Hold`
- Value objects: `ISBN`, `DateRange`, `Fee`
- Service layer: `CheckoutService.checkOut(memberId, copyId): Result<Checkout, LendingError>`
- The `LendingError` should be a discriminated union: `MaxBooksExceeded | BookUnavailable | MemberSuspended | ...`
- Build the Dependency Inversion: `CheckoutService` depends on `IBookRepository` and `IMemberRepository` interfaces, not implementations

#### Key Checkpoint
Can you swap your PostgreSQL repositories for in-memory Map-based repositories and have every service test still pass? If yes, your dependency inversion is working.

---

### Reinforcement Project 1C: **Workout & Fitness Tracker**

Users log workouts (exercises, sets, reps, weight), track personal records, and view progress over time with calculated metrics.

#### What This Reinforces
- **Rich value objects:** `Weight` (amount + unit: kg/lb with conversion), `Duration`, `Distance`, `RepScheme` (sets x reps x weight). This domain forces you to model values that carry behavior (unit conversion, comparison, arithmetic).
- **Derived/computed domain logic:** "Personal record" is calculated by comparing a lift to all historical entries for that exercise. "Weekly volume" is total weight x reps across all sets. "Estimated one-rep max" uses a formula (Epley/Brzycki). All of this is pure domain math.
- **SOLID — Single Responsibility in practice:** You'll be tempted to put PR-detection logic inside the `Workout` entity. Instead, create a `PersonalRecordService` that takes workout history and determines records. Each class does one thing.

#### Architecture Focus
- Build a `WorkoutAnalytics` domain service that computes: PRs, weekly volume, muscle group distribution, strength progression over time
- All calculations are pure functions operating on domain types — fully testable with no mocking
- The presentation layer only formats and displays what the domain layer computes
- Practice Interface Segregation: the analytics service doesn't need the full `IWorkoutRepository`, it only needs `IWorkoutQueryRepository` with read-only methods

#### Key Checkpoint
Write 15+ unit tests for your domain analytics functions. They should all run in under 1 second with zero I/O. This proves your domain is truly separated.

---

### Reinforcement Project 1D: **Markdown Blog Engine**

A content management system where authors write posts in Markdown, organize them with tags and categories, and readers can browse, search, and filter published content.

#### What This Reinforces
- **Layer independence made visible:** The content model (posts, drafts, tags, publication status) is entirely separate from how it's rendered (Markdown → HTML), which is separate from how it's stored. You can swap the rendering engine or the storage backend without touching the other layers.
- **Publication lifecycle as domain logic:** A post moves through draft → review → published → archived. Only certain transitions are valid. Scheduled publishing (publish at a future date) requires the domain to understand time-based rules.
- **SOLID — Open/Closed Principle:** Add support for different content formats (Markdown, rich text, plain text) without modifying existing code. Use a `ContentRenderer` interface with implementations for each format.

#### Architecture Focus
- `Post` entity with a `PublicationStatus` value object that enforces valid state transitions
- `ContentRenderer` interface with `MarkdownRenderer` and `PlainTextRenderer` implementations — demonstrates Open/Closed Principle
- `PostService` handles publishing rules; `ContentService` handles rendering — Single Responsibility
- Repository layer abstracts storage; the service layer never knows if posts are in PostgreSQL or a flat file
- Implement a `SlugGenerator` value object that creates URL-safe slugs from titles, handling collisions

#### Key Checkpoint
Add a new content format (e.g., AsciiDoc) by creating ONLY a new `AsciiDocRenderer` class. If you have to modify any existing code to add the new format, your Open/Closed Principle application needs work.

---

### Mini-Exercises (Do Alongside the Primary Project)

#### Exercise 1.1: "Layering Audit" Refactor

Find any open-source Express/Next.js CRUD app on GitHub (there are hundreds of todo or blog apps). Clone it and refactor it to have proper layers. Most will have business logic jammed in API route handlers. Extract it. This teaches you to *see* violations of separation of concerns.

#### Exercise 1.2: SOLID Violations Kata

Create a file called `solid-violations.ts`. Write deliberately bad code that violates each SOLID principle. Then refactor each violation with a comment explaining the principle. Example:

```typescript
// VIOLATION: Single Responsibility
// This class handles user data, email sending, AND logging
class UserManager {
  createUser(data: UserData) {
    // validates
    // saves to DB
    // sends welcome email
    // logs the event
  }
}

// REFACTORED: Each class has one reason to change
class UserService { createUser(data: UserData): User { ... } }
class WelcomeEmailSender { send(user: User): void { ... } }
class UserEventLogger { log(event: UserEvent): void { ... } }
```

#### Exercise 1.3: Domain Model Sketch-First

Before writing any code for the finance tracker, spend 2 hours with pen and paper (or a whiteboard tool):
- Draw your entities and their relationships
- List every business rule you can think of ("a transaction must belong to exactly one account", "a budget cannot have a negative limit")
- Decide what's an entity vs. a value object
- Write this all down BEFORE opening your editor

#### Exercise 1.4: "One File Per Layer" Constraint Build

Build the fitness tracker (Project 1C) with a hard constraint: **maximum 3 source files** for the backend — one for the API routes, one for the service/domain logic, one for the data access. No splitting allowed until a specific file crosses 300 lines. When it does, write in your decision log WHICH part is painful and WHY you're splitting, then extract the minimum to relieve the pain.

**What this trains:** Most devs create 20 files on day one because they were taught to. This forces you to feel when structure is *needed* rather than applying it reflexively. You'll discover that some "best practices" emerge naturally from pain, while others are cargo cult.

#### Exercise 1.5: "4-Hour Speed Build"

Pick any reinforcement project from this phase (1A–1D) that you haven't built yet. Set a 4-hour timer. Build and "ship" (working locally with at least one full feature) before the timer ends. No setup perfectionism — no linter config, no folder structure planning, no CI pipeline. Just build.

After the timer stops, write a retrospective:
1. What did you actually ship in 4 hours?
2. What did you waste time on that didn't matter?
3. What shortcut did you take that you're glad you took?
4. What shortcut did you take that you'd never take in production? Why is the line where it is?

Then (important): look at your code and identify which patterns from the "proper" primary project build you ACTUALLY missed and which you didn't need. This is how you calibrate your instinct for minimum viable architecture.

#### Exercise 1.6: "Premature Abstraction Autopsy"

Find a TypeScript/Node project on GitHub that's obviously over-engineered for what it does (a todo app with 40+ files, a blog with a hexagonal architecture, etc. — they're everywhere). Clone it and do an audit:
- Count the files, classes, interfaces, and layers
- Trace a single user action (e.g., "create a todo") through every layer
- For each layer/abstraction, write: "This exists because ___." Be honest — if the real answer is "because someone read Clean Architecture last week," write that.
- Estimate: how many files would a senior dev need to build the same functionality if they were shipping under a deadline? Sketch that simpler version.

---

## Phase 2: API & Data Patterns (Weeks 9–16)

### Concepts Covered
- REST API Design (deep)
- Database Design & ORM Patterns
- Error Handling & Validation Architecture
- Repository & Service Patterns

---

### Primary Project: **Multi-Tenant Inventory Management System**

A B2B app where multiple organizations manage their product inventory, suppliers, purchase orders, and stock levels. Think: a simplified version of what a small warehouse or retail chain would use.

#### Why This Domain
- Multi-tenancy forces you to think about data isolation at the DB and API level
- Purchase orders have a lifecycle (draft → submitted → approved → received → closed) — this forces real service-layer logic
- Inventory math (stock levels, reorder points, quantity reserved vs. available) is business logic that must NOT live in the API layer
- Relationships are complex: products → suppliers (many-to-many), purchase orders → line items → products, warehouses → stock levels

#### Build It In These Increments

**Week 9–10: Database & API Design First**

Design before you build. Produce these artifacts:
- Full ERD (Entity-Relationship Diagram) — use dbdiagram.io or similar
- OpenAPI/Swagger spec for your entire API (write the spec BEFORE writing code)
- Decision doc: how will you handle multi-tenancy? (schema-per-tenant, row-level with `organizationId`, or separate databases?)
- Design your pagination strategy (cursor-based vs. offset), filtering approach (query params), and sorting

Implement the database schema with Prisma/Drizzle migrations.

**Week 11–12: Robust API Implementation**

Build the API with these specific challenges:
- **Pagination:** Implement cursor-based pagination for product listings
- **Filtering:** `GET /api/products?category=electronics&minStock=10&supplier=acme&sort=name:asc`
- **Bulk operations:** `POST /api/purchase-orders/:id/receive` that updates multiple stock levels in a single transaction
- **Consistent error format:**
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid purchase order",
    "details": [
      { "field": "lineItems[0].quantity", "message": "Must be positive integer" }
    ]
  }
}
```

**Week 13–14: Error Handling & Validation Architecture**

Implement a layered validation strategy:
- **Layer 1 — Zod schemas** at API boundary (shape and type validation)
- **Layer 2 — Domain validation** in service/entity layer (business rules: "cannot order from inactive supplier", "reorder quantity must exceed minimum order amount")
- **Layer 3 — Database constraints** as the final safety net (unique indexes, foreign keys, check constraints)

Implement the Result pattern for service methods:
```typescript
type Result<T, E = Error> = { success: true; data: T } | { success: false; error: E };

// Service methods return Results, not throw exceptions
class PurchaseOrderService {
  async submitOrder(orderId: string): Promise<Result<PurchaseOrder, OrderError>> {
    // validation, business rules, state transitions
  }
}
```

**Week 15–16: Repository Pattern Deep Dive**

- Implement the repository pattern with explicit interfaces
- Build an in-memory repository implementation for testing (same interface, stores data in a Map)
- Write domain service tests using the in-memory repository — they should be fast and need no database
- Then write integration tests using the real Prisma repository against a test DB
- **Key insight to internalize:** Your service layer tests pass with BOTH repository implementations. This proves your abstraction is correct.

---

### Reinforcement Project 2A: **Appointment Scheduling System**

A booking platform where service providers (doctors, barbers, consultants) define availability slots and clients book, reschedule, and cancel appointments.

#### What This Reinforces
- **Complex validation that spans multiple layers:** "Is this slot available?" requires checking the provider's schedule, existing bookings, buffer times between appointments, and the provider's max daily appointments — all in one service call. This is validation logic that cannot live in a Zod schema alone.
- **API design with temporal resources:** Designing endpoints for time-based resources forces hard REST decisions: How do you represent availability? `GET /providers/:id/availability?date=2024-03-15` returning time slots? How do you handle timezone-aware booking across time zones?
- **Database design for time ranges:** Storing and querying time slots efficiently (overlapping range queries, gap detection) is a real database design challenge. You'll learn about range types, exclusion constraints, and index strategies for temporal data.

#### Architecture Focus
- **API design challenge:** Design a clean API for: viewing available slots, booking an appointment, rescheduling (must check new slot availability AND release old slot atomically), cancellation with policy enforcement (can't cancel < 24 hours before)
- **Service layer validation chain:**
  ```
  BookingService.book(providerId, clientId, timeSlot):
    1. Validate provider exists and is active
    2. Validate timeSlot is within provider's working hours
    3. Validate no overlapping booking exists (DB-level check)
    4. Validate client hasn't exceeded booking limit
    5. Validate minimum notice period met
    → Return Result<Booking, BookingError>
  ```
- **Database:** Use a database transaction with a row-level lock or unique constraint to prevent double-booking the same slot (race condition). Test this by writing a concurrent booking test.
- **Error responses:** Each validation failure returns a specific, helpful error — not a generic 400

#### Key Checkpoint
Write an integration test that simulates two users trying to book the same slot simultaneously. Only one should succeed. The other should get a clear `SLOT_UNAVAILABLE` error, not a database constraint violation.

---

### Reinforcement Project 2B: **Survey / Form Builder**

Users create surveys with different question types (text, multiple choice, rating scale, date, file upload), share them via link, and view response analytics.

#### What This Reinforces
- **Polymorphic data modeling:** Different question types have different structures (a rating question has min/max, a multiple choice question has options, a text question has max length). How do you model this in your database? Single table with nullable columns? Separate tables? JSON column? Each approach teaches different tradeoffs.
- **Complex nested API responses:** A survey response contains the survey structure plus all answers, each answer type matching its question type. Designing this response shape cleanly is a real API design exercise.
- **Repository pattern under stress:** Your `SurveyRepository` needs to hydrate complex nested objects (survey → sections → questions → options). This forces you to think about eager vs. lazy loading, and how to keep repository methods clean when the data shape is complex.

#### Architecture Focus
- **Data modeling decision:** Model question types using a discriminated union in TypeScript and decide on a database strategy:
  ```typescript
  type Question =
    | { type: 'text'; maxLength: number }
    | { type: 'multipleChoice'; options: string[]; allowMultiple: boolean }
    | { type: 'rating'; min: number; max: number; labels?: { low: string; high: string } }
    | { type: 'date'; minDate?: Date; maxDate?: Date }
  ```
- **Validation per question type:** When submitting a response, each answer must be validated against its question's constraints. Build a `ResponseValidator` that dispatches to type-specific validators.
- **API for nested creation:** `POST /api/surveys` with a body containing the full survey structure (sections, questions, options). Validate the entire nested payload with Zod, including per-question-type validation.
- **Aggregation queries:** Build analytics endpoints that compute response statistics per question (average rating, choice distribution, response rate). Keep this logic in the service layer, not in raw SQL.

#### Key Checkpoint
Add a new question type (e.g., "matrix/grid") by adding one new branch to the discriminated union, one new Zod schema, and one new validator. If you need to modify more than these three places, your extension points aren't clean.

---

### Reinforcement Project 2C: **URL Shortener with Analytics**

Users create short URLs, set optional expiration dates and click limits, and view analytics (click count, referrer, geographic distribution, time series).

#### What This Reinforces
- **Read vs. write path separation:** Creating a short URL is a write (infrequent, can be slow). Redirecting a short URL is a read (extremely frequent, must be fast). This naturally forces you to think about different optimization strategies per path.
- **Database indexing in practice:** The redirect lookup (`SELECT * FROM urls WHERE short_code = ?`) will be your hottest query. Understanding indexes, query plans, and what makes a lookup fast is the lesson here.
- **Service pattern for different use cases:** The "create URL" flow needs validation, uniqueness checking, and optional custom slug handling. The "redirect" flow needs to be as fast as possible — look up and redirect, then log the click asynchronously. Two very different service methods with different priorities.

#### Architecture Focus
- **Write path:** `POST /api/urls` → validate URL → generate or validate custom slug → check uniqueness → store → return short URL. Implement the Result pattern for all failure cases (invalid URL, slug taken, rate limited).
- **Read path:** `GET /:code` → look up in DB (or cache) → 301/302 redirect. Log the click event without slowing down the redirect (write to a buffer/queue, not synchronously to the analytics table).
- **Analytics API:** `GET /api/urls/:code/analytics?from=X&to=Y&granularity=day` → return time series click data. This exercises your API design for query parameters, date range filtering, and aggregation.
- **Database design:** Separate tables for `urls` and `clicks`. The `clicks` table will grow fast — think about indexing for time-range queries and partitioning strategies.
- **Validation layers:** URL format validation (Zod), business validation (is custom slug available? has URL expired? is click limit reached?), and database constraints (unique index on slug).

#### Key Checkpoint
Your redirect endpoint should work correctly whether analytics logging succeeds or fails. Test this by mocking the analytics repository to throw an error — the redirect should still work. This proves your read path isn't coupled to your analytics write path.

---

### Reinforcement Project 2D: **Job Board Platform**

Employers post job listings, job seekers browse/search/filter jobs, and apply with their profile. Employers review applications and update statuses.

#### What This Reinforces
- **Rich search and filtering API:** `GET /api/jobs?q=react&location=remote&salary_min=80000&type=full-time&posted_after=2024-01-01&sort=relevance` — designing a clean, composable filtering API with proper query parameter parsing and validation.
- **State machine in the service layer:** Applications go through: submitted → screening → interview → offer → accepted/rejected. Each transition has rules (can't go from submitted to offer, only the employer can advance, the applicant can withdraw at any point). Model this as an explicit state machine in the service layer.
- **Complex multi-entity operations:** "Apply to job" touches multiple entities: create Application, associate with Job and Applicant, validate applicant hasn't already applied, check job is still open, potentially notify employer. This is a service method that orchestrates across repositories.

#### Architecture Focus
- **Search API design:** Build a query builder pattern in the repository layer that translates API query params into database queries. Handle sorting by relevance (text match quality), date, and salary. Return total count alongside results for pagination.
- **Application state machine:**
  ```typescript
  const validTransitions: Record<ApplicationStatus, ApplicationStatus[]> = {
    submitted: ['screening', 'withdrawn', 'rejected'],
    screening: ['interview', 'withdrawn', 'rejected'],
    interview: ['offer', 'withdrawn', 'rejected'],
    offer: ['accepted', 'rejected', 'withdrawn'],
    accepted: [],
    rejected: [],
    withdrawn: [],
  };
  ```
  Enforce this in the service layer. Reject invalid transitions with a specific error.
- **Error handling at every layer:**
  - Zod: query param shapes, request body structure
  - Service: business rules (job closed, already applied, invalid transition)
  - Database: unique constraint on (applicant_id, job_id) prevents duplicate applications
- **Repository composition:** `ApplicationService` needs both `IApplicationRepository` and `IJobRepository`. Constructor injection makes dependencies explicit. Write tests with in-memory implementations of both.

#### Key Checkpoint
Write a test that tries every possible state transition and verifies that only valid ones succeed. This is a great exercise in exhaustive testing of business rules.

---

### Mini-Exercises

#### Exercise 2.1: API Review

Pick 3 well-known public APIs (Stripe, GitHub, Twilio) and write a 1-page analysis of each:
- How do they handle pagination?
- What does their error format look like?
- How do they version?
- What patterns would you steal for your own APIs?

#### Exercise 2.2: Migration Gauntlet

Starting from your inventory system, practice these database changes via migrations (not by resetting):
- Add a `tags` many-to-many relationship to products
- Rename a column without data loss
- Split one table into two (e.g., separate `address` from `supplier`)
- Add a non-nullable column to a table that already has data
- Practice rolling back each migration

#### Exercise 2.3: N+1 Query Detective

Intentionally write code that has N+1 query problems (e.g., loop through orders and load products one by one). Then fix them using eager loading / joins. Add logging that shows the query count for each API request.

#### Exercise 2.4: "8 Endpoints Max" API Constraint

Build the URL shortener (Project 2C) with a hard constraint: **maximum 8 API endpoints total**. This forces you to prioritize ruthlessly. You can't have separate endpoints for every CRUD operation on every resource. What are the 8 operations that actually matter for a working product?

Write your endpoint list BEFORE coding. When you inevitably want a 9th endpoint, you must either cut an existing one or justify why 8 was wrong. Document the tradeoff in your decision log.

**What this trains:** API design in the real world isn't "model every resource as REST endpoints." It's "what does the client actually need?" This constraint forces product thinking into your API design.

#### Exercise 2.5: "No ORM" Build

Build the appointment scheduler (Project 2A) using **raw SQL only** — no Prisma, no Drizzle, no query builder. Use `pg` (node-postgres) directly with parameterized queries.

- Write your own migration files (plain SQL `CREATE TABLE` statements, run with a simple script)
- Write repository methods that execute raw SQL and map results to domain types manually
- Handle transactions with explicit `BEGIN` / `COMMIT` / `ROLLBACK`

After building it, write a retrospective: What was painful? What did you miss most from the ORM? What did you understand better by doing it manually? Which parts of the ORM do you now appreciate, and which do you realize you were using as a crutch?

**What this trains:** ORMs hide a lot. If you can't write the SQL yourself, you don't truly understand your data layer. After this exercise, you'll use your ORM more effectively because you know what it's doing under the hood — and you'll know when to drop down to raw SQL because the ORM is fighting you.

#### Exercise 2.6: "Ship the Ugly Version First"

For the job board (Project 2D), build the first version with **intentionally zero abstractions**: no service layer, no repository pattern, no Result types. Put everything directly in the API route handlers — validation, database queries, response formatting, all in one function per route.

Get it fully working. Then live with it for a day. Come back and read the code. Now you feel the actual pain:
- "I can't test this business rule without starting the server"
- "I'm duplicating this authorization check in 4 route handlers"
- "Changing the database query format means editing 12 files"

Now refactor — but ONLY the parts that actually hurt. Leave the parts that are fine as they are. Write down which patterns you introduced and which "best practices" you intentionally skipped because the code was simple enough without them.

**What this trains:** You can't know what "good" architecture feels like until you've felt what "no" architecture feels like. This builds the instinct for when a pattern pays for itself vs. when it's overhead.

---

## Phase 3: Real-World Architecture (Weeks 17–24)

### Concepts Covered
- Authentication & Authorization Architecture
- Frontend State Management
- Testing Architecture
- Modular Monolith
- Event-Driven Patterns in CRUD

---

### Primary Project: **Project Management & Collaboration Platform**

A team workspace app (think: simplified Linear or Basecamp). Teams with members, projects with issues, comments, file attachments, activity feeds, and notifications.

#### Why This Domain
- Auth is central: team owners, admins, members, guests — all with different permissions
- Rich frontend state: real-time-ish updates, optimistic UI for comments, complex filtering/sorting of issues
- Natural module boundaries: teams/users module, projects/issues module, notifications module, activity/audit module
- Cross-module communication: "when an issue is assigned, notify the assignee" — a domain event

#### Build It In These Increments

**Week 17–18: Auth System**

Build authentication and authorization from the ground up (use a library like NextAuth/Lucia for session management, but implement the authorization layer yourself):

- **Authentication:** Email/password with sessions (not just JWTs — understand the tradeoffs)
- **RBAC:** Define roles (Owner, Admin, Member, Guest) with explicit permission sets
- **Permission checking architecture:**
```typescript
// Define permissions as granular operations
type Permission = 'project:create' | 'issue:edit' | 'issue:delete' | 'member:invite' | ...

// Map roles to permissions
const rolePermissions: Record<Role, Permission[]> = { ... }

// Middleware that checks permissions, not roles
function requirePermission(permission: Permission) { ... }
```
- **Row-level authorization:** A user can only see issues in projects they have access to. Implement this at the repository layer, not by filtering in the UI.
- Write tests that verify: "a Member cannot delete a project", "a Guest can view but not edit issues", etc.

**Week 19–20: Modular Backend with Domain Events**

Structure the backend as a modular monolith:

```
src/
  modules/
    teams/
      team.entity.ts
      team.service.ts
      team.repository.ts
      team.routes.ts
      team.events.ts
    projects/
      ...
    notifications/
      ...
    activity/
      ...
  shared/
    event-bus.ts
    auth/
    database/
```

- Each module has its own entities, services, repositories, and routes
- Modules communicate via a simple event bus (in-process, synchronous is fine to start):
```typescript
// In projects module
eventBus.emit('issue.assigned', { issueId, assigneeId, assignedBy });

// In notifications module (subscribes to events from other modules)
eventBus.on('issue.assigned', async (event) => {
  await notificationService.createNotification(event.assigneeId, ...);
});
```
- **Rule:** Modules never import from each other's internals. They only communicate through events and shared interfaces.

**Week 21–22: Frontend Architecture**

Build the React frontend with a focus on state management architecture:

- **Server state:** Use TanStack Query for all API data. Practice:
  - Optimistic updates for issue status changes
  - Cache invalidation when an issue is updated
  - Prefetching for issue detail pages
  - Infinite scroll for issue lists
- **Client state:** Use React context or Zustand only for true client state (sidebar open/closed, current filter settings, theme)
- **Feature-based folder structure:**
```
features/
  issues/
    components/
    hooks/
      useIssues.ts        (TanStack Query wrapper)
      useCreateIssue.ts   (mutation with optimistic update)
    api/
      issues.api.ts       (API call functions)
    types/
      issue.types.ts
  projects/
    ...
```
- **Key constraint:** No `fetch` or `axios` calls inside components. All API calls go through dedicated hook abstractions.

**Week 23–24: Testing Architecture**

Build a comprehensive test suite with clear boundaries:

- **Unit tests (fast, no I/O):**
  - Domain entities and value objects
  - Service layer logic (using in-memory repositories)
  - Pure utility functions
  - React component rendering (Testing Library, mocked hooks)
- **Integration tests (real I/O, slower):**
  - Repository layer against a test database
  - API routes end-to-end (HTTP request → database → response)
  - Auth middleware with real session handling
- **E2E tests (Playwright, slowest):**
  - Critical user flows only: sign up → create team → create project → create issue → assign issue → verify notification
  - Auth flows: login, logout, permission denied scenarios
- **Write a test plan document** that explains your testing strategy: what gets tested at which layer and why.

---

### Reinforcement Project 3A: **Document Sharing & Collaboration Platform**

A system where users create documents, organize them in folders, share them with specific users or teams, and control who can view, comment, or edit.

#### What This Reinforces
- **Attribute-Based Access Control (ABAC):** This project goes beyond simple RBAC. Permissions depend on: who created the document, who it's shared with, what access level they were granted, whether it's in a shared folder (inherited permissions), and whether a share link is active. You can't solve this with roles alone — you need attribute-based policy evaluation.
- **Permission inheritance and resolution:** A document in a shared folder inherits the folder's permissions, but can also have direct shares that override. Resolving "can user X do action Y on document Z?" requires walking up the folder tree and merging permission grants. This is the hardest auth problem in enterprise apps.
- **Frontend state for collaborative UX:** Sharing dialogs, permission pickers, real-time "who has access" panels — the frontend needs to manage complex state around permissions that changes based on user actions.

#### Architecture Focus
- **Authorization service (not middleware):**
  ```typescript
  class AuthorizationService {
    async canAccess(userId: string, resourceId: string, action: Action): Promise<boolean> {
      // 1. Check direct resource permissions
      // 2. Check inherited folder permissions (walk up tree)
      // 3. Check if share link grants access
      // 4. Check team memberships
      // Return true only if at least one grant allows and no deny overrides
    }
  }
  ```
- **Permission caching challenge:** Evaluating permissions by walking the folder tree on every request is slow. Build a denormalized permission cache (a table or Redis set of `userId:resourceId:action` tuples) that gets invalidated when shares change. This is a preview of Phase 4 caching concepts.
- **Testing the permission model exhaustively:** Create a test matrix of scenarios: direct share, inherited from parent folder, inherited from grandparent, team share, share link, permission revoked, conflicting grants. Test every combination.
- **Frontend:** Build a sharing dialog component that shows current permissions, allows adding/removing users, changing access levels, and generating share links. Use TanStack Query to keep the permission state in sync with the server.

#### Key Checkpoint
Write a test: User A creates a folder and shares it with User B as "editor". User A creates a document inside that folder. User B should automatically have edit access to the document WITHOUT any direct share on the document. Then User A revokes the folder share. User B should lose access to the document. If your permission system handles this correctly, you've mastered hierarchical authorization.

---

### Reinforcement Project 3B: **Learning Management System (LMS)**

An education platform where instructors create courses with modules and lessons, students enroll, track progress, submit assignments, and receive grades.

#### What This Reinforces
- **Complex RBAC with context-dependent permissions:** An instructor can edit their OWN courses but not others'. A student can view courses they're enrolled in. A teaching assistant can grade assignments for courses they're assigned to. Permissions depend on the relationship between the user and the specific resource.
- **Domain events driving cross-module side effects:** When a student completes a lesson → update progress percentage → check if module is complete → check if course is complete → issue certificate. When an instructor publishes a course → notify enrolled students. These chains of events belong in an event-driven architecture, not in a single function.
- **Testing real user flows end-to-end:** The critical path (enroll → progress through lessons → submit assignment → receive grade → complete course) crosses multiple modules and involves multiple roles. Testing this comprehensively exercises your testing architecture skills.

#### Architecture Focus
- **Modular structure:**
  ```
  modules/
    courses/       (course CRUD, module/lesson management)
    enrollment/    (enrollment, progress tracking)
    assignments/   (submission, grading)
    certificates/  (generation, verification)
    notifications/ (email, in-app)
  ```
- **Context-dependent authorization:**
  ```typescript
  // Not just "can this user grade?" but "can this user grade THIS assignment?"
  class AssignmentAuthPolicy {
    canGrade(userId: string, assignmentId: string): Promise<boolean> {
      // Is user the course instructor OR an assigned TA for this course?
    }
  }
  ```
- **Event chain across modules:**
  ```
  student.completes.lesson
    → enrollment module updates progress (30% → 40%)
    → if module complete → enrollment module emits module.completed
      → if all modules complete → enrollment module emits course.completed
        → certificates module generates certificate
        → notifications module sends congratulations email
  ```
- **Frontend state management:** Student dashboard showing progress across multiple courses, with real-time progress bar updates after completing a lesson (optimistic update via TanStack Query mutation).

#### Key Checkpoint
Test the complete event chain: have a student complete the final lesson of a course and verify that a certificate record is created and a notification is queued — without the courses module ever directly importing from the certificates or notifications module. Events are the only coupling.

---

### Reinforcement Project 3C: **Customer Support Ticket System**

A helpdesk where customers submit tickets, support agents are assigned tickets based on category/skill, agents respond with internal notes and public replies, and managers view metrics and SLA compliance.

#### What This Reinforces
- **Event-driven workflow orchestration:** Ticket lifecycle generates many events: created → auto-assigned → agent replied → customer responded → escalated → resolved → satisfaction survey sent. Each event triggers side effects in other modules (notifications, SLA tracking, metrics).
- **Modular monolith with clear boundaries tested rigorously:** The ticket module, agent/routing module, SLA module, and reporting module each own their data and communicate only through events. Testing each module in isolation (with the event bus) proves your boundaries are real.
- **Frontend state complexity:** An agent dashboard with a ticket queue (real-time updates as new tickets arrive), a conversation thread (optimistic message sending), ticket status changes, and filters/search. This is a state management workout.

#### Architecture Focus
- **Auto-assignment as a domain service:**
  ```typescript
  class TicketRouterService {
    async assignTicket(ticket: Ticket): Promise<Result<Assignment, RoutingError>> {
      // 1. Determine required skills from ticket category
      // 2. Find available agents with matching skills
      // 3. Pick agent with lowest current load (round-robin or load-based)
      // 4. Assign and emit 'ticket.assigned' event
    }
  }
  ```
- **SLA module (event-driven):**
  - Listens for `ticket.created` → starts SLA timer based on priority
  - Listens for `agent.replied` → pauses response-time SLA
  - Listens for `ticket.resolved` → stops resolution-time SLA, records compliance
  - Runs a scheduled check for SLA breaches → emits `sla.breached` → notifications module alerts manager
- **Testing strategy:**
  - Unit: routing algorithm, SLA timer calculations, ticket state machine
  - Integration: ticket creation → auto-assignment → agent reply flow against real DB
  - E2E: customer submits ticket → agent sees it in queue → agent replies → customer sees response
- **Frontend:** Build the agent dashboard with TanStack Query. The ticket list should poll or use server-sent events. Opening a ticket shows the full conversation. Replying uses an optimistic update. Internal notes vs. public replies are distinguished in the UI.

#### Key Checkpoint
Kill the notifications module entirely (delete it or disable its event subscriptions). The ticket system should still work perfectly — tickets get created, assigned, responded to, and resolved. Only the notification side effect is missing. This proves your modules are truly decoupled through events, not direct dependencies.

---

### Reinforcement Project 3D: **Event & Conference Management Platform**

Organizers create events with schedules, tracks, and sessions. Speakers submit talks. Attendees register, build personal schedules, and check in. Organizers manage the whole thing.

#### What This Reinforces
- **Multi-role authorization with overlapping permissions:** A user can be an organizer of Event A, a speaker at Event B, and an attendee at Event C — simultaneously. Permissions are scoped to the event AND the role within that event. This is more complex than global RBAC and forces you to build context-aware authorization.
- **Complex domain modeling with scheduling constraints:** Sessions can't overlap in the same room. A speaker can't be scheduled for two sessions at the same time. An attendee's personal schedule can't have conflicts. These are domain rules that require careful modeling.
- **Testing a complex domain thoroughly:** Schedule conflict detection, capacity enforcement, waitlist management, registration deadlines — each rule needs tests, and the interactions between rules need tests too.

#### Architecture Focus
- **Multi-context authorization:**
  ```typescript
  // Same user, different permissions per event
  class EventAuthPolicy {
    async getRole(userId: string, eventId: string): Promise<EventRole | null> {
      // Check organizers table, speakers table, attendees table
      // A user might have multiple roles in the same event (speaker + attendee)
    }

    async canEditSession(userId: string, sessionId: string): Promise<boolean> {
      // Organizer of this event? → yes
      // Speaker of this specific session? → yes (their own talk only)
      // Anyone else? → no
    }
  }
  ```
- **Scheduling domain service:**
  ```typescript
  class ScheduleService {
    async scheduleSession(session: SessionDraft): Promise<Result<Session, ScheduleError>> {
      // Check room availability for time slot
      // Check speaker availability
      // Check track capacity
      // Check no duplicate session in same track/time
      → ScheduleError = RoomConflict | SpeakerConflict | TrackFull | TimeOutOfBounds
    }
  }
  ```
- **Modular structure:** Events module (CRUD, settings), Schedule module (sessions, rooms, tracks, conflict detection), Registration module (attendees, tickets, waitlist, check-in), Speakers module (proposals, bios, session assignments)
- **Domain events:** `session.scheduled` → notify assigned speaker. `event.published` → notify all registered attendees. `attendee.registered` → if capacity exceeded, add to waitlist. `attendee.cancelled` → promote next person from waitlist.
- **Frontend:** Build a visual schedule grid (rooms as columns, time slots as rows, sessions as blocks). Drag-and-drop scheduling for organizers with conflict highlighting. Personal schedule builder for attendees with conflict warnings.

#### Key Checkpoint
Write a test that attempts to schedule a speaker for two overlapping sessions. It should fail with a `SpeakerConflict` error. Then test that the same speaker CAN be scheduled for two non-overlapping sessions. Then test room conflicts separately. Each constraint should be independently testable and independently enforceable.

---

### Mini-Exercises

#### Exercise 3.1: Permission Matrix

Before writing any auth code, create a spreadsheet/table listing every resource and action, and which roles can do what. Example:

| Action | Owner | Admin | Member | Guest |
|---|---|---|---|---|
| Create Project | Yes | Yes | No | No |
| Edit Issue | Yes | Yes | Own only | No |
| Delete Team | Yes | No | No | No |
| View Activity | Yes | Yes | Yes | Limited |

Then write tests that verify every cell of this matrix.

#### Exercise 3.2: State Categorization Audit

Go through every piece of state in your React app and categorize it:
- **Server state** (data from the API) → must use TanStack Query
- **Client state** (UI-only, ephemeral) → React state or context
- **URL state** (filters, pagination, active tab) → URL search params
- **Form state** (input values, validation) → form library or local state

Write a brief doc explaining each decision.

#### Exercise 3.3: Module Boundary Enforcement

In your modular monolith, write a custom ESLint rule or a simple script that verifies no module imports from another module's internal files. Modules should only import from `shared/` or from explicitly exported module interfaces.

#### Exercise 3.4: "Simplest Auth That Works" Constraint

Before building the full RBAC system for the project management platform, build the **absolute minimum auth** that lets you ship features:

1. Start with just: session cookie + `userId` in the session + a single `isAdmin` boolean. No roles table, no permissions enum, no authorization service. Just `if (!session.isAdmin) return 403`.
2. Build 3 full features with this simplistic auth (create project, create issue, comment on issue).
3. Now write down the specific moment this breaks: "User X should be able to edit their own issues but not others', and `isAdmin` can't express that."
4. ONLY NOW build the next level of auth complexity (roles or permissions), and only enough to solve the specific problem you identified.

Repeat: hit a real limitation → add the minimum complexity to solve it → stop.

**What this trains:** Auth systems are the #1 most over-engineered part of enterprise apps. Developers jump straight to ABAC policy engines when a boolean flag would have worked for 6 months. This exercise trains the habit of starting simple and evolving under real pressure.

#### Exercise 3.5: "Surprise Feature Under Deadline"

When you're 60% through the primary project (the project management platform), introduce this surprise requirement: **users need to be able to @mention other team members in comments, and mentioned users get a notification.**

Time-box: you have **6 hours** to design and implement this, on top of the existing codebase. You must ship it — working, tested at least minimally — within the time-box.

After the 6 hours, write a retrospective:
1. What was your first instinct for how to implement it? How long would that have taken?
2. What did you actually build? Where did you cut corners?
3. Which corners are acceptable tech debt, and which would you fix immediately if given 2 more hours?
4. Did your existing architecture (modular monolith, event bus) help or hinder shipping fast? Be honest.

**What this trains:** Real enterprise dev is constant interruption by new requirements. The ability to look at a new feature, identify the fastest path to "working" within an existing codebase, and distinguish acceptable shortcuts from dangerous ones — this is what separates productive senior devs from slow ones.

#### Exercise 3.6: "Kill Your Darlings" Refactor

After finishing the testing architecture work (Week 23–24), do this:

1. Find the most architecturally complex part of your codebase — the part you're proudest of. Maybe it's the event bus, or the permission system, or the modular folder structure.
2. Time yourself: how long does it take a fresh reader (or you, pretending to be fresh) to understand what it does by reading the code?
3. Now rewrite it in the simplest possible way — inline the abstractions, collapse the layers, remove the indirection. Even if it means duplicating some code.
4. Compare: how much harder is the simple version to **actually work with** (add a feature, fix a bug, write a test)? Not how much less elegant — how much less *productive*?

Sometimes you'll revert to the complex version with renewed confidence it was justified. Sometimes you'll keep the simple version and realize the architecture was serving your ego, not the codebase. Both outcomes are the point.

---

## Phase 4: Scale & System Design (Weeks 25–32)

### Concepts Covered
- System Design Fundamentals
- Caching Strategies
- Background Jobs & Queues
- Observability & Logging
- CI/CD & Deployment
- Performance Optimization

---

### Primary Project: **E-Commerce Platform**

A marketplace where sellers list products and buyers browse, search, add to cart, and checkout. This is the classic system design domain because it naturally introduces every scaling concern.

#### Why This Domain
- Search, filtering, and sorting at scale force you to think about indexing and caching
- Cart and checkout have complex state and require idempotency
- Order processing is naturally asynchronous (payment → fulfillment → shipping)
- Product images need CDN/storage considerations
- Activity spikes (flash sales) force caching and queue thinking

#### Build It In These Increments

**Week 25–26: Core Platform with Caching**

Build the basic marketplace (product listings, search, cart, checkout) and then layer in caching:

- **HTTP caching:** Set proper `Cache-Control` headers on product listing pages and static assets
- **Application-level caching with Redis:**
  - Cache product catalog queries (invalidate on product update)
  - Cache user cart in Redis (fast reads, survives server restarts)
  - Implement stale-while-revalidate for product listings
- **Cache invalidation strategies:**
  - Write-through for cart operations
  - Event-based invalidation for product updates
  - TTL-based for search results
- **Measure the impact:** Add timing logs before and after caching. How much faster are cached responses?

**Week 27–28: Background Jobs & Async Processing**

Implement a job queue system (BullMQ + Redis):

- **Order processing pipeline:**
  1. User clicks "Place Order" → API returns 202 Accepted immediately
  2. Job queued: validate inventory → reserve stock → process payment → confirm order
  3. If payment fails → release stock → notify user
  4. On success → send confirmation email → update inventory → queue fulfillment
- **Other background jobs:**
  - Image processing/resizing on product upload
  - Daily report generation (sales summaries)
  - Stale cart cleanup (carts abandoned > 24 hours)
- **Job reliability:**
  - Implement retry logic with exponential backoff
  - Dead letter queue for permanently failed jobs
  - Idempotent job handlers (same job can safely run twice)

**Week 29–30: Observability**

Instrument your application so you can understand what's happening in production:

- **Structured logging:**
  - Every log entry is JSON with: timestamp, level, message, requestId, userId, module
  - Request-scoped logging: every log in a request shares a `correlationId`
  - Log at boundaries: API entry, service calls, database queries, external calls
  ```typescript
  logger.info({ correlationId, userId, action: 'order.placed', orderId, total });
  ```
- **Health checks:** `GET /health` endpoint that checks database, Redis, and job queue connectivity
- **Metrics (even simple ones):**
  - Request count and duration per endpoint
  - Queue depth and processing time
  - Cache hit/miss ratio
  - Error rate by type
- **Distributed tracing:** Use OpenTelemetry to trace a request through API → service → repository → database, including time spent in each layer

**Week 31–32: CI/CD & Deployment**

Make this app production-ready:

- **Dockerize:** Multi-stage Dockerfile for the Node.js app, docker-compose for local dev (app + PostgreSQL + Redis)
- **CI pipeline (GitHub Actions):**
  1. Lint & type-check
  2. Unit tests
  3. Integration tests (spin up test database in CI)
  4. Build Docker image
  5. E2E tests against the built image
- **Database migrations in CI:** Ensure migrations run automatically before deployment
- **Environment management:** Separate configs for development, staging, production using environment variables (never hardcode)
- **Simple deployment:** Deploy to Railway, Fly.io, or a VPS with a deploy script
- **Feature flags:** Implement a simple feature flag system (even just a DB table with flag names and boolean values) — use it to dark-launch a new checkout flow

---

### Reinforcement Project 4A: **Social Media Feed Aggregator**

A platform that pulls content from multiple sources (RSS feeds, mock APIs simulating Twitter/Reddit/HackerNews), normalizes it, and presents users with a personalized, ranked feed they can filter, bookmark, and share.

#### What This Reinforces
- **Fan-out on write vs. fan-out on read:** When a new item arrives, do you immediately push it into every follower's feed (write-heavy, read-fast) or compute each user's feed on demand (write-light, read-heavy)? Implementing both approaches and measuring the tradeoff is the core system design lesson.
- **Background job orchestration at scale:** Polling dozens of external sources on a schedule, parsing different formats, deduplicating content, scoring/ranking items, and pruning old entries — all as background jobs with retry logic and failure isolation.
- **Caching a computed resource:** A user's feed is expensive to compute (fetch sources, filter by preferences, rank, paginate). Caching it with smart invalidation (new content arrives, user changes preferences) is a real caching challenge.

#### Architecture Focus
- **Source polling as background jobs:**
  - Each source gets a recurring BullMQ job on a per-source schedule (RSS every 15 min, high-priority sources every 5 min)
  - Jobs are idempotent: polling the same source twice doesn't create duplicate items (dedup by source + external ID)
  - Failed polls retry with backoff; consecutive failures disable the source and alert the user
  - Each poll emits `source.items.fetched` events
- **Feed computation service:**
  ```typescript
  class FeedService {
    async getFeed(userId: string, cursor?: string): Promise<PaginatedFeed> {
      // 1. Check Redis cache for pre-computed feed
      // 2. If miss: fetch user's subscribed sources, query recent items,
      //    apply ranking algorithm, cache result, return page
      // 3. If hit: return cached page
    }
  }
  ```
- **Cache invalidation strategy:** When new items arrive for a source, invalidate cached feeds for all users subscribed to that source. Use Redis sets to track `source → subscriber` mappings.
- **Observability:** Log every poll with: source ID, items fetched, duration, success/failure. Build a dashboard showing: poll success rate per source, average feed computation time, cache hit ratio.
- **Docker setup:** App + PostgreSQL + Redis + BullMQ dashboard (Bull Board), all in docker-compose.

#### Key Checkpoint
Add a new source type (e.g., Atom feed alongside RSS) by implementing only a new `AtomParser` class. The polling infrastructure, deduplication, feed computation, and caching should all work unchanged. This proves your architecture is extensible at the right point.

---

### Reinforcement Project 4B: **File Processing Pipeline**

A platform where users upload files (CSV data imports, images, documents), which are processed asynchronously through a multi-stage pipeline (validate → transform → store → notify), with real-time progress updates.

#### What This Reinforces
- **Multi-stage async pipeline design:** A single upload triggers a chain of jobs: virus scan → format validation → transformation (resize image, parse CSV, extract text from PDF) → store processed result → generate thumbnail/preview → update database record → notify user. Each stage can fail independently and must be retryable.
- **Idempotency and exactly-once semantics:** If a job retries mid-pipeline (e.g., the image was resized but the DB update failed), it must not re-process the image. Building idempotent pipeline stages is a critical distributed systems skill.
- **Observability of async workflows:** When a user asks "why is my upload stuck?", you need to trace exactly where in the pipeline it is, how long each stage took, and where it failed. This is where structured logging and tracing pay off.

#### Architecture Focus
- **Pipeline as chained jobs:**
  ```typescript
  // Upload triggers the first job; each job triggers the next
  queue.add('validate-file', { fileId, uploadPath });

  // In the validate handler:
  processor.on('validate-file', async (job) => {
    const result = await fileValidator.validate(job.data.uploadPath);
    if (!result.valid) {
      await fileService.markFailed(job.data.fileId, result.errors);
      return; // Pipeline stops here
    }
    await queue.add('transform-file', { fileId: job.data.fileId });
  });

  // Each stage follows the same pattern
  ```
- **Progress tracking:** Each pipeline stage updates a `file_processing` table with: current stage, percent complete, started_at, and error (if any). The frontend polls this endpoint (or uses SSE) to show a real-time progress bar.
- **Dead letter queue and manual retry:** Failed jobs go to a DLQ. Build an admin API that lists failed jobs and allows manual retry.
- **Object storage:** Use local filesystem or MinIO (S3-compatible) in Docker for file storage. Separate raw uploads from processed results. Generate signed URLs for secure download.
- **CI/CD focus:** Build a GitHub Actions pipeline that runs the full test suite including integration tests that exercise the job pipeline end-to-end (upload → process → verify result). Use Docker in CI to spin up Redis and PostgreSQL.

#### Key Checkpoint
Kill the worker process mid-pipeline (while a file is being processed). Restart it. The incomplete job should be picked up again by BullMQ and resume/retry from the failed stage — not from the beginning. The file should eventually be processed successfully. This proves your pipeline handles crashes gracefully.

---

### Reinforcement Project 4C: **Real-Time Notification & Messaging Hub**

A centralized notification system that receives events from multiple sources (simulated microservices), routes them to the right users through multiple channels (in-app, email, webhook), and lets users manage preferences.

#### What This Reinforces
- **Message routing and delivery guarantees:** A notification must be delivered at-least-once across all the user's preferred channels. If email delivery fails, retry. If in-app delivery succeeds but email fails, don't re-deliver in-app. This is a distributed systems problem even within a monolith.
- **Performance at the read path:** Users hitting the "notifications" bell icon is a frequent, latency-sensitive read. The in-app notification list must be fast — this forces caching (unread count in Redis), efficient database queries (indexed by userId + read status), and pagination.
- **Observability of a fan-out system:** One event can generate notifications for hundreds of users across multiple channels. Tracing a single event through the entire fan-out (how many users were notified, which channels succeeded/failed, total time) is a real observability challenge.

#### Architecture Focus
- **Event ingestion API:** `POST /api/events` accepts events from any source:
  ```typescript
  {
    type: 'order.shipped',
    targetUsers: ['user-1', 'user-2'],
    data: { orderId: '...', trackingNumber: '...' },
    channels: ['in-app', 'email']  // optional, defaults to user preferences
  }
  ```
- **Preference-aware routing:**
  ```typescript
  class NotificationRouter {
    async route(event: IncomingEvent): Promise<void> {
      for (const userId of event.targetUsers) {
        const prefs = await preferenceService.getChannels(userId, event.type);
        for (const channel of prefs) {
          await queue.add(`deliver-${channel}`, { userId, event, channel });
        }
      }
    }
  }
  ```
- **Channel-specific delivery workers:** In-app worker writes to a notifications table. Email worker calls an email service (mocked). Webhook worker POSTs to a configured URL with retry and circuit breaker.
- **Performance optimizations:**
  - Unread notification count cached in Redis (incremented on new notification, decremented on read)
  - Notification list uses cursor-based pagination with a composite index on (userId, createdAt)
  - Batch insert for fan-out to many users
- **Observability:** Every notification gets a `deliveryId` traced through the entire pipeline. Build a `GET /api/admin/deliveries/:eventId` endpoint that shows: total users targeted, per-channel delivery status, failures with reasons, retry count.

#### Key Checkpoint
Send an event targeting 100 users. Verify via your observability endpoint that all 100 received in-app notifications, all who had email enabled received emails, and the total processing time. Then intentionally make the email service fail for 10 users — verify they get retried and the failure is visible in the delivery report.

---

### Reinforcement Project 4D: **API Gateway & Rate Limiter**

A reverse proxy / API gateway that sits in front of multiple backend services (mock them), handles rate limiting, request routing, authentication verification, request/response logging, and circuit breaking.

#### What This Reinforces
- **System design thinking at the infrastructure level:** This project IS the infrastructure. You're building the thing that sits between clients and services — understanding this deeply changes how you think about every API you build in the future.
- **Rate limiting algorithms and their tradeoffs:** Implement at least two: token bucket (smooth, bursty) and sliding window (strict, predictable). Understand why you'd choose one over the other. Store state in Redis for distributed rate limiting.
- **Circuit breaker pattern:** If a downstream service starts failing, stop sending it requests (open the circuit). Periodically test if it's recovered (half-open). Automatically resume when healthy (closed). This is a core resilience pattern.

#### Architecture Focus
- **Request routing:**
  ```typescript
  // Route configuration (not hardcoded — loaded from config/DB)
  const routes = [
    { path: '/api/users/**', target: 'http://users-service:3001' },
    { path: '/api/orders/**', target: 'http://orders-service:3002' },
    { path: '/api/products/**', target: 'http://products-service:3003' },
  ];
  ```
  Match incoming requests against routes and proxy to the target. Handle path rewriting, header forwarding, and timeout.
- **Rate limiting middleware:**
  ```typescript
  class RateLimiter {
    // Token bucket: sustained rate with burst allowance
    async checkTokenBucket(clientId: string, config: BucketConfig): Promise<RateResult>

    // Sliding window: strict request count per time window
    async checkSlidingWindow(clientId: string, config: WindowConfig): Promise<RateResult>
  }
  // Return 429 Too Many Requests with Retry-After header when limited
  ```
  All state in Redis. Rate limits configurable per route and per API key tier.
- **Circuit breaker:**
  ```typescript
  class CircuitBreaker {
    state: 'closed' | 'open' | 'half-open';
    failureCount: number;
    lastFailureTime: Date;

    async execute<T>(fn: () => Promise<T>): Promise<T> {
      if (this.state === 'open') {
        if (this.shouldAttemptReset()) this.state = 'half-open';
        else throw new ServiceUnavailableError();
      }
      try {
        const result = await fn();
        this.onSuccess();
        return result;
      } catch (e) {
        this.onFailure();
        throw e;
      }
    }
  }
  ```
- **Observability — this project IS observability:**
  - Log every request: method, path, target service, response status, latency, rate limit remaining
  - Metrics dashboard: requests/sec per service, error rate per service, circuit breaker state, rate limit rejections, p50/p95/p99 latency per route
  - Health endpoint aggregating downstream service health
- **Docker-compose:** Gateway + 3 mock backend services + Redis + Prometheus/Grafana (optional but impressive)

#### Key Checkpoint
1. Load test a route and verify rate limiting kicks in at the configured threshold with correct `429` responses and `Retry-After` headers.
2. Make a downstream service return 500 errors. Verify the circuit breaker opens after the threshold, returns `503` directly (without hitting the broken service), and eventually recovers when the service is fixed.
3. Check your logs/metrics and verify you can answer: "what was the p95 latency for the orders service in the last 5 minutes?"

---

### Mini-Exercises

#### Exercise 4.1: System Design on Paper

Before building the e-commerce app, draw its architecture diagram:
- What components exist? (web server, database, cache, queue, object storage)
- What talks to what? (arrows with protocols — HTTP, SQL, Redis protocol)
- Where are the failure points? What happens if Redis is down? If the queue is down?
- Where would you add a load balancer if you needed to scale?

Do this exercise on paper first for 30 minutes, THEN start coding.

#### Exercise 4.2: Load Testing

Use a tool like `k6` or `autocannon` to load test your product listing endpoint:
- How many requests/second can it handle without caching?
- How many with caching?
- At what load does the database become the bottleneck?
- Write up findings in a brief performance report

#### Exercise 4.3: Incident Simulation

Intentionally break things and see if your observability catches it:
- Kill Redis — does your app degrade gracefully or crash?
- Make the database slow (add a `pg_sleep` to a query) — can you see it in your traces?
- Fill up the job queue — does your monitoring alert you?
- Simulate a failed payment — does the compensation (stock release) work?

#### Exercise 4.4: Cost Estimation

For your e-commerce platform, estimate:
- What would it cost to run on AWS/GCP at 1,000 users? 10,000? 100,000?
- Where does the money go? (compute, database, cache, storage, bandwidth)
- What architectural changes would reduce cost at each tier?

#### Exercise 4.5: "Prove You Need It" — No Premature Infrastructure

For the e-commerce primary project, follow this strict rule: **you are not allowed to add Redis, BullMQ, or any infrastructure beyond the app + PostgreSQL until you can demonstrate a measurable problem.**

1. Build the first version with synchronous everything. Order processing happens in the API request. No caching layer.
2. Load test it. Measure response times. Identify the actual bottleneck (which endpoint? which query? what's the p95 latency?).
3. Write a brief problem statement: "The `/api/orders` endpoint takes 3.2 seconds under 50 concurrent users because payment processing blocks the response."
4. NOW add the queue — but only for the specific problem you measured. Don't add caching "while you're at it." Don't add background jobs for things that aren't slow yet.
5. Measure again. Document the improvement.

Repeat for caching: don't add Redis until you can show which queries are slow and by how much. Add caching for THOSE queries. Measure improvement.

**What this trains:** In real-world teams, "let's add Redis" and "we need a message queue" are often said before anyone has measured anything. The ability to resist premature infrastructure and make decisions based on data is a senior-level superpower. It also builds the habit of profiling before optimizing.

#### Exercise 4.6: "Weekend Hackathon" Full-Stack Sprint

Pick any reinforcement project from Phase 4 (4A–4D) and build it in a single weekend (Saturday + Sunday, ~16 hours total). The constraint: it must be **deployed to a public URL** by Sunday night. Use the simplest possible deployment (Vercel, Railway, Fly.io — wherever you can `git push` and get a URL).

Rules:
- No time spent on perfecting folder structure, linting config, or CI pipelines
- Docker is optional — if the platform handles deployment without it, skip it
- One database, no Redis, no queues — unless you hit a wall and need them
- Tests: write exactly 3 integration tests for the most critical path. No more.
- If a feature is taking too long, cut it and ship without it. Document what you cut.

After Sunday night, write:
1. The URL (proof you shipped)
2. What you're proud of
3. What's embarrassing but works
4. What you would add in the NEXT weekend (not a rewrite — an iteration)
5. How many of the patterns from the "proper" primary project version you actually needed

**What this trains:** The ability to ship something real under pressure. Many devs can architect a system on a whiteboard but freeze when they need to get something live fast. This exercise builds the muscle of *making decisions quickly, accepting imperfection, and iterating* — which is what professional software development actually feels like day-to-day.

---

## Expanded Topics — Filling the Gaps

The primary and reinforcement projects above give you deep practice in layered architecture, SOLID, domain modeling, API design, auth, state management, testing, modularity, caching, queues, and observability. But several important topics from your learning plan only get brushed against or missed entirely. The projects below target those gaps specifically.

**When to do these:** Interleave them with the main phases or tackle them after Phase 4 as a bridge to the capstone. Each is a 1–3 week standalone project.

---

### Gap Project A: **Secure Password Vault** — Security Architecture

A personal secrets manager where users store encrypted credentials, secure notes, and API keys. Entries are encrypted at rest, access is logged, and the entire app is hardened against OWASP top 10 vulnerabilities.

#### Why This Gap Matters
Security gets a single bullet point in most projects ("add auth") but is never the *primary* architectural concern. In enterprise apps, a security failure is the one kind of failure that can end a business. This project makes security the architecture — every decision flows from "how do we keep secrets safe."

#### Topics Covered
- OWASP Top 10 (XSS, CSRF, SQL injection, broken auth, security misconfiguration, etc.)
- Encryption at rest and in transit
- Input sanitization and output encoding
- CSP headers, CORS, secure cookie configuration
- Secrets management and key handling
- Audit logging for security events

#### Architecture Focus

- **Encryption architecture:**
  ```typescript
  // User's master password derives an encryption key (never stored)
  // Each vault entry is encrypted with the user's derived key
  // The server NEVER sees plaintext secrets — encryption/decryption happens client-side

  class CryptoService {
    deriveKey(masterPassword: string, salt: Uint8Array): Promise<CryptoKey>
    encrypt(plaintext: string, key: CryptoKey): Promise<EncryptedPayload>
    decrypt(payload: EncryptedPayload, key: CryptoKey): Promise<string>
  }
  ```
  Understand the difference between this zero-knowledge architecture and server-side encryption. Make a deliberate decision and document why.

- **OWASP hardening — implement and TEST each defense:**
  - **XSS:** Set strict Content-Security-Policy headers. Write a test that injects `<script>alert(1)</script>` into every user input field and verifies it's sanitized or escaped on output. Use DOMPurify for any rendered HTML.
  - **CSRF:** Implement CSRF tokens on every state-changing endpoint. Write a test that sends a POST without the token and verifies it gets rejected.
  - **SQL Injection:** Even with an ORM, write a test that sends `'; DROP TABLE users; --` as a search query and verifies it's parameterized (not concatenated) — check the actual generated SQL.
  - **Broken Auth:** Rate limit login attempts (5 failures → 15 minute lockout). Enforce password complexity. Hash with bcrypt/argon2 (never SHA-256 alone). Session timeout after inactivity.
  - **Security Headers:** `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy`, `Permissions-Policy`. Build middleware that sets all of them and write a test that verifies each one is present.

- **Audit logging for security events:**
  ```typescript
  // Every security-relevant action gets logged to a tamper-evident audit table
  interface AuditEntry {
    timestamp: Date;
    userId: string;
    action: 'login' | 'login_failed' | 'vault_access' | 'vault_entry_created' |
            'vault_entry_deleted' | 'password_changed' | 'session_expired';
    ipAddress: string;
    userAgent: string;
    metadata: Record<string, unknown>;
  }
  ```
  The audit log is append-only — no updates or deletes allowed, even by admins. This is a real compliance requirement in enterprise apps.

- **Secrets management in the app itself:** Database credentials, encryption keys, session secrets — where do they live? Not in `.env` committed to git. Implement a config loader that reads from environment variables with validation (fail fast if a required secret is missing), and document the deployment secrets workflow.

#### Key Checkpoint
Run a security audit against your own app. Use OWASP ZAP (free) or manually test each OWASP top 10 category. Write up a security report with: what you tested, what passed, what you'd improve in a production deployment. The goal isn't a perfect score — it's building the habit of thinking adversarially about your own code.

---

### Gap Project B: **Team Dashboard with Performance Budget** — Performance Optimization

A data-heavy internal dashboard where users view charts, tables, and reports drawn from a large dataset (seed the database with 500K+ rows). The focus is not on features — it's on making everything fast and measuring what "fast" means.

#### Why This Gap Matters
Most learning projects work with tiny datasets. You never feel the pain of a slow N+1 query when you have 10 rows. This project deliberately creates a dataset large enough that naive implementations are visibly slow, forcing you to learn optimization techniques from necessity, not theory.

#### Topics Covered
- N+1 query detection and elimination
- Database query optimization (EXPLAIN ANALYZE, index design, query rewriting)
- Frontend performance (bundle size, code splitting, lazy loading, virtualized lists)
- SSR vs. SSG vs. ISR tradeoffs
- Web Vitals (LCP, FID/INP, CLS) measurement and optimization
- Perceived performance (skeleton screens, optimistic UI, progressive loading)

#### Architecture Focus

- **Database seeding and realistic scale:**
  - Seed script that generates 500K+ records: employees, departments, projects, time entries, expense reports
  - Seed data should have realistic distributions (not uniform random) — some departments are larger, some months have more expenses, certain projects cluster in time

- **Backend query optimization (the core exercise):**
  - Start by writing the naive implementation for each endpoint. Measure query time.
  - For each slow query, run `EXPLAIN ANALYZE` and understand the output
  - **N+1 elimination:** The "list employees with their departments and active projects" endpoint will initially be O(n) queries. Fix it with joins/eager loading. Log before-and-after query counts.
  - **Index design:** The "expenses by department and date range" report will table-scan without proper indexes. Add composite indexes. Measure the improvement.
  - **Query rewriting:** Replace application-level aggregation (fetch all rows, sum in JS) with database-level aggregation (`GROUP BY`, `SUM`, window functions). Compare performance and correctness.
  - **Pagination under load:** Cursor-based pagination with 500K rows. Demonstrate why offset pagination degrades at high page numbers.
  - Create a middleware that logs query count and total query time per API request. Set a budget: no API endpoint should exceed 5 queries or 100ms of DB time.

- **Frontend performance:**
  - **Bundle analysis:** Run `next build` with bundle analyzer. Identify the largest chunks. Code-split heavy libraries (chart library should only load on dashboard pages).
  - **Lazy loading:** Dashboard tabs that contain charts load chart components lazily. The initial page load doesn't include chart library JS.
  - **Virtualized lists:** The employee table (potentially thousands of rows) uses virtual scrolling (`@tanstack/react-virtual`) instead of rendering all DOM nodes.
  - **Skeleton screens:** Every data-loading state shows a skeleton that matches the content layout, not a spinner. Measure CLS before and after.
  - **SSR vs. client-side:** The main dashboard does SSR for the shell + initial data (fast LCP). Charts render client-side after hydration (interactive library). Explain this tradeoff in your decision log.

- **Web Vitals tracking:**
  - Measure LCP, INP, and CLS on every page using `web-vitals` library
  - Set budgets: LCP < 2.5s, INP < 200ms, CLS < 0.1
  - Log violations. Fix the worst offenders.

#### Key Checkpoint
Create a before/after performance report with hard numbers:
- API response times: before optimization vs. after (per endpoint)
- Query count per request: before vs. after
- Frontend bundle size: before code splitting vs. after
- Web Vitals scores: before optimization vs. after
- Include `EXPLAIN ANALYZE` output for your most improved query

If you can show a 10x improvement on at least one endpoint, you've internalized performance optimization.

---

### Gap Project C: **Double-Entry Accounting Ledger** — Database Transactions & Data Integrity

A bookkeeping system where users record financial transactions using double-entry accounting (every transaction has equal debits and credits). Implements transfers between accounts, balance calculations, and financial reports — with absolute data integrity guarantees.

#### Why This Gap Matters
Most CRUD apps can tolerate a brief inconsistency — a stale cache, a race condition that results in a duplicate. Financial systems cannot. If a transfer debits one account but fails to credit the other, money vanishes. This project forces you to deeply understand database transactions, isolation levels, constraints, and what "correctness" really means at the data layer.

#### Topics Covered
- Database transactions (BEGIN, COMMIT, ROLLBACK) and when to use them
- Isolation levels (READ COMMITTED, REPEATABLE READ, SERIALIZABLE) and their real-world effects
- Optimistic vs. pessimistic locking
- Database constraints as business rule enforcement
- Audit trails and immutable ledgers
- Concurrent access and race conditions

#### Architecture Focus

- **Double-entry invariant enforced at every layer:**
  ```typescript
  // Domain rule: every journal entry MUST have debits === credits
  class JournalEntry {
    readonly lines: JournalLine[];  // each is an account + amount + debit/credit

    validate(): Result<void, LedgerError> {
      const totalDebits = this.lines.filter(l => l.type === 'debit').reduce(sum);
      const totalCredits = this.lines.filter(l => l.type === 'credit').reduce(sum);
      if (!totalDebits.equals(totalCredits)) {
        return { success: false, error: new UnbalancedEntryError(totalDebits, totalCredits) };
      }
      return { success: true, data: undefined };
    }
  }
  ```
  Enforce this in the domain, AND add a database CHECK constraint or trigger as a safety net. Neither layer trusts the other.

- **Transactions for transfers:**
  ```typescript
  class TransferService {
    async transfer(fromAccountId: string, toAccountId: string, amount: Money): Promise<Result<Transfer, TransferError>> {
      return this.db.transaction(async (tx) => {
        // 1. Lock both accounts (SELECT ... FOR UPDATE, ordered by ID to prevent deadlocks)
        // 2. Check sufficient balance on source account
        // 3. Create journal entry with debit on source, credit on destination
        // 4. Update both account balances
        // 5. If ANYTHING fails, entire transaction rolls back — no partial state
      });
    }
  }
  ```

- **Isolation levels experiment:**
  Write tests that demonstrate the difference between isolation levels:
  - **READ COMMITTED:** Two concurrent transfers from the same account. Show that without proper locking, you can overdraw (both read the same balance, both proceed).
  - **SERIALIZABLE:** Same test, show that one transfer blocks until the other completes. No overdraw possible, but lower throughput.
  - **Optimistic locking alternative:** Add a `version` column to accounts. The transfer reads the version, and the UPDATE includes `WHERE version = ?`. If another transaction changed the version, retry. Show this working under concurrent load.

- **Immutable ledger:**
  - Journal entries are INSERT-only. No UPDATE or DELETE ever.
  - "Corrections" are new entries that reverse the original (a reversal entry, not an edit).
  - Account balance is always calculable by replaying all journal entries — the stored balance is a cache/optimization, not the source of truth.
  - Write a reconciliation service that re-computes all account balances from journal entries and compares them to stored balances. Run it as a scheduled job.

- **Audit trail:**
  - Every journal entry records: who created it, when, from which IP, and why (a memo field).
  - Build a `GET /api/accounts/:id/ledger` endpoint that returns the full transaction history — the complete story of how the balance reached its current state.

#### Key Checkpoint
Write a concurrent stress test: 10 simultaneous transfers out of an account that has a balance of $1,000, each for $200. Exactly 5 should succeed and 5 should fail with `InsufficientFunds`. The final balance should be exactly $0. If even one test run produces a balance other than $0, your transaction/locking strategy has a bug. Run it 100 times to be sure.

---

### Gap Project D: **Collaborative Document Editor** — Real-Time Communication Architecture

A simplified Google Docs-style app where multiple users edit a document simultaneously. See each other's cursors, see edits appear in real-time, handle conflicts, and maintain consistency.

#### Why This Gap Matters
Most enterprise CRUD apps are request-response: the client asks, the server answers. But many modern features require real-time updates — live dashboards, chat, presence indicators, collaborative editing. Understanding WebSocket architecture, connection lifecycle, and real-time consistency patterns is increasingly expected at the senior level, and it changes how you think about state synchronization even in non-real-time apps.

#### Topics Covered
- WebSocket architecture and lifecycle (connection, reconnection, heartbeat, authentication)
- Server-Sent Events (SSE) as a simpler alternative and when to use each
- Operational Transform (OT) or CRDT basics for conflict resolution
- Connection state management on the frontend
- Scaling real-time features (extracting the real-time layer)

#### Architecture Focus

- **WebSocket server architecture:**
  ```typescript
  // Connection manager tracks all active connections
  class ConnectionManager {
    private connections: Map<string, Set<WebSocket>>; // documentId → connected clients

    addConnection(documentId: string, ws: WebSocket, userId: string): void
    removeConnection(documentId: string, ws: WebSocket): void
    broadcast(documentId: string, message: WSMessage, excludeUserId?: string): void
  }
  ```
  Handle: initial connection with auth token validation, heartbeat/ping-pong to detect dead connections, automatic reconnection on the client, and graceful degradation if WebSockets aren't available (fall back to polling).

- **Real-time editing with conflict handling (choose one):**
  - **Option A — Last-write-wins with presence:** Simpler. Each edit is a full replacement of a text block. Conflicts are resolved by timestamp. Focus on the real-time infrastructure (WebSockets, broadcasting, presence) rather than complex merge logic.
  - **Option B — Operational Transform (OT):** More complex. Edits are operations (insert char at position X, delete char at position Y). Concurrent operations are transformed against each other to maintain consistency. Implement a basic OT algorithm for plaintext.
  - Pick Option A first. Try Option B if you want the challenge.

- **Presence system:**
  ```typescript
  // Server broadcasts presence updates when users join/leave/move cursor
  interface PresenceUpdate {
    userId: string;
    documentId: string;
    cursor: { line: number; column: number } | null; // null = no cursor (user left)
    color: string; // assigned per-user for cursor/highlight color
  }
  ```
  The frontend renders other users' cursors and selections in real-time. Handle: user joins (show cursor), user moves cursor (update position), user disconnects (remove cursor after timeout, not immediately — handle flaky connections).

- **State synchronization architecture:**
  ```
  Client A edits → sends operation to server via WebSocket
    → Server validates and applies to canonical document
    → Server broadcasts operation to all other clients (B, C, D...)
    → Each client applies the operation to their local state
  ```
  The server is the source of truth. Clients apply optimistic local changes immediately, then reconcile when the server confirms. Handle the case where a client's local state diverges from the server (the client missed a message during a brief disconnection).

- **Reconnection and catch-up:**
  When a client reconnects after a brief disconnect, it needs to receive all operations it missed. Implement a short operation log per document (last N operations or last 5 minutes). On reconnect, the server sends the missed operations. If the gap is too large, send the full document state instead.

- **Frontend connection state:**
  ```typescript
  type ConnectionState = 'connecting' | 'connected' | 'reconnecting' | 'disconnected';

  // Show connection status to the user
  // Buffer local edits while reconnecting
  // Apply buffered edits once reconnected
  ```

#### Key Checkpoint
Open the same document in 3 browser tabs. Type in tab 1 — verify it appears in tabs 2 and 3 within 200ms. Close tab 2's network connection (browser DevTools → offline). Type in tab 1. Bring tab 2 back online. Tab 2 should catch up and show the changes it missed. All three tabs should show identical content.

---

### Gap Project E: **Payment & Shipping Integration Hub** — Third-Party API Integration Patterns

A service that orchestrates interactions with external APIs: payment processing (mock Stripe), shipping rate calculation (mock FedEx/UPS), email delivery (mock SendGrid), and webhook reception. The focus is not on any one integration — it's on the *patterns* for building reliable external integrations.

#### Why This Gap Matters
Real enterprise apps don't exist in isolation. They call Stripe for payments, SendGrid for emails, Twilio for SMS, shipping APIs for rates, and dozens of other services. Every one of these integrations can fail, be slow, change their API, or send duplicate webhooks. How you architect the integration layer determines whether your app is resilient or fragile. This is one of the most practically useful skills that rarely gets taught.

#### Topics Covered
- External service adapter pattern (wrapping third-party SDKs behind your own interfaces)
- Retry, timeout, and circuit breaker for outbound calls
- Webhook reception, verification, and idempotent processing
- Idempotency keys for outbound payment calls
- Graceful degradation when an external service is down
- Testing with service fakes/mocks at the integration boundary

#### Architecture Focus

- **Adapter pattern for every external service:**
  ```typescript
  // YOUR interface — the rest of your app only knows this
  interface IPaymentGateway {
    createCharge(amount: Money, source: PaymentSource): Promise<Result<Charge, PaymentError>>
    refund(chargeId: string, amount?: Money): Promise<Result<Refund, PaymentError>>
  }

  // Stripe implementation — only this file knows about Stripe's SDK
  class StripePaymentGateway implements IPaymentGateway {
    async createCharge(amount: Money, source: PaymentSource): Promise<Result<Charge, PaymentError>> {
      try {
        const stripeCharge = await this.stripe.charges.create({...});
        return { success: true, data: this.mapToDomain(stripeCharge) };
      } catch (e) {
        return { success: false, error: this.mapError(e) };
      }
    }
  }

  // Fake implementation for testing — no network calls
  class FakePaymentGateway implements IPaymentGateway { ... }
  ```
  **Why this matters:** When Stripe changes their API, updates their SDK, or you switch to a different payment provider, you change ONE file. The rest of your application is unaffected. Build this adapter for each external service (payments, shipping, email).

- **Idempotency for payments:**
  ```typescript
  class PaymentService {
    async processPayment(orderId: string, amount: Money): Promise<Result<Payment, PaymentError>> {
      // 1. Generate idempotency key from orderId (deterministic, not random)
      // 2. Check if payment already exists for this orderId → return existing result
      // 3. Call payment gateway with idempotency key
      // 4. Store result in database
      // If this method is called twice with the same orderId (retry, duplicate request),
      // the customer is charged exactly once
    }
  }
  ```

- **Outbound resilience:**
  - Each external call has a configurable timeout (don't wait 30s for a shipping rate — timeout at 5s)
  - Retries with exponential backoff for transient failures (5xx, timeout)
  - Circuit breaker per external service (if shipping API is down, don't keep hammering it — return a cached rate or a "rates unavailable" response)
  - Fallback behavior: if the primary email service is down, queue the email for later delivery instead of failing the user's action

- **Webhook reception:**
  ```typescript
  // POST /webhooks/stripe — called by Stripe when events happen
  class WebhookController {
    async handleStripeWebhook(req: Request): Promise<Response> {
      // 1. Verify webhook signature (reject tampered requests)
      // 2. Parse event type and payload
      // 3. Check idempotency: have we already processed this webhook event ID?
      //    → If yes, return 200 OK immediately (acknowledge duplicate)
      // 4. Process the event (update order status, send notification, etc.)
      // 5. Record the webhook event ID as processed
      // 6. Return 200 OK (Stripe will retry if we return anything else)
    }
  }
  ```
  Test: send the same webhook event three times. Verify the side effect (e.g., order status update) only happens once. Verify all three requests get 200 OK.

- **Testing strategy:**
  - Unit tests: use `FakePaymentGateway`, `FakeShippingProvider`, etc. — test all business logic with no network calls
  - Integration tests: use a mock HTTP server (like `msw` or `nock`) that simulates the real API's responses, including error cases (500s, timeouts, malformed responses)
  - Contract tests: verify your adapter correctly maps real API responses to your domain types (use recorded API responses as fixtures)

#### Key Checkpoint
1. Simulate Stripe being down (mock returns 503). Verify your circuit breaker opens and your app shows "payment temporarily unavailable" instead of hanging or crashing.
2. Send a duplicate payment request for the same order. Verify the customer is charged exactly once.
3. Send the same webhook event 5 times. Verify exactly one side-effect occurs.
4. Swap `StripePaymentGateway` for `FakePaymentGateway` in your dependency injection config. Run your entire test suite. Every test should still pass — proving your application doesn't depend on Stripe's implementation.

---

### Gap Project F: **Internal Knowledge Base / Wiki** — Search Architecture

A team wiki where users create, organize, and search articles. Features a full-text search engine with relevance ranking, search suggestions, faceted filtering (by author, tag, date range), and highlighted result snippets.

#### Why This Gap Matters
Almost every enterprise app eventually needs search that goes beyond `WHERE title LIKE '%query%'`. Understanding how search works — tokenization, indexing, relevance scoring, and the tradeoffs between database-native search and dedicated search engines — is a skill you'll reach for repeatedly. It also forces a different kind of data architecture: the search index as a derived, eventually-consistent view of your primary data.

#### Topics Covered
- Full-text search fundamentals (tokenization, stemming, stop words, indexing)
- PostgreSQL full-text search capabilities (tsvector, tsquery, ranking)
- Search index as a derived data store (primary DB → search index sync)
- Relevance ranking and tuning
- Search UX patterns (suggestions, highlighting, facets, "did you mean?")
- Eventually-consistent reads and the tradeoffs they introduce

#### Architecture Focus

- **Two-phase implementation — start with PostgreSQL, then extract:**

  **Phase 1: PostgreSQL full-text search**
  ```sql
  -- Add tsvector column and GIN index
  ALTER TABLE articles ADD COLUMN search_vector tsvector;
  CREATE INDEX idx_articles_search ON articles USING GIN(search_vector);

  -- Populate with weighted fields (title matters more than body)
  UPDATE articles SET search_vector =
    setweight(to_tsvector('english', title), 'A') ||
    setweight(to_tsvector('english', body), 'B');
  ```
  Build a `SearchRepository` that uses `ts_query` for full-text matching, `ts_rank` for relevance scoring, and `ts_headline` for result snippets with highlighted matching terms.

  **Phase 2 (optional): Extract to a search service interface**
  ```typescript
  interface ISearchService {
    search(query: SearchQuery): Promise<SearchResults>
    index(article: Article): Promise<void>
    remove(articleId: string): Promise<void>
  }

  class PostgresSearchService implements ISearchService { ... }
  // Later, you could add: class ElasticsearchService implements ISearchService { ... }
  ```
  The rest of your app only knows `ISearchService`. This is the Dependency Inversion from Phase 1, applied to search infrastructure.

- **Search index synchronization:**
  When an article is created or updated, the search index must be updated. Implement this two ways and compare:
  - **Synchronous:** Update the search vector in the same database transaction as the article save. Simple, consistent, but couples write performance to indexing.
  - **Async via domain events:** Article save emits `article.updated` → a listener updates the search index. Faster writes, but search results are briefly stale after an edit. Handle the edge case: user edits an article, immediately searches for the new content, and it's not there yet.

- **Search UX features:**
  - **Typeahead suggestions:** `GET /api/search/suggest?q=arch` → returns top 5 article titles matching the prefix. Must be fast (< 50ms). Use a trigram index or a separate suggestion table.
  - **Faceted results:** `GET /api/search?q=architecture&author=jane&tag=backend` → results filtered by facets, with facet counts in the response (`{ results: [...], facets: { authors: [{ name: "jane", count: 12 }], tags: [...] } }`).
  - **Highlighted snippets:** Search results show a snippet of the article body with matching terms wrapped in `<mark>` tags. Use `ts_headline` in PostgreSQL.
  - **"Did you mean?"**: If a search returns zero results, suggest corrected spellings using trigram similarity (`pg_trgm` extension).

- **Relevance tuning:**
  - Title matches should rank higher than body matches (use weights in tsvector)
  - Exact phrase matches should rank higher than scattered word matches
  - Recently updated articles should get a slight boost
  - Build an admin page that shows the top 10 results for test queries so you can tune weights and verify relevance is reasonable

#### Key Checkpoint
Create 200+ articles (seed with varied content). Search for a term that appears in some titles and many bodies. Verify that title matches appear first. Search for a multi-word phrase — verify phrase matches rank above articles that have the words scattered separately. Search for a misspelling — verify "did you mean?" suggests the right term. If your search results feel "smart" (relevant results at the top, helpful when you make typos), you've built a real search system.

---

## Capstone Project (Weeks 33–36, Optional but Recommended)

### **SaaS Analytics Dashboard**

Build a multi-tenant analytics platform where users can:
- Connect data sources (mock external APIs)
- Define custom dashboards with widgets (charts, tables, KPIs)
- Set up automated reports delivered via email
- Manage team access and sharing

This capstone forces you to combine EVERYTHING:
- Layered architecture with clean separation
- Complex domain modeling (data sources, dashboards, widgets, reports)
- Multi-tenancy with row-level isolation
- RBAC (owner, editor, viewer per dashboard)
- REST API with proper pagination, filtering, error handling
- Modular monolith (data-sources module, dashboards module, reports module, notifications module)
- Domain events (new data received → re-compute dashboard widgets)
- Background jobs (report generation, data source polling)
- Caching (dashboard data, computed widget values)
- Full test suite at all layers
- Observability with structured logging and tracing
- Docker + CI/CD pipeline

---

## General Project Guidelines

### After Every Project, Do a Retrospective

Write a brief document (even just bullet points) answering:
1. What architectural decisions am I proudest of?
2. Where did the architecture fight me? What was harder than expected?
3. If I rebuilt this from scratch, what would I change?
4. What SOLID principle or pattern did I struggle with most?
5. Where did I over-engineer? Where did I under-engineer?
6. **What did I build that nobody asked for?** (Be honest — this is the most important question.)
7. **What was I afraid to ship without, that I could have shipped without?**

### Code Review Yourself

After finishing each phase, wait 3–5 days, then read your own code as if reviewing a colleague's PR. Ask two questions per file:
- "What would I flag as unnecessarily complex?" (the over-engineering eye)
- "What's coupled that shouldn't be?" (the architecture eye)

These two questions pull in opposite directions. Good architecture lives in the tension between them.

### Keep a Decision Log

For each project, maintain a `DECISIONS.md` file that records every non-trivial architectural decision:
```markdown
## 2024-03-15: Cursor-based pagination over offset-based

**Context:** Need to paginate product listings
**Decision:** Use cursor-based pagination
**Reason:** Offset pagination has performance issues with large datasets and inconsistent results when data changes between pages
**Tradeoff:** More complex client-side implementation, can't jump to arbitrary pages
```

This builds the habit of *thinking explicitly about tradeoffs*, which is the core skill of software architecture.

### Track Your Overengineering Ratio

Across all projects, keep a running tally:
- **Abstractions created** (interfaces, base classes, generic utilities, shared modules)
- **Abstractions that survived to the end of the project** (still in use, still justified)
- **Abstractions deleted during a YAGNI audit or that you never used**

Calculate your ratio: `survived / created`. Early on it might be 40–50%. As you internalize minimalism, it should climb toward 80–90%. If it's at 100%, you're probably not experimenting enough. If it's below 50%, you're consistently building things you don't need — that's the signal to slow down and justify before creating.
