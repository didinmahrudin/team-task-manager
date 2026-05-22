# UI Contracts: Team Task Manager

## Navigation
- The top navigation bar includes:
  - Application logo
  - Team selector
  - User menu with profile and logout

## Dashboard
- Route: `/dashboard`
- Shows:
  - Task summary cards (active, overdue, completed)
  - Filters for assignee, status, and due date
  - Button to create a new task
  - Task list with title, assignee, due date, status, and last update

## Team Management
- Route: `/teams`
- Shows:
  - Team creation flow
  - Current team membership list
  - Invitation form with email input and expiration notice
  - Controls to remove members and transfer ownership

## Task Detail
- Route: `/teams/{team}/tasks/{task}`
- Shows:
  - Editable title field
  - Description textarea
  - Assignee dropdown limited to team members
  - Due date picker
  - Status dropdown with `Open`, `In Progress`, `Completed`
  - Save and delete buttons
  - Display of creator, created date, and completed timestamp

## Responsive Behavior
- Desktop: side-by-side list and detail panes when task detail is open
- Tablet: stacked layout with full-width cards
- Mobile: single-column layout with touch-friendly controls and fullscreen modals

## Feedback and Validation
- Validation errors must appear inline near inputs
- Offline mode indicator must display when the connection is lost
- Success banners appear after create/update/delete actions
- Error messaging must be clear and actionable
