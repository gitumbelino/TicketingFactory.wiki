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
- [ ] Worker receives confirmation that issue was submitted successfully
- [ ] Submission takes less than 2 minutes to complete
- [ ] Issue is immediately saved to database
- [ ] Manager receives email notification within 1 minute of submission

**Priority:** High

**Dependencies:** 
- Database schema for Issues table
- Email service integration
- File upload/storage service

---

### FR-002: Automatic Task Creation in Microsoft Planner
**Description:** 
When a worker submits an issue through the form, a task is automatically created in Microsoft Planner with information populated from the submitted form.

**User Story:** 
As a **Maintenance Manager**, I want **tasks to be automatically created in Planner from submitted issues** so that **I don't have to manually transfer information and can immediately start organizing work**.

**Acceptance Criteria:**
- [ ] Task is automatically created in Microsoft Planner upon form submission
- [ ] Task contains all relevant information from the form (issue type, description, submission timestamp)
- [ ] Uploaded image is attached to or referenced in the Planner task
- [ ] Task creation happens within 1 minute of form submission
- [ ] Task creation is tracked/logged in the database
- [ ] System handles failed task creation gracefully (retry mechanism or error notification)

**Priority:** High

**Dependencies:** 
- Microsoft Planner API integration
- FR-001 (Issue Submission)
- Database schema for tracking task creation status

---

### FR-003: Task Organization with Buckets
**Description:** 
The Microsoft Planner workspace contains different buckets for organizing tasks, and the Maintenance Manager can manually move tasks between buckets based on priority, status, or other organizational criteria.

**User Story:** 
As a **Maintenance Manager**, I want to **organize tasks into different buckets** so that **I can categorize and prioritize work according to our maintenance workflow**.

**Acceptance Criteria:**
- [ ] Microsoft Planner workspace has multiple buckets configured
- [ ] Manager can view all tasks across all buckets
- [ ] Manager can manually move tasks between buckets
- [ ] Bucket moves are reflected in real-time in Planner
- [ ] Bucket changes are tracked/logged in the database

**Priority:** Medium

**Dependencies:** 
- Microsoft Planner integration
- FR-002 (Automatic Task Creation)

---

### FR-004: Task Assignment
**Description:** 
The Maintenance Manager can assign tasks to specific technicians from within Microsoft Planner, selecting from a list of available technicians.

**User Story:** 
As a **Maintenance Manager**, I want to **assign tasks to specific technicians based on their expertise and workload** so that **issues are resolved efficiently by the most appropriate person**.

**Acceptance Criteria:**
- [ ] Manager can view a list of available technicians within Planner
- [ ] Manager can assign a task to a specific technician
- [ ] Only one technician can be assigned per task
- [ ] Task assignment is reflected immediately in Planner
- [ ] Task assignment triggers email notification to the assigned technician
- [ ] Assignment action is tracked/logged in the database

**Priority:** High

**Dependencies:** 
- Microsoft Planner integration
- FR-005 (Email Notifications)
- List of technicians configured in system

---

### FR-005: Email Notifications
**Description:** 
Automated email notifications are sent at key workflow stages to keep relevant stakeholders informed.

**User Story:** 
As a **stakeholder in the maintenance workflow**, I want to **receive timely email notifications** so that **I'm immediately aware of actions that require my attention**.

**Acceptance Criteria:**
- [ ] Manager receives email when a new issue is submitted, containing all form information and attached image
- [ ] Technician receives email when a task is assigned to them, containing task details and link to Planner
- [ ] Manager receives email when a technician marks a task as complete
- [ ] All emails are delivered within 1 minute of the triggering event
- [ ] Emails contain all relevant information (issue details, task details, timestamps, assignee information)
- [ ] Email delivery failures are logged and system attempts retry
- [ ] All email notifications are tracked/logged in the database

**Priority:** High

**Dependencies:** 
- Email service integration (SMTP or API)
- Microsoft Planner API integration
- FR-001 (Issue Submission)
- FR-004 (Task Assignment)
- FR-006 (Task Completion)

---

### FR-006: Task Completion
**Description:** 
Technicians can mark their assigned tasks as complete within Microsoft Planner, which triggers a notification to the Maintenance Manager.

**User Story:** 
As a **Technician**, I want to **mark tasks as complete once I've resolved the issue** so that **the Manager knows the work is done and can close out the issue**.

**Acceptance Criteria:**
- [ ] Technician can access Microsoft Planner to view assigned tasks
- [ ] Technician can mark a task as complete
- [ ] Task completion status is immediately updated in Planner
- [ ] Task completion triggers email notification to Manager
- [ ] Task completion timestamp is recorded in the database
- [ ] Completed tasks remain visible in Planner history

**Priority:** High

**Dependencies:** 
- Microsoft Planner integration
- FR-004 (Task Assignment)
- FR-005 (Email Notifications)

---

### FR-007: Data Persistence and Tracking
**Description:** 
All issue submissions, task creations, assignments, and completions are stored in a database for tracking, reporting, and future analysis.

**User Story:** 
As a **Maintenance Manager**, I want **all workflow steps tracked in a database** so that **I can analyze patterns, generate reports, and track performance metrics in the future**.

