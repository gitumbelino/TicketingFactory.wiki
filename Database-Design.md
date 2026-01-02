# Database Design

## Entity Relationship Diagram
[Insert ER diagram image here]

## Tables

### Users
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | BIGINT | PRIMARY KEY, AUTO_INCREMENT | Unique identifier |
| name | VARCHAR(100) | NOT NULL | User full name |
| email | VARCHAR(255) | UNIQUE, NOT NULL | User email |
| role | ENUM | NOT NULL | WORKER, MANAGER, TECHNICIAN |
| created_at | TIMESTAMP | DEFAULT NOW() | Creation timestamp |

---

### Issues
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| [Fill in your columns] | | | |

---

### Tasks
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| [Fill in your columns] | | | |

---

### StatusHistory
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| [Fill in your columns] | | | |

---

### Attachments
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| [Fill in your columns] | | | |

## Relationships
- Users (1) → Issues (Many)
- Issues (1) → Tasks (1)
- Tasks (1) → StatusHistory (Many)
- Issues (1) → Attachments (Many)

## Sample Data
[Provide example records for each table]