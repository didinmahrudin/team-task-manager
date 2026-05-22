# Data Model: Team Task Manager

## Entities

### User
- `id`: UUID or integer primary key
- `name`: string, required
- `email`: string, unique, required
- `email_verified_at`: timestamp, nullable
- `password`: string, required
- `avatar_url`: string, nullable
- `created_at`: timestamp
- `updated_at`: timestamp

### Team
- `id`: UUID or integer primary key
- `name`: string, unique, required
- `owner_id`: foreign key to `users.id`, required
- `created_at`: timestamp
- `updated_at`: timestamp

### TeamMembership
- `id`: UUID or integer primary key
- `team_id`: foreign key to `teams.id`, required
- `user_id`: foreign key to `users.id`, required
- `role`: enum(`admin`, `member`), required
- `joined_at`: timestamp, required
- `created_at`: timestamp
- `updated_at`: timestamp

### Invitation
- `id`: UUID or integer primary key
- `team_id`: foreign key to `teams.id`, required
- `email`: string, required
- `token`: string, required
- `expires_at`: timestamp, required
- `accepted_at`: timestamp, nullable
- `created_at`: timestamp
- `updated_at`: timestamp

### Task
- `id`: UUID or integer primary key
- `team_id`: foreign key to `teams.id`, required
- `title`: string, required, max 200 chars
- `description`: text, optional, max 5000 chars
- `status`: enum(`open`, `in_progress`, `completed`), required
- `created_by_id`: foreign key to `users.id`, required
- `assigned_to_id`: foreign key to `users.id`, nullable
- `due_date`: date, nullable
- `completed_at`: timestamp, nullable
- `created_at`: timestamp
- `updated_at`: timestamp

## Relationships

- `User` has many `TeamMemberships`
- `User` has many `Teams` through `TeamMemberships`
- `User` has many `Tasks` created
- `User` has many `Tasks` assigned
- `Team` has many `TeamMemberships`
- `Team` has many `Users` through `TeamMemberships`
- `Team` has many `Tasks`
- `Team` has many `Invitations`
- `Task` belongs to one `Team`
- `Task` belongs to one creating `User`
- `Task` may belong to one assigned `User`
- `Invitation` belongs to one `Team`

## Validation Rules

- Team names must be unique and non-empty.
- Emails must be unique, valid, and normalized.
- Task title is required and limited to 200 characters.
- Task description is optional and limited to 5000 characters.
- Only team members may be assigned to tasks in that team.
- Only the task creator or assignee may update or delete a task.
- Invitations expire after 7 days and may only be accepted once.

## Access Control

- Users can only view teams they belong to.
- Users can only view tasks belonging to their teams.
- Team admins can manage team membership and ownership transfer.
- Removed members lose access immediately.
- The last admin must transfer ownership before leaving the team.