**Acceptance Criteria:**
- [ ] All form submissions are saved to database with timestamp
- [ ] All uploaded images are stored with reference to their associated issue
- [ ] Task creation events are logged with timestamp
- [ ] Task assignments are logged with technician ID and timestamp
- [ ] Task completions are logged with timestamp
- [ ] Bucket moves are logged with timestamp
- [ ] Database schema supports querying by date range, technician, issue type, and status
- [ ] Data is stored in a format compatible with Power BI or React visualization tools

**Priority:** High

**Dependencies:** 
- Database design and implementation
- File storage service for images

---

### FR-008: Image Upload and Storage
**Description:** 
Workers can upload at least one image when submitting an issue to better illustrate the problem.

**User Story:** 
As a **Worker**, I want to **attach a photo of the issue** so that **the Manager and Technician can see exactly what the problem looks like without needing additional explanation**.

**Acceptance Criteria:**
- [ ] Form supports image upload from mobile phone or tablet camera
- [ ] Form supports image upload from device gallery
- [ ] At least one image can be uploaded per issue
- [ ] Supported formats include JPEG, PNG
- [ ] Maximum file size limit is enforced (e.g., 10MB per image)
- [ ] Images are stored securely with unique identifiers
- [ ] Images are accessible to Manager and assigned Technician
- [ ] Image reference is included in email notifications
- [ ] Image is attached to or referenced in the Microsoft Planner task

**Priority:** High

**Dependencies:** 
- File storage service (cloud storage or server)
- FR-001 (Issue Submission)

---

## Non-Functional Requirements

### NFR-001: Performance
- Form submission must complete in less than 3 seconds (excluding image upload time)
- Image upload should complete within 10 seconds for files up to 10MB
- Email notifications must be sent within 1 minute of triggering event
- Database queries for reporting should return results within 5 seconds

### NFR-002: Availability
- System must maintain 99% uptime during factory operating hours
- Scheduled maintenance should occur outside of peak production times

### NFR-003: Mobile Responsiveness
- Form must be fully functional on mobile phones (iOS and Android)
- Form must be fully functional on tablets (iOS and Android)
- QR code scanning must work with standard mobile device cameras
- Interface must be usable on screens as small as 375px width

### NFR-004: Security
- Role-based access control (RBAC) must be implemented for all user roles
- File uploads must be scanned for malware
- Database must use encrypted connections
- Sensitive data must be encrypted at rest
- Authentication required for all system access

### NFR-005: Usability
- Form should be intuitive enough for workers with minimal training
- Interface should support Portuguese language
- Form fields should have clear labels and validation messages
- Error messages should be clear and actionable

### NFR-006: Reliability
- Failed email deliveries must be retried automatically (up to 3 attempts)
- Failed task creations must be retried automatically or flagged for manual intervention
- System must gracefully handle Microsoft Planner API downtime
- Data must not be lost if submission occurs during network interruption

### NFR-007: Data Retention
- All issue and task data must be retained for minimum 2 years
- Database backups must occur daily
- Uploaded images must be retained for minimum 2 years

---

## Technical Requirements

### TR-001: Database
- Relational database (e.g., PostgreSQL, MySQL, SQL Server)
- Schema includes tables for: Issues, Tasks, Users, Assignments, Notifications, Images
- Support for future integration with Power BI or React-based dashboards

### TR-002: Microsoft Planner Integration
- Microsoft Graph API integration for task creation and management
- OAuth 2.0 authentication for Microsoft 365
- Webhook support for real-time task status updates

### TR-003: Email Service
- SMTP server or email API service (e.g., SendGrid, Microsoft 365)
- Support for HTML email templates
- Email delivery tracking and logging

### TR-004: File Storage
- Cloud storage service (e.g., Azure Blob Storage, AWS S3) or local server storage
- Support for image file types (JPEG, PNG)
- Secure file access with signed URLs or access tokens

### TR-005: QR Code Generation
- QR codes must link directly to the issue submission form
- Multiple QR codes can be generated for different factory locations
- QR codes should be printable and scannable from at least 30cm distance

---

## Out of Scope (V1)

- Real-time dashboard for viewing all active issues and tasks
- Mobile app (native iOS/Android) - using web form instead
- Power BI reports and analytics dashboards
- React-based data visualization
- Worker ability to view status of their submitted issues
- Automatic task prioritization or AI-based assignment suggestions
- Integration with existing ERP or maintenance management systems
- SMS notifications
- Multi-language support beyond Portuguese
- Recurring/scheduled maintenance tasks
- Parts inventory management
- Time tracking for task completion
- Technician performance metrics
- Worker feedback on completed tasks

---

## Future Enhancements

- Power BI integration for maintenance analytics and KPI tracking
- React-based dashboard for real-time monitoring
- Worker portal to view status of submitted issues
- Advanced reporting (MTTR, MTBF, issue frequency by machine/area)
- Mobile app for offline issue submission
- Integration with parts inventory system
- Barcode scanning for equipment identification
- Automatic task prioritization based on issue severity or equipment criticality
- Technician scheduling and capacity planning
- Multi-language support
- Integration with existing factory systems (ERP, CMMS)
- Predictive maintenance suggestions based on historical data
- Document attachment support (manuals, procedures)
- Voice-to-text for issue descriptions
