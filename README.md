# Backend API Project - Intern Assignment

REST API with JWT authentication and role-based access for PrimeTrade Backend Developer Intern position.

## Step 1: Setup

Install MongoDB and create database
```bash
# Install MongoDB
# Create .env file with:
MONGODB_URI=mongodb://localhost:27017/backend-api
JWT_SECRET=your-secret-key
PORT=5000
```

## Step 2: Install and Start

```bash
npm install
cd frontend && npm install && cd ..
npm run dev
# In another terminal: cd frontend && npm start
```

## Step 3: Demo Scenarios

Open browser: http://localhost:3000

### 3.1: Normal Registration & Login
```
Username: john_doe
Email: john@example.com
Password: securePassword123
```
Result: ✅ Registration successful, ✅ Login successful

### 3.2: Admin Access
Register with admin role or use existing admin
Access protected dashboard with JWT token
Result: ✅ Admin features available

### 3.3: CRUD Operations
Create, Read, Update, Delete tasks/products
Result: ✅ All operations working with proper validation

### 3.4: Security Test
Invalid input attempts
Result: ❌ Properly rejected with error messages

## 📡 API Endpoints

- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `GET /api/tasks` - Get tasks (JWT required)
- `POST /api/tasks` - Create task (JWT required)
- `PUT /api/tasks/:id` - Update task (JWT required)
- `DELETE /api/tasks/:id` - Delete task (JWT required)
