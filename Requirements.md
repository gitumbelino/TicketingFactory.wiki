# Requirements

## Problem Statement
Factory workers need to quickly report maintenance issues. Managers need to track and assign work. Technicians need to know what to fix. All without leaving their workstations.

## User Roles & Access

| Role | Can Do |
|------|--------|
| **Worker** | Submit issues, upload images, view own issues |
| **Manager** | View all issues, create tasks in Trello, assign to technicians, receive all notifications |
| **Technician** | View assigned tasks, mark complete, add notes |

## Core Features (MVP)

### 1. Issue Submission
- Mobile-responsive form accessible via QR code
- Workers can select issue type, add description, upload photo
- Saved to PostgreSQL database
- Manager receives email notification (SendGrid)

### 2. Trello Integration
- System automatically creates Trello card when issue submitted
- Card contains issue details and attached image
- Failed API calls retry with exponential backoff
- Trello card ID stored in database

### 3. Task Assignment
- Manager assigns tasks to technicians in Trello
- Technician receives email notification (SendGrid)
- Assignment tracked in database

### 4. Task Completion
- Technician marks task complete in Trello
- Webhook notifies our system
- Manager receives email notification
- Completion tracked in database

### 5. Authentication & Security
- JWT-based authentication
- Role-based access control (Worker, Manager, Technician)
- Passwords hashed with bcrypt
- Protected API endpoints

### 6. Webhook Processing
- System receives real-time updates from Trello
- Processes card assignments and completions
- Triggers email notifications
- All webhook events logged for debugging

## Technical Stack

**Backend:**
- Java Spring Boot (REST API)
- Spring Security (JWT auth)
- PostgreSQL (database)
- SendGrid (email)
- Trello REST API

**Frontend:**
- React
- Mobile-responsive design
- QR code support

**Deployment:**
- Railway (backend + database)
- HTTPS (required for Trello webhooks)

**File Storage:**
- Cloudinary or AWS S3 (images)

## Database Tables

**Users:** id, email, password_hash, role, name  
**Issues:** id, title, description, type, image_url, worker_id, trello_card_id, trello_sync_status, created_at  
**Tasks:** id, issue_id, technician_id, status, trello_card_id, completed_at  
**Webhook_Events:** id, event_type, payload, processed, received_at  

## API Endpoints

**Auth:**
- POST /api/auth/login
- POST /api/auth/register

**Issues:**
- POST /api/issues (submit issue)
- GET /api/issues (list issues)
- GET /api/issues/{id}

**Tasks:**
- POST /api/issues/{id}/create-task (create Trello card)
- GET /api/tasks (list tasks)
- GET /api/tasks/assigned (technician's tasks)

**Webhooks:**
- POST /api/webhooks/trello (receive Trello events)

**Health:**
- GET /api/health
- GET /api/integrations/trello/status

## Out of Scope (V1)
- Analytics dashboards
- SMS notifications  
- Native mobile app
- Power BI integration
- Real-time UI updates
- Multi-language support

## Success Criteria
✅ Workers can submit issues in < 2 minutes  
✅ Managers receive email within 1 minute  
✅ Trello tasks created automatically  
✅ Webhooks process events reliably  
✅ System works on mobile devices  
✅ Deployed and accessible via URL  
✅ 60%+ test coverage