Task Tracker will be a huge part of the project.
It will contain Tasks categories, tasks, events, goals, sub_goals.
Models description:
## Tasks Category (Example: home task, learning task, groceries, etc.):
**Attributes**
* title
* user

**Actions**
1. User can create new category
2. User can delete some category
3. Edit category

## Files (Files that may be connected to the task or event or goal)

## Task:
**Attributes**
* short description (required)
* description
* category (default other)
* notes (not required)
* deadline (not required)
* user
* is_private
* status

**Actions**
1. Create task
2. Delete task
3. Edit task
4. Change status
5. Delay
6. Send notifications

## Event:
**Attributes**
* title
* date_time
* address
* notes (not required)
* user

## Goal:
**Attributes**
* title
* parent_goal
* deadline
* user
* description
* status
* progress
* is_private


