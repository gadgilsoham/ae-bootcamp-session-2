# Functional Requirements: TODO App

## Purpose
Define the core functional behavior of the TODO application so implementation and testing can be aligned.

## Core Functional Requirements
1. The system shall allow a user to create a task with a required title.
2. The system shall reject empty task titles and show a clear validation message.
3. The system shall allow a user to optionally add a task description.
4. The system shall allow a user to optionally assign a due date to a task.
5. The system shall allow a user to edit an existing task (title, description, and due date).
6. The system shall allow a user to mark a task as completed.
7. The system shall allow a user to mark a completed task as active again.
8. The system shall allow a user to delete a task.
9. The system shall display tasks in a deterministic order: active tasks first, then completed tasks; within each group, sort by due date ascending, then by creation time ascending.
10. The system shall allow a user to filter tasks by status (all, active, completed).
11. The system shall persist tasks so they remain available after the app is refreshed or reopened.
12. The system shall show each task's current status (active or completed) and due date (if provided).

## Acceptance Intent
- A user can fully manage day-to-day tasks from creation through completion without losing data.
- The app behaves predictably when listing tasks, so users can quickly find urgent work.
- All core actions (create, edit, complete, reopen, delete, filter) can be verified through tests.
