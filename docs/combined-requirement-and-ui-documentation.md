# Combined Requirement & UI Documentation

**Document type:** Functional Requirements + UI Documentation (WHAT only)  
**Source:** [02.1 Time Tracker — Nexus, Calendar Entries](https://www.figma.com/design/4Qf2rnpZ0qrOpR6vilPUQ3/02.1-Time-Tracker---Nexus?node-id=7369-75653)  
**Figma node:** 7369-75653 (Calendar Entries requirement section)  
**Status (from Figma):** READY TO REVIEW — 13 June 2025  
**Contributors (from Figma):** Hardik, Kruta, Shreyasi  

---

## Non-negotiable rules (do not change)

- Describe **WHAT** the system must do and **WHAT** is visible and interactable — not **HOW** (no APIs, database schemas, backend/frontend logic, or technical architecture).
- Do **not** invent logic or resolve ambiguity.
- Use simple, human-readable language.
- Call out unknowns explicitly as: **NEEDS CLARIFICATION**.

---

## 1. System / module description

**Module:** Calendar Entries (part of Time Tracker — Nexus).

**What it is:** A calendar-based way for users to manage time entries. Users see a calendar (with days and time slots) and a list of project tasks. They can create entries by dragging a task onto a calendar slot or by filling out an add-entry form. They can view entry details and choose to edit, duplicate, or delete an entry.

**Domain terms used in this doc:**

- **Calendar entry** — a time entry shown on the calendar (has title, date, time, duration, and may be linked to a project/task).
- **Project task** — a task from a project (e.g. “Review Prototype”, “Develop API”) that can be dragged onto the calendar to create an entry.
- **Slot** — a place on the calendar (a day + time) where an entry can be placed or created.

---

## 2. Functional requirements (WHAT the system must do)

### 2.1 Viewing the calendar and entries

- The system must show a calendar so the user can see **when** entries are scheduled.
- The system must show existing entries on the calendar in the correct day and time (e.g. blocks with time like “10:00 AM” and a title).
- The system must support moving through time; the default calendar view is **week**. Navigation controls allow moving to previous/next week (and optionally day/month as designed).
- When there are no entries in the visible range, the system must make it clear that the calendar is empty. There is no dedicated empty-state copy or “Add entry” control in the empty state.

### 2.2 Viewing project tasks

- The system must show a list of **project tasks** (e.g. task name and project name such as “Nexus Project”).
- The task list must include tasks from **all projects the user has access to** (all accessible). The system must make it clear which tasks can be used to create entries (e.g. by being draggable).

### 2.3 Creating an entry by dragging a task onto the calendar

- The system must allow the user to **drag** a project task from the task list.
- The system must allow the user to **drop** that task onto a calendar slot.
- The system must show a clear **drop target** when the user hovers over a valid slot (e.g. highlighted or outlined slot).
- When the user drops a task on a valid slot, the system must **create a new calendar entry** for that slot, linked to that task.
- There is **no default duration** when creating an entry by drag; the user must provide time/duration as required. After the entry is created, the system must show it on the calendar.

### 2.4 Adding an entry manually (form)

- The system must allow the user to start “Add entry” by **clicking on an empty slot** of the calendar (no button; trigger is empty-slot click only).
- The system must show a form (or modal) for adding an entry. The modal title/label for this action must be **“Add entry”**.
- **Required fields:** Description, start time, end time, project selection, and task selection. The system must prevent saving when required information is missing or invalid and must tell the user what is wrong.
- When the user saves successfully, the system must create the entry and show it on the calendar.

### 2.5 Viewing entry details and actions

- When the user selects a calendar entry, the system must show **details** of that entry in a **modal**.
- The system must offer **Edit**, **Duplicate**, and **Delete** from that detail modal.

### 2.6 Editing an entry

- The system must allow the user to change an existing entry (e.g. title, date, time, duration, project, description) and save.
- After a successful save, the system must show the updated entry on the calendar.

### 2.7 Duplicating an entry

- The system must allow the user to duplicate an entry from the entry detail view.
- The system must create a **new** entry whose details are based on the original. The duplicated entry must be on the **same date** as the original.

### 2.8 Deleting an entry

- The system must allow the user to delete an entry from the entry detail view.
- The system must ask for **confirmation** before deleting. The confirmation wording must be: **“Are you sure you want to delete the time entry?”** (with confirm and cancel actions).
- After confirmation, the system must remove the entry from the calendar.

### 2.9 Loading and errors

- The system must show that data is loading when entries or tasks are being fetched (e.g. loading state). Loading pattern follows the design in Figma.
- The system must inform the user when something goes wrong (e.g. cannot save, cannot delete). **Errors must be shown in a toast message in the bottom-right corner.**

---

## 3. UI documentation (WHAT is visible and interactable)

### 3.1 Main layout

- **Calendar area:** The default view is **week**. The calendar shows day labels (e.g. “Mon 17”, “Tue 18”, “Wed 19”, “Thu 20”, “Fri 21”) and time slots. Entries appear as blocks (e.g. with time and title).
- **Project tasks area:** A list titled “Project Tasks” with one row per task. Each row can show: a checkbox, task name (e.g. “Review Prototype”, “Develop API”, “Testing”, “Implement Feature X”), and project name (e.g. “Nexus Project”). Layout (sidebar, collapsible, etc.) follows Figma.

### 3.2 Calendar entry blocks

- **Visible:** Entry blocks show at least **time** (e.g. “10:00 AM”) and **title** (or task name). They may show project or other labels. Blocks can vary in length (e.g. by duration).
- **Interactable:** User can **click** an entry block to open its details (modal) with Edit, Duplicate, and Delete. User can **drag** an entry block to **reschedule** it (move to another day/time slot).

### 3.3 Project tasks list

- **Visible:** List of tasks with checkbox, task name, and project.
- **Interactable:** User can **drag** a task from this list. The **checkbox** is used to **select** a task (e.g. for associating with an entry). Only **one project and one task** may be associated with a single time entry.

### 3.4 Drag-and-drop

- **Visible:** While dragging, the user sees a representation of the task being moved (e.g. ghost or preview). When hovering over a valid calendar slot, the slot is indicated as a drop target (e.g. dashed outline or highlight).
- **Interactable:** User **drops** on a slot to create an entry. The user can **cancel** the drag (e.g. by pressing Escape). If the user drops on an **invalid area** (e.g. outside a slot), the drag is cancelled and no entry is created.

### 3.5 Add-entry form / modal

- **Visible:** A **modal** with the label **“Add entry”**. The form includes: description, start time, end time, project selection, task selection (all required), and any other fields per Figma. Buttons such as **Cancel** and **Save** (labels follow the action: e.g. “Add entry” for the add flow).
- **Interactable:** User can type/select in each field, click **Cancel** to close without saving, and click **Save** to create the entry. Field order and Save enable/disable behavior follow Figma.

### 3.6 Entry detail view (after selecting an entry)

- **Visible:** A **modal** showing details of the selected entry and options **Edit**, **Duplicate**, and **Delete**. Button/label text follows the action (e.g. “Edit”, “Duplicate”, “Delete”).
- **Interactable:** User can click **Edit** to open the edit form, **Duplicate** to create a copy (same date), and **Delete** to start the delete flow (with confirmation).

### 3.7 Edit-entry form

- **Visible:** Same (or similar) fields as the add form, pre-filled with the current entry. **Cancel** and **Save** (or “Update”) buttons.
- **Interactable:** User can change fields and **Save** to update, or **Cancel** to close without saving.

### 3.8 Delete confirmation

- **Visible:** A confirmation with the message **“Are you sure you want to delete the time entry?”** and Confirm/Cancel (or equivalent) buttons.
- **Interactable:** User can **confirm** to delete or **cancel** to keep the entry.

### 3.9 Empty and loading states

- **Empty:** When there are no entries (e.g. for a day or the visible range), the UI shows an empty state. There is **no** dedicated empty-state copy or “Add entry” control in the empty state (user adds entry by clicking an empty slot).
- **Loading:** While entries or tasks are loading, the UI shows a loading state. Pattern and placement follow Figma.

### 3.10 Components and variations (from Figma)

- The Figma file includes a **Playground** and **Components** section: variations of entry blocks (sizes, colors), inputs, checkboxes, toggles, buttons, dropdowns, and date pickers. These define **what** the UI can look like and that entries may vary by project/type (e.g. color). **Component states** (e.g. hover, active, disabled) and **design tokens** are taken from Figma; use the Figma file as the source of truth for documentation and implementation.

---

## 4. Resolved clarifications (summary)

| Topic                            | Decision                                                             |
| -------------------------------- | -------------------------------------------------------------------- |
| Default calendar view            | Week; navigation as in Figma                                         |
| Task list scope                  | All projects the user has access to                                  |
| Default duration on drag         | No default; user must provide time/duration                           |
| “Add entry” trigger              | Click on empty calendar slot only                                    |
| Required fields (add/edit)       | Description, start time, end time, project selection, task selection |
| Duplicate entry                  | Same date as original                                                |
| Delete confirmation              | “Are you sure you want to delete the time entry?”                    |
| Error display                    | Toast message, bottom-right                                          |
| Entry block drag                 | Yes; user can drag to reschedule                                     |
| Checkbox on project tasks        | Select task; only one project and one task per time entry            |
| Drag cancel / invalid drop       | Yes; Escape cancels; drop on invalid area cancels, no entry created  |
| Labels                           | Per action (e.g. “Add entry” for add flow); follow Figma             |
| Entry detail view                | Modal                                                                |
| Empty state                      | No dedicated copy or “Add entry” in empty state                      |
| Component states / design tokens | Take from Figma                                                      |

---

**End of Combined Requirement & UI Documentation.**  
No APIs, database schemas, or technical architecture are defined in this document; only WHAT the system must do and WHAT is visible and interactable in the UI.
