# Setup Instructions

## Prerequisites
- Java 17+
- Node.js 18+
- PostgreSQL 14+
- Maven or Gradle

## External Services Setup

### 1. Trello
1. Go to https://trello.com/app-key
2. Copy your API Key
3. Generate a Token (click the token link)
4. Create a board and get Board ID from URL
5. Note the List IDs for your workflow

### 2. SendGrid
1. Sign up at https://sendgrid.com
2. Create API key in Settings → API Keys
3. Save the key (you only see it once)

### 3. Railway (Deployment)
1. Sign up at https://railway.app
2. Create new project
3. Add PostgreSQL database
4. Note the connection string

### 4. Cloudinary (Image Storage)
1. Sign up at https://cloudinary.com
2. Get Cloud Name, API Key, API Secret from dashboard

## Local Development Setup

### Backend

1. Clone repository
```bash
git clone <your-repo>
cd backend
```

2. Create `application.properties`
```properties
# Database
spring.datasource.url=jdbc:postgresql://localhost:5432/factory_tracker
spring.datasource.username=your_username
spring.datasource.password=your_password

# Trello
trello.api.key=your_trello_api_key
trello.api.token=your_trello_token
trello.board.id=your_board_id
trello.list.backlog.id=your_backlog_list_id
trello.list.completed.id=your_completed_list_id

# SendGrid
sendgrid.api.key=your_sendgrid_api_key
sendgrid.from.email=noreply@yourapp.com

# Cloudinary
cloudinary.cloud.name=your_cloud_name
cloudinary.api.key=your_api_key
cloudinary.api.secret=your_api_secret

# JWT
jwt.secret=your-secret-key-change-in-production
jwt.expiration=86400000
```

3. Run application
```bash
./mvnw spring-boot:run
```

Backend runs at http://localhost:8080

### Frontend

1. Navigate to frontend
```bash
cd frontend
```

2. Install dependencies
```bash
npm install
```

3. Create `.env`
```
REACT_APP_API_URL=http://localhost:8080/api
```

4. Run development server
```bash
npm start
```

Frontend runs at http://localhost:3000

## Database Setup

Run migrations (or use JPA auto-create for development):
```sql
-- See backend/src/main/resources/schema.sql
```

## Trello Webhook Setup

After deploying to Railway (with HTTPS):
```bash
curl -X POST "https://api.trello.com/1/tokens/YOUR_TOKEN/webhooks" \
  -d "key=YOUR_API_KEY" \
  -d "callbackURL=https://your-app.railway.app/api/webhooks/trello" \
  -d "idModel=YOUR_BOARD_ID"
```

## Testing

### Backend Tests
```bash
./mvnw test
```

### Frontend Tests
```bash
npm test
```

## Deployment (Railway)

1. Push code to GitHub
2. Connect Railway to your repository
3. Add environment variables in Railway dashboard
4. Deploy automatically on push

## Troubleshooting

**Trello webhooks not working?**
- Ensure HTTPS is enabled
- Check webhook registration: `GET https://api.trello.com/1/tokens/YOUR_TOKEN/webhooks?key=YOUR_API_KEY`
- Check Railway logs

**SendGrid emails not sending?**
- Verify API key
- Check sender email is verified
- Check Railway logs for errors

**Database connection failed?**
- Verify Railway PostgreSQL connection string
- Check if database is running locally (for local dev)