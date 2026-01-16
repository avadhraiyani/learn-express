# React Backend API

A modern backend API built with Express, TypeScript, MongoDB, and JWT authentication.

## Features

- ✅ User Authentication with JWT
- ✅ MongoDB integration with Mongoose
- ✅ Password hashing with bcryptjs
- ✅ TypeScript for type safety
- ✅ CORS enabled for frontend integration
- ✅ RESTful API design

## Prerequisites

- Node.js (v16 or higher)
- MongoDB (local or Atlas)
- pnpm (or npm/yarn)

## Installation

1. Install dependencies:

```bash
pnpm install
```

2. Create `.env.local` file and configure:

```bash
cp .env.example .env.local
```

3. Update `.env.local` with your configuration:

```
MONGODB_URI=mongodb://localhost:27017/react-app
JWT_SECRET=your_secure_jwt_secret_here
JWT_EXPIRE=7d
PORT=5000
NODE_ENV=development
```

## Development

Start the development server:

```bash
pnpm dev
```

The server will run on `http://localhost:5000`

## Build

Build for production:

```bash
pnpm build
```

Start production server:

```bash
pnpm start
```

## API Endpoints

### Authentication

- `POST /api/auth/register` - Register a new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user (requires token)

### Users

- `GET /api/users` - Get all users (protected)
- `GET /api/users/:id` - Get user by ID (protected)
- `PUT /api/users/:id` - Update user (protected)
- `DELETE /api/users/:id` - Delete user (protected)

## Request Examples

### Register

```bash
POST /api/auth/register
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123",
  "firstName": "John",
  "lastName": "Doe"
}
```

### Login

```bash
POST /api/auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123"
}
```

### Protected Request

```bash
GET /api/auth/me
Authorization: Bearer <your_jwt_token>
```

## Project Structure

```
src/
├── config/
│   └── database.ts       # MongoDB configuration
├── controllers/
│   ├── authController.ts # Auth logic
│   └── usersController.ts # Users CRUD logic
├── middlewares/
│   └── auth.ts           # JWT authentication middleware
├── models/
│   └── User.ts           # User schema
├── routes/
│   ├── authRoutes.ts     # Auth routes
│   └── usersRoutes.ts    # Users routes
├── types/
│   └── auth.types.ts     # TypeScript types
├── utils/
│   └── jwt.ts            # JWT utilities
└── index.ts              # Main application file
```

## Environment Variables

| Variable      | Description                | Default                                    |
| ------------- | -------------------------- | ------------------------------------------ |
| `MONGODB_URI` | MongoDB connection string  | `mongodb://localhost:27017/react-app`      |
| `JWT_SECRET`  | Secret key for JWT signing | `your_jwt_secret_key_change_in_production` |
| `JWT_EXPIRE`  | JWT expiration time        | `7d`                                       |
| `PORT`        | Server port                | `5000`                                     |
| `NODE_ENV`    | Environment                | `development`                              |

## Linting

Run ESLint:

```bash
pnpm lint
```

Fix linting issues:

```bash
pnpm lint:fix
```

## Git Repository

Initialize git repository:

```bash
git init
git add .
git commit -m "Initial commit: Backend setup with Express, MongoDB, JWT"
```

## License

MIT

## Support

For issues and questions, please create an issue in the repository.
