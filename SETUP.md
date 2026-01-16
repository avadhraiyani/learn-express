# Backend API Configuration Guide

## Quick Start

### 1. Install Dependencies

```bash
pnpm install
```

### 2. Set Up Environment Variables

Create `.env.local` file in the root directory:

```bash
cp .env.example .env.local
```

Edit `.env.local`:

```
MONGODB_URI=mongodb://localhost:27017/react-app
JWT_SECRET=your_very_secure_jwt_secret_key_here_change_in_production
JWT_EXPIRE=7d
PORT=5000
NODE_ENV=development
```

### 3. Start Development Server

```bash
pnpm dev
```

Server will run at `http://localhost:5000`

---

## MongoDB Setup

### Local MongoDB

1. Install MongoDB Community Edition
2. Start MongoDB service
3. Connection string: `mongodb://localhost:27017/react-app`

### MongoDB Atlas (Cloud)

1. Create account at https://www.mongodb.com/cloud/atlas
2. Create a cluster
3. Get connection string
4. Update `MONGODB_URI` in `.env.local`

Example Atlas connection:

```
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/react-app?retryWrites=true&w=majority
```

---

## API Documentation

### Base URL

```
http://localhost:5000/api
```

### Authentication Endpoints

#### Register User

```http
POST /auth/register
Content-Type: application/json

{
  "email": "newuser@example.com",
  "password": "securePassword123",
  "firstName": "John",
  "lastName": "Doe"
}

Response (201):
{
  "success": true,
  "message": "User registered successfully",
  "data": {
    "user": {
      "_id": "...",
      "email": "newuser@example.com",
      "firstName": "John",
      "lastName": "Doe",
      "createdAt": "2026-01-09T..."
    },
    "token": "eyJhbGciOiJIUzI1NiIs..."
  }
}
```

#### Login User

```http
POST /auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "securePassword123"
}

Response (200):
{
  "success": true,
  "message": "Login successful",
  "data": {
    "user": {...},
    "token": "eyJhbGciOiJIUzI1NiIs..."
  }
}
```

#### Get Current User

```http
GET /auth/me
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...

Response (200):
{
  "success": true,
  "message": "User found",
  "data": {
    "_id": "...",
    "email": "user@example.com",
    "firstName": "John",
    "lastName": "Doe"
  }
}
```

### Users Endpoints (Protected - Requires Token)

#### Get All Users

```http
GET /users
Authorization: Bearer <token>
```

#### Get User by ID

```http
GET /users/:id
Authorization: Bearer <token>
```

#### Update User

```http
PUT /users/:id
Authorization: Bearer <token>
Content-Type: application/json

{
  "firstName": "Jane",
  "lastName": "Smith",
  "email": "jane@example.com"
}
```

#### Delete User

```http
DELETE /users/:id
Authorization: Bearer <token>
```

---

## Frontend Integration

### Update API Base URL

In your React frontend, update the API service:

```typescript
// services/api/baseApi.ts
const API_BASE_URL = "http://localhost:5000/api";

// Or use environment variable
const API_BASE_URL =
  import.meta.env.VITE_API_URL || "http://localhost:5000/api";
```

### Add to Frontend `.env.local`

```
VITE_API_URL=http://localhost:5000/api
```

### Example API Call

```typescript
const login = async (email: string, password: string) => {
  const response = await fetch(`${API_BASE_URL}/auth/login`, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
    },
    body: JSON.stringify({ email, password }),
  });
  return response.json();
};
```

---

## Development Scripts

```bash
# Start development server (with hot reload)
pnpm dev

# Build for production
pnpm build

# Start production server
pnpm start

# Run linter
pnpm lint

# Fix linting issues
pnpm lint:fix
```

---

## Project Structure Explanation

```
src/
├── config/
│   └── database.ts              # MongoDB connection setup
├── controllers/
│   ├── authController.ts        # Authentication logic (register, login, get user)
│   └── usersController.ts       # User CRUD operations
├── middlewares/
│   └── auth.ts                  # JWT verification middleware
├── models/
│   └── User.ts                  # MongoDB User schema with password hashing
├── routes/
│   ├── authRoutes.ts            # Auth endpoints
│   └── usersRoutes.ts           # User endpoints
├── types/
│   └── auth.types.ts            # TypeScript interfaces
├── utils/
│   └── jwt.ts                   # JWT token generation and verification
└── index.ts                     # Express app setup
```

---

## Security Best Practices

1. **JWT Secret**: Change `JWT_SECRET` in production to a strong random string
2. **Password Hashing**: Passwords are automatically hashed with bcryptjs
3. **CORS**: Configure CORS properly for your frontend domain:
   ```typescript
   app.use(
     cors({
       origin: process.env.FRONTEND_URL || "http://localhost:5173",
     })
   );
   ```
4. **Environment Variables**: Never commit `.env.local` to git
5. **HTTPS**: Use HTTPS in production
6. **Token Expiry**: Set appropriate token expiration times

---

## Troubleshooting

### MongoDB Connection Error

- Ensure MongoDB is running
- Check `MONGODB_URI` in `.env.local`
- Verify MongoDB credentials

### JWT Token Errors

- Token might be expired
- Verify token is sent in `Authorization: Bearer <token>` format
- Check `JWT_SECRET` matches between server instances

### CORS Errors

- Frontend and backend must have matching origin
- Update `cors()` configuration in `src/index.ts`

### Port Already in Use

- Change `PORT` in `.env.local`
- Or kill process using port 5000

---

## Next Steps

1. ✅ Backend is running and ready for API calls
2. Update your React frontend to call these endpoints
3. Store JWT token in localStorage or sessionStorage
4. Add token to Authorization header for protected requests
5. Implement user state management (Redux, Zustand, etc.)

---

For more information, see [README.md](./README.md)
