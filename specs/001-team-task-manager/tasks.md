# Tasks: Team Task Manager

**Input**: Design documents from `/specs/001-team-task-manager/`

**Prerequisites**: `plan.md`, `spec.md`, `research.md`, `data-model.md`, `contracts/`

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Initialize the Laravel project, container settings, and baseline configuration.

- [ ] T001 [P] Create Laravel 11 project scaffold in repository root with `composer.json`, `artisan`, `app/`, `bootstrap/`, `config/`, `database/`, `public/`, `resources/`, `routes/`, `tests/`
- [ ] T002 [P] Create Docker configuration in `docker/docker-compose.yml` and `docker/php-fpm/Dockerfile`
- [ ] T003 [P] Add base environment and tooling files: `.env.example`, `.editorconfig`, `phpunit.xml`, `composer.json`, `package.json`
- [ ] T004 Configure root `routes/web.php` and `routes/api.php` for auth, team, and task flows

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Implement the core domain model, authentication, access control, and base UI layout. No user story work should begin until this phase is complete.

- [ ] T005 [P] Create Eloquent models in `app/Models/`: `User.php`, `Team.php`, `TeamMembership.php`, `Invitation.php`, `Task.php`
- [ ] T006 [P] Create database migrations in `database/migrations/` for users, teams, team_memberships, invitations, and tasks
- [ ] T007 Create `app/Policies/TeamPolicy.php` and `app/Policies/TaskPolicy.php`
- [ ] T008 [P] Create access middleware in `app/Http/Middleware/EnsureTeamMember.php` and `app/Http/Middleware/EnsureTeamAdmin.php`
- [ ] T009 Create base controllers in `app/Http/Controllers/`: `AuthController.php`, `TeamController.php`, `TaskController.php`, `InvitationController.php`
- [ ] T010 [P] Create base Blade layout and navigation in `resources/views/layouts/app.blade.php` and `resources/views/components/navigation.blade.php`
- [ ] T011 Register policy mappings in `app/Providers/AuthServiceProvider.php`
- [ ] T012 Create Livewire base support in `app/Http/Livewire/` and `resources/views/livewire/` for shared task and team components

---

## Phase 3: User Story 1 - Team task creation and collaboration (Priority: P1)

**Goal**: Enable team members to create, assign, update, complete, and filter tasks within their team.

**Independent Test**: A team member can create a task, assign it, update its status, and filter the team task list without requiring any team management features.

- [ ] T013 [P] [US1] Create task list Livewire component in `app/Http/Livewire/TaskList.php` and view in `resources/views/livewire/task-list.blade.php`
- [ ] T014 [US1] Create task form Livewire component in `app/Http/Livewire/TaskForm.php` and view in `resources/views/livewire/task-form.blade.php`
- [ ] T015 [US1] Implement task create/update/delete methods in `app/Http/Controllers/TaskController.php`
- [ ] T016 [US1] Add task filtering and status UI in `resources/views/tasks/index.blade.php`
- [ ] T017 [US1] Add route entries in `routes/web.php` for team task list, task create, task edit, and task delete
- [ ] T018 [US1] Enforce task authorization rules in `app/Policies/TaskPolicy.php` and `app/Http/Controllers/TaskController.php`
- [ ] T019 [US1] Create task-related view partials in `resources/views/tasks/` for task cards, filters, and completion display

---

## Phase 4: User Story 2 - Team management and membership (Priority: P2)

**Goal**: Enable admins to create teams, invite members, remove members, and transfer ownership.

**Independent Test**: An admin can create a team, invite a member, revoke a member, and transfer ownership without relying on task real-time updates.

- [ ] T020 [US2] Implement `TeamController.php` methods for create, show, update, and transfer ownership in `app/Http/Controllers/TeamController.php`
- [ ] T021 [US2] Implement invitation lifecycle in `app/Http/Controllers/InvitationController.php` and store expiry logic in `app/Models/Invitation.php`
- [ ] T022 [US2] Create team membership management views in `resources/views/teams/`: `index.blade.php`, `show.blade.php`, `members.blade.php`, `invite.blade.php`
- [ ] T023 [US2] Add team membership and invitation routes in `routes/web.php`
- [ ] T024 [US2] Enforce admin-only actions in `app/Policies/TeamPolicy.php` and `app/Http/Middleware/EnsureTeamAdmin.php`
- [ ] T025 [US2] Add ownership transfer confirmation UI in `resources/views/teams/transfer-ownership.blade.php`
- [ ] T026 [US2] Add invitation expiration validation to `app/Http/Controllers/InvitationController.php`

