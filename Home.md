# Factory Issue Tracker

Full-stack factory maintenance issue tracking system with Trello integration.

## Quick Overview
Workers submit issues via mobile → Manager gets email → Creates task in Trello → Assigns to technician → Task completed → Manager notified

## Tech Stack
- **Frontend:** React
- **Backend:** Java Spring Boot  
- **Database:** PostgreSQL (Railway)
- **Integrations:** Trello API, SendGrid
- **Deployment:** Railway

## Features
✅ Mobile-responsive issue submission (QR code access)  
✅ Image upload for issues  
✅ Automatic Trello task creation  
✅ Email notifications (SendGrid)  
✅ Webhook processing for real-time updates  
✅ JWT authentication with role-based access  

## User Roles
- **Worker:** Submit issues, upload images
- **Manager:** View all issues, create/assign tasks in Trello
- **Technician:** Complete assigned tasks

## Documentation
- [Requirements & Features](Requirements)
- [Setup Instructions](Setup)

## Project Timeline
8 weeks | Solo developer | Portfolio project