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
| View own issues | ❌ | ✅ | ✅ |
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

**Description:** 
Workers can submit issue reports about machines or other factory floor problems through a mobile-responsive form accessible via QR code. 

**User Story:** 
As a **Worker**, I want to **quickly report issues from my phone or tablet** so that **maintenance can be notified immediately without me leaving the factory floor or having to use alternative channels to contact either the Manager or the Maintenance Technicians**.

**Acceptance Criteria:**
- [ ] Form is accessible by scanning QR code
- [ ] Form works on mobile phones and tablets
- [ ] Worker can select issue type from dropdown (machine malfunction, safety hazard, structural issues)
- [ ] Worker can add text description of the issue 
- [ ] Worker can upload at least one photo to illustrate the issue
- [ ] Form validates required fields before submission
- [ ] Worker receives email confirmation that issue was submitted successfully
- [ ] Submission takes less than 2 minutes to complete
- [ ] Issue is immediately saved to database
- [ ] Manager receives email notification within 1 minute of submission

**Priority:** High

**Dependencies:** 
- Database schema for Issues table
- Email service integration
- File upload/storage service

---

### FR-002: Task Creation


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