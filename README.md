# TaskFlow Backend

A robust RESTful API built with Spring Boot for the TaskFlow task management application. Features JWT authentication, secure password encryption, and complete CRUD operations for task management.

## 🚀 Live Demo

- **Backend API:** [https://taskflow-backend-production-b809.up.railway.app](https://taskflow-backend-production-b809.up.railway.app)
- **Frontend:** [https://taskflow-frontend-coral.vercel.app](https://taskflow-frontend-coral.vercel.app)

## 🛠️ Tech Stack

- **Framework:** Spring Boot 3.5.11
- **Language:** Java 17
- **Database:** MySQL 8.0
- **Security:** Spring Security + JWT
- **Build Tool:** Maven
- **Deployment:** Railway

## ✨ Features

- **User Authentication**
  - Secure registration with BCrypt password encryption
  - JWT-based stateless authentication
  - 24-hour token expiration

- **Task Management**
  - Create, Read, Update, Delete operations
  - Task status tracking (TODO, IN_PROGRESS, DONE)
  - Priority levels (LOW, MEDIUM, HIGH)
  - User-specific task filtering

- **Security**
  - Password encryption with BCrypt
  - JWT token-based authorization
  - Protected API endpoints
  - CORS configuration for frontend integration

## 📋 API Endpoints

### Authentication
```
POST   /api/auth/register  - Register new user
POST   /api/auth/login     - Login user (returns JWT token)
GET    /api/auth/test      - Test endpoint
```

### Tasks (Requires JWT Token)
```
POST   /api/tasks/user/{userId}              - Create new task
GET    /api/tasks/user/{userId}              - Get all user tasks
GET    /api/tasks/user/{userId}/status/{status} - Filter tasks by status
GET    /api/tasks/{taskId}                   - Get single task
PUT    /api/tasks/{taskId}                   - Update task
DELETE /api/tasks/{taskId}                   - Delete task
```

## 🔧 Local Setup

### Prerequisites
- Java 17 or higher
- Maven 3.6+
- MySQL 8.0
- Git

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/RamBhole/taskflow-backend.git
cd taskflow-backend
```

2. **Configure Database**

Create a MySQL database:
```sql
CREATE DATABASE taskflow_db;
```

Update `src/main/resources/application.properties`:
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/taskflow_db
spring.datasource.username=YOUR_USERNAME
spring.datasource.password=YOUR_PASSWORD
```

3. **Build and Run**
```bash
mvn clean install
mvn spring-boot:run
```

The API will start on `http://localhost:8080`

## 📦 Project Structure
```
src/main/java/com/taskflow/taskflow/
├── config/          # Security & CORS configuration
├── controller/      # REST API endpoints
├── filter/          # JWT authentication filter
├── model/           # Entity classes (User, Task)
├── repository/      # Data access layer
├── service/         # Business logic
└── util/            # JWT utility class
```

## 🧪 Testing

Test the API using Postman:

1. **Register User**
```json
POST /api/auth/register
{
  "name": "Test User",
  "email": "test@example.com",
  "password": "password123"
}
```

2. **Login**
```json
POST /api/auth/login
{
  "email": "test@example.com",
  "password": "password123"
}
```

3. **Create Task** (Add JWT token in Authorization header)
```json
POST /api/tasks/user/1
Authorization: Bearer YOUR_JWT_TOKEN

{
  "title": "Sample Task",
  "description": "Task description",
  "status": "TODO",
  "priority": "HIGH"
}
```

## 🌐 Deployment

### Railway Deployment

1. Push code to GitHub
2. Connect Railway to your GitHub repository
3. Add MySQL database service
4. Configure environment variables:
   - `DATABASE_URL`
   - `DB_USERNAME`
   - `DB_PASSWORD`
   - `ALLOWED_ORIGINS`
5. Deploy!

## 🔐 Environment Variables
```properties
DATABASE_URL=jdbc:mysql://[host]:[port]/[database]
DB_USERNAME=your_db_username
DB_PASSWORD=your_db_password
ALLOWED_ORIGINS=http://localhost:3000,https://your-frontend-url.vercel.app
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

**Ram Bhole**

- GitHub: [@RamBhole](https://github.com/RamBhole)
- LinkedIn: [Ram Bhole](https://linkedin.com/in/ram-bhole623)
- Portfolio: [rambhole-portfolio.netlify.app](https://rambhole-portfolio.netlify.app)

## 🙏 Acknowledgments

- Spring Boot Documentation
- Railway Platform
- JWT.io

---

**Frontend Repository:** [taskflow-frontend](https://github.com/RamBhole/taskflow-frontend)
