# Requirements

## Problem Statement
Factory floor ticketing system to keep track of mechanical and structural issues along the production line and the factory's facilities.
Saving Maintenance Manager's time along the whole process of issue resolution through conversion of issues into kanban tasks that will be assigned to technical assistance. 


## User Roles

### Worker
**Access Level:**
- Submit issues
- Upload images

### Maintenance Manager
**Access Levels:**
- View all issues and kanban
- Create tasks from issues
- Assign tasks to technicians
- Move tasks between buckets/statuses
- View all task history
- Receives email notifications when a task is added

### Technician
**Access Level:**
- View assigned tasks
- Mark tasks as complete
- Add notes/comments to tasks
- Receives email notifications when a task is assigned to them

---

## Access Control Matrix

| Action | Worker | Manager | Technician |
|--------|:------:|:-------:|:----------:|
| **Issue Management** |
| Submit issue | ✅ | ✅ | ✅ |
| Upload images | ✅ | ✅ | ✅ |
| View all issues | ❌ | ✅ | ❌ |
| View own issues | ✅ | ✅ | ✅ |
| **Task Management** |
| View all tasks (kanban) | ❌ | ✅ | ❌ |
| View assigned tasks | ❌ | ✅ | ✅ |
| Create task from issue | ❌ | ✅ | ❌ |
| Assign task to technician | ❌ | ✅ | ❌ |
| Move task between statuses | ❌ | ✅ | ❌ |
| Mark task as complete | ❌ | ❌ | ✅ |
| Add notes/comments | ❌ | ✅ | ✅ |
| View task history | ❌ | ✅ | ✅ |
| **Notifications** |
| Receive issue submitted email | ❌ | ✅ | ❌ |
| Receive task assigned email | ❌ | ❌ | ✅ |
| Receive task completed email | ❌ | ✅ | ❌ |

## Notes

- **Workers** can submit issues from anywhere (mobile/tablet via QR code)
- **Managers** have full visibility and control over the issue-to-task workflow
- **Technicians** have focused access to only their assigned work
- All roles can view their own relevant data (workers see their issues, technicians see their tasks)
## Functional Requirements

### FR-001: Issue Submission
**Description:** [What is this feature?]

**User Story:** As a [role], I want to [action] so that [benefit]

**Acceptance Criteria:**
- [ ] Criterion 1
- [ ] Criterion 2
- [ ] Criterion 3

---

### FR-002: Task Creation
[Same structure as above]

---

### FR-003: Task Assignment
[Same structure as above]

---

### FR-004: Email Notifications
[Same structure as above]

---

### FR-005: File Upload
[Same structure as above]

## Non-Functional Requirements
- **Performance:** Form submission < 3 seconds
- **Availability:** 99% uptime
- **Mobile:** Works on phones/tablets
- **Security:** Role-based access control

## Out of Scope (V1)
- [Things you're NOT building yet]

## Future Enhancements
- [Nice-to-haves for later versions]