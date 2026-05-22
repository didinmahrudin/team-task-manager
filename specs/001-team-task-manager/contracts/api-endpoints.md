# API Contracts: Team Task Manager

## Authentication

### Register
- `POST /register`
- Request: `name`, `email`, `password`, `password_confirmation`
- Response: created user, auth session or token

### Login
- `POST /login`
- Request: `email`, `password`
- Response: auth session or token

### Password Reset
- `POST /password/email`
- Request: `email`
- Response: password reset link status

### Logout
- `POST /logout`
- Response: success status

## Teams

### List Teams
- `GET /teams`
- Response: list of teams the authenticated user belongs to

### Create Team
- `POST /teams`
- Request: `name`
- Response: created team

### Team Details
- `GET /teams/{team}`
- Response: team details, members, and permissions

### Update Team
- `PUT /teams/{team}`
- Request: `name`
- Response: updated team

### Delete Team
- `DELETE /teams/{team}`
- Response: deletion status

## Invitations

### Send Invitation
- `POST /teams/{team}/invitations`
- Request: `email`
- Response: created invitation, expiration date

### Accept Invitation
- `POST /teams/{team}/invitations/{invitation}/accept`
- Response: success status, membership created

### Revoke Invitation
- `DELETE /teams/{team}/invitations/{invitation}`
- Response: deletion status

## Membership Management

### Remove Member
- `DELETE /teams/{team}/members/{member}`
- Response: removal status

### Transfer Ownership
- `POST /teams/{team}/transfer-ownership`
- Request: `new_owner_id`
- Response: success status

## Tasks

### List Tasks
- `GET /teams/{team}/tasks`
- Response: list of tasks for the team

### Create Task
- `POST /teams/{team}/tasks`
- Request: `title`, `description`, `due_date`, `assigned_to_id`, `status`
- Response: created task

### Task Details
- `GET /teams/{team}/tasks/{task}`
- Response: task details

### Update Task
- `PUT /teams/{team}/tasks/{task}`
- Request: `title`, `description`, `due_date`, `assigned_to_id`, `status`
- Response: updated task

### Delete Task
- `DELETE /teams/{team}/tasks/{task}`
- Response: deletion status

## Authorization Rules
- Only team members may access team and task endpoints.
- Only task creator or assignee may edit or delete a task.
- Only team admins may invite members, remove members, or transfer ownership.
- Invitations expire after 7 days and cannot be reused.
