# Research: Team Task Manager

## Decision: Laravel monolith with Blade + Livewire

**What was chosen**: Build the feature as a single Laravel 11 application using Blade templates and Livewire for interactivity.

**Rationale**: The project constitution mandates a monolithic Laravel application and explicitly forbids separate frontend frameworks. Blade + Livewire supports the required near-real-time task updates while keeping complexity low.

**Alternatives considered**:
- **Vue/React SPA**: rejected because the constitution restricts frontend frameworks and this would increase architectural complexity.
- **Microservices**: rejected because the constitution requires a monolithic architecture for this phase.
- **Full polling-based updates**: acceptable as a fallback, but Livewire is preferred for cleaner real-time UX.

## Decision: Laravel Breeze/Jetstream for authentication

**What was chosen**: Use Laravel Breeze or Jetstream for user authentication, account creation, password reset, and session management.

**Rationale**: Both options are lightweight, Constitution-compatible, and provide secure authentication flows without over-engineering.

**Alternatives considered**:
- **Custom auth implementation**: rejected because Breeze/Jetstream already provides standard, secure flows and saves development time.
- **OAuth-only solution**: rejected because email/password authentication is a mandatory requirement.

## Decision: MySQL/PostgreSQL on Docker

**What was chosen**: Use a relational database such as MySQL or PostgreSQL, deployed in a containerized environment.

**Rationale**: The constitution explicitly allows MySQL/PostgreSQL, and relational storage fits the team/task membership model well.

**Alternatives considered**:
- **NoSQL database**: rejected because relational models are better suited for the required access controls and joins.
- **Non-containerized deployment**: rejected because the constitution requires containerization.

## Decision: MVP excludes task comments

**What was chosen**: Do not include task comments in the initial MVP.

**Rationale**: Comments were explicitly excluded during clarification and removing them keeps the scope aligned with the constitution's simplicity principle.

**Alternatives considered**:
- **Include comments in MVP**: rejected because this adds UI and data complexity outside the defined MVP.
- **Include comments as private notes only**: rejected because the core value is task coordination, not discussion threads.