---

## Phase 5: User Story 3 - Real-time progress visibility (Priority: P3)

**Goal**: Make task changes visible quickly to active team members and handle offline/connection issues gracefully.

**Independent Test**: Active team members see task status and assignment changes within 5 seconds, and disconnected users see an offline indicator.

- [ ] T027 [US3] Implement Livewire real-time refresh or broadcast support in `app/Http/Livewire/TaskList.php`
- [ ] T028 [US3] Add offline status indicator UI in `resources/views/components/offline-indicator.blade.php` and include it in `resources/views/layouts/app.blade.php`
- [ ] T029 [US3] Implement conflict detection and user notification in `app/Http/Livewire/TaskForm.php` or `app/Http/Controllers/TaskController.php`
- [ ] T030 [US3] Create team dashboard and activity views in `resources/views/teams/dashboard.blade.php`
- [ ] T031 [US3] Add task pagination or virtualization support in `app/Http/Livewire/TaskList.php`
- [ ] T032 [US3] Add real-time broadcast event definitions in `app/Events/TaskUpdated.php` and listeners in `app/Listeners/`

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Final quality, documentation, performance, and security hardening tasks that span the whole feature.

- [ ] T033 [P] Update `specs/001-team-task-manager/quickstart.md` with exact local setup commands and validation steps
- [ ] T034 [P] Add database seeders in `database/seeders/` for demo teams, members, and tasks
- [ ] T035 [P] Optimize task queries in `app/Models/Task.php` and `app/Http/Livewire/TaskList.php`
- [ ] T036 [P] Hardening review in `app/Http/Middleware/`, `app/Policies/`, and `routes/web.php`
- [ ] T037 [P] Update user documentation in `resources/views/components/` and add inline UI guidance where needed
- [ ] T038 [P] Validate feature behavior against `specs/001-team-task-manager/spec.md` and `specs/001-team-task-manager/plan.md`

---

## Dependencies & Execution Order

### Phase Dependencies
- Setup (Phase 1) is the starting point and can begin immediately.
- Foundational (Phase 2) blocks all user stories and must finish before user story implementation.
- User Stories (Phase 3+) depend on the foundational phase, then can proceed in parallel if staffed.
- Polish (Phase 6) depends on user story completion and cross-cutting review.

### User Story Dependencies
- User Story 1 (P1) can start after Phase 2 and does not depend on US2 or US3.
- User Story 2 (P2) can start after Phase 2 and is independently testable from US1 and US3.
- User Story 3 (P3) can start after Phase 2 and may integrate with US1/US2 but remains separately testable.

### Within Each Story
- Core implementation tasks should complete before cross-story integration tasks.
- Policies and authorization should be implemented as part of the story that requires those permissions.
- UI views and route wiring should follow model/controller implementation.

## Parallel Execution Examples

- [ ] T001, T002, and T003 can run in parallel because they involve distinct setup files.
- [ ] T005, T006, T008, and T010 can run in parallel in the foundational phase because they create independent models, migrations, middleware, and layout.
- [ ] After Phase 2, US1, US2, and US3 can be implemented in parallel by separate team members.
- [ ] Phase 6 polish tasks are independent and can run in parallel across documentation, optimization, security, and validation.

## Implementation Strategy

### MVP First
1. Complete Phase 1 and Phase 2.
2. Complete Phase 3 (US1) and validate task creation, assignment, update, deletion, and filtering.
3. Stop and verify the MVP before adding team management and real-time enhancements.

### Incremental Delivery
1. Phase 1 + Phase 2 foundation.
2. Phase 3 completes core task collaboration.
3. Phase 4 adds team management and membership.
4. Phase 5 adds real-time visibility and offline support.
5. Phase 6 polishes the complete feature.

### Parallel Team Strategy
- One developer focuses on Phase 2 foundational work.
- Another developer works on US1 implementation.
- A third developer works on US2 while the foundation completes.
- US3 work begins once the core task and team flows are in place.
