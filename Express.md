# 🚂 Express.js — The Complete Guide

> ⚡ **Fast, minimalist, unopinionated web framework for Node.js**
> The most downloaded Node.js framework · Powers millions of APIs worldwide

---

## 📋 Table of Contents

1. [What is Express.js?](#what-is-expressjs)
2. [Why Express.js?](#why-expressjs)
3. [Installation & Setup](#installation--setup)
4. [Basic Server](#basic-server)
5. [Routing](#routing)
6. [Request & Response Objects](#request--response-objects)
7. [Middleware](#middleware)
8. [Error Handling](#error-handling)
9. [Static Files & Templates](#static-files--templates)
10. [REST API Architecture](#rest-api-architecture)
11. [Database Integration](#database-integration)
12. [Authentication](#authentication)
13. [File Uploads](#file-uploads)
14. [WebSockets](#websockets)
15. [Security Best Practices](#security-best-practices)
16. [Testing Express APIs](#testing-express-apis)
17. [Production Setup](#production-setup)
18. [Best Practices](#best-practices)

---

## 🧠 What is Express.js?

**Express.js** is a minimal, flexible **web application framework for Node.js**. It provides a thin layer of fundamental web application features — routing, middleware, and HTTP utilities — without obscuring Node.js's native features.

> 💡 Express is intentionally minimal. It doesn't dictate project structure or patterns. You compose your application from middleware and routes however you like.

### 🏗️ Express Philosophy
```
Node.js HTTP module:    Low-level, verbose, manual everything
Express.js:             Thin, helpful layer with routing + middleware
Full frameworks:        (Nest.js, Hapi) — More opinionated, more features
```

---

## 🤔 Why Express.js?

| Feature | Benefit |
|---|---|
| ⚡ Minimal Overhead | No magic, full control |
| 🎯 Routing | Clean, flexible route definitions |
| 🔧 Middleware | Composable request/response pipeline |
| 📦 Ecosystem | Thousands of compatible packages |
| 🧪 Easy to Test | Simple to unit and integration test |
| 📖 Massive Docs | Most tutorials use Express |
| 🏢 Battle-Tested | In production since 2010 |
| 🔄 REST & GraphQL | Works with any API architecture |

---

## 🚀 Installation & Setup

```bash
# Initialize Node.js project
mkdir my-express-api && cd my-express-api
npm init -y

# Install Express
npm install express

# Install common dependencies
npm install dotenv cors helmet morgan bcryptjs jsonwebtoken
npm install express-validator express-rate-limit compression

# Dev dependencies
npm install --save-dev nodemon @types/express typescript ts-node

# Project structure
mkdir -p src/{routes,controllers,services,models,middleware,utils,config}
touch src/app.ts src/server.ts .env
```

```json
// package.json scripts
{
  "scripts": {
    "start":  "node dist/server.js",
    "dev":    "nodemon src/server.ts",
    "build":  "tsc",
    "test":   "jest --coverage"
  }
}
```

---

## 🏗️ Basic Server

```typescript
// src/app.ts
import express, { Application, Request, Response, NextFunction } from 'express';
import cors from 'cors';
import helmet from 'helmet';
import morgan from 'morgan';
import compression from 'compression';
import { userRouter } from './routes/users';
import { productRouter } from './routes/products';
import { errorHandler } from './middleware/errorHandler';

const app: Application = express();

// ─── Global Middleware ────────────────────────────────────────────────────────
app.use(helmet());                    // 🛡️ Security headers
app.use(cors({ origin: process.env.ALLOWED_ORIGINS?.split(',') }));
app.use(compression());               // 🗜️ Gzip responses
app.use(morgan('combined'));          // 📝 HTTP request logging
app.use(express.json({ limit: '10mb' }));
app.use(express.urlencoded({ extended: true }));

// ─── Health Check ─────────────────────────────────────────────────────────────
app.get('/health', (req: Request, res: Response) => {
  res.json({
    status: '✅ Healthy',
    uptime: process.uptime(),
    timestamp: new Date().toISOString(),
    environment: process.env.NODE_ENV,
  });
});

// ─── Routes ───────────────────────────────────────────────────────────────────
app.use('/api/v1/users',    userRouter);
app.use('/api/v1/products', productRouter);

// ─── 404 Handler ──────────────────────────────────────────────────────────────
app.use('*', (req: Request, res: Response) => {
  res.status(404).json({
    error: `🔍 Route ${req.method} ${req.originalUrl} not found`,
  });
});

// ─── Global Error Handler ─────────────────────────────────────────────────────
app.use(errorHandler);

export default app;
```

```typescript
// src/server.ts
import app from './app';
import 'dotenv/config';

const PORT = Number(process.env.PORT) || 3000;

const server = app.listen(PORT, () => {
  console.log(`🚀 Server running on http://localhost:${PORT}`);
  console.log(`🌿 Environment: ${process.env.NODE_ENV}`);
});

// ♻️ Graceful shutdown
process.on('SIGTERM', () => {
  console.log('⚠️ SIGTERM received. Shutting down gracefully...');
  server.close(() => {
    console.log('✅ Server closed');
    process.exit(0);
  });
});
```

---

## 🗺️ Routing

```typescript
// src/routes/users.ts
import { Router } from 'express';
import { UserController } from '../controllers/UserController';
import { authenticate } from '../middleware/auth';
import { validateCreateUser } from '../middleware/validators';

const router = Router();
const userCtrl = new UserController();

// 📋 Route Definitions
router.get('/',           authenticate,                   userCtrl.getAll);
router.get('/:id',        authenticate,                   userCtrl.getById);
router.post('/',          validateCreateUser,              userCtrl.create);
router.put('/:id',        authenticate, validateCreateUser, userCtrl.update);
router.patch('/:id',      authenticate,                   userCtrl.partialUpdate);
router.delete('/:id',     authenticate,                   userCtrl.delete);

// 🔗 Nested routes
router.get('/:userId/posts', authenticate, userCtrl.getUserPosts);

export { router as userRouter };
```

### 🔹 Route Parameters & Query Strings
```typescript
router.get('/search', async (req: Request, res: Response) => {
  // 🔍 Query params: /search?q=alice&page=2&limit=10&sort=name
  const {
    q = '',
    page = '1',
    limit = '10',
    sort = 'createdAt',
    order = 'desc',
  } = req.query;

  const users = await UserService.search({
    query: String(q),
    page: parseInt(String(page)),
    limit: parseInt(String(limit)),
    sortBy: String(sort),
    order: String(order) as 'asc' | 'desc',
  });

  res.json({ data: users, meta: { page, limit } });
});

// 🆔 Route params: /users/:id/followers/:followerId
router.get('/:id/followers/:followerId', async (req, res) => {
  const { id, followerId } = req.params;
  // ...
});
```

---

## 📦 Request & Response Objects

```typescript
// 📥 Request Object
app.post('/demo', (req: Request, res: Response) => {
  // Body (JSON/form data)
  const { name, email } = req.body;

  // URL params
  const id = req.params.id;

  // Query string
  const page = req.query.page;

  // Headers
  const auth = req.headers.authorization;
  const userAgent = req.headers['user-agent'];

  // Cookies (needs cookie-parser)
  const token = req.cookies.token;

  // IP Address
  const ip = req.ip;

  // HTTP Method & URL
  console.log(`${req.method} ${req.url}`);

  // 📤 Response Methods
  res.json({ message: 'JSON response' });           // JSON
  res.send('Plain text');                            // Text/HTML
  res.status(201).json({ created: true });           // With status code
  res.sendFile('/path/to/file.pdf');                 // File
  res.download('/path/to/file.pdf', 'report.pdf');  // Force download
  res.redirect('/new-path');                         // Redirect
  res.redirect(301, '/permanent-redirect');          // Permanent redirect

  // Set headers
  res.setHeader('X-Request-Id', generateId());
  res.setHeader('Cache-Control', 'no-cache');

  // Set cookie
  res.cookie('token', jwt, {
    httpOnly: true,
    secure: process.env.NODE_ENV === 'production',
    sameSite: 'lax',
    maxAge: 7 * 24 * 60 * 60 * 1000,  // 7 days
  });

  // Clear cookie
  res.clearCookie('token');
});
```

---

## 🔧 Middleware

```typescript
// 🔐 Authentication middleware
import jwt from 'jsonwebtoken';

export const authenticate = async (
  req: Request,
  res: Response,
  next: NextFunction
) => {
  try {
    const authHeader = req.headers.authorization;
    if (!authHeader?.startsWith('Bearer ')) {
      return res.status(401).json({ error: '🔒 No token provided' });
    }

    const token = authHeader.split(' ')[1];
    const payload = jwt.verify(token, process.env.JWT_SECRET!) as JwtPayload;

    req.user = payload; // Attach user to request
    next();
  } catch (err) {
    res.status(401).json({ error: '🔑 Invalid or expired token' });
  }
};

// 🔑 Role-based authorization
export const authorize = (...roles: string[]) => {
  return (req: Request, res: Response, next: NextFunction) => {
    if (!roles.includes(req.user?.role)) {
      return res.status(403).json({ error: '🚫 Insufficient permissions' });
    }
    next();
  };
};

// ✅ Request validation middleware
import { body, validationResult } from 'express-validator';

export const validateCreateUser = [
  body('name').trim().notEmpty().withMessage('⚠️ Name is required').isLength({ min: 2 }),
  body('email').isEmail().normalizeEmail().withMessage('⚠️ Invalid email'),
  body('password').isLength({ min: 8 }).withMessage('⚠️ Password must be at least 8 characters'),
  (req: Request, res: Response, next: NextFunction) => {
    const errors = validationResult(req);
    if (!errors.isEmpty()) {
      return res.status(400).json({ errors: errors.array() });
    }
    next();
  },
];

// 📝 Request logger
export const requestLogger = (req: Request, res: Response, next: NextFunction) => {
  const start = Date.now();
  res.on('finish', () => {
    const duration = Date.now() - start;
    const color = res.statusCode < 400 ? '\x1b[32m' : '\x1b[31m';
    console.log(`${color}${req.method} ${req.url} ${res.statusCode} ⏱️ ${duration}ms\x1b[0m`);
  });
  next();
};

// 🚦 Rate limiting
import rateLimit from 'express-rate-limit';
export const apiLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 100,
  standardHeaders: true,
  legacyHeaders: false,
  message: { error: '⏱️ Too many requests. Try again in 15 minutes.' },
});
```

---

## 🚨 Error Handling

```typescript
// utils/AppError.ts
export class AppError extends Error {
  constructor(
    public message: string,
    public statusCode: number = 500,
    public isOperational: boolean = true,
  ) {
    super(message);
    Object.setPrototypeOf(this, AppError.prototype);
  }
}

// utils/asyncHandler.ts
export const asyncHandler = (
  fn: (req: Request, res: Response, next: NextFunction) => Promise<any>
) => {
  return (req: Request, res: Response, next: NextFunction) => {
    fn(req, res, next).catch(next);
  };
};

// middleware/errorHandler.ts
export const errorHandler = (
  err: Error | AppError,
  req: Request,
  res: Response,
  next: NextFunction,
) => {
  const isDev = process.env.NODE_ENV === 'development';

  // Known operational errors
  if (err instanceof AppError) {
    return res.status(err.statusCode).json({
      error: err.message,
      ...(isDev && { stack: err.stack }),
    });
  }

  // Mongoose validation error
  if (err.name === 'ValidationError') {
    return res.status(400).json({ error: '⚠️ Validation failed', details: err.message });
  }

  // JWT errors
  if (err.name === 'JsonWebTokenError') {
    return res.status(401).json({ error: '🔑 Invalid token' });
  }
  if (err.name === 'TokenExpiredError') {
    return res.status(401).json({ error: '⏰ Token expired' });
  }

  // Unknown errors — don't leak details
  console.error('💥 Unknown error:', err);
  res.status(500).json({
    error: '💥 Internal server error',
    ...(isDev && { stack: err.stack }),
  });
};

// Using asyncHandler in routes
router.get('/:id', asyncHandler(async (req, res) => {
  const user = await UserService.findById(req.params.id);
  if (!user) throw new AppError('👤 User not found', 404);
  res.json({ data: user });
}));
```

---

## 🏗️ REST API Architecture

```typescript
// controllers/UserController.ts
import { Request, Response } from 'express';
import { UserService } from '../services/UserService';
import { asyncHandler } from '../utils/asyncHandler';
import { AppError } from '../utils/AppError';

export class UserController {
  getAll = asyncHandler(async (req: Request, res: Response) => {
    const { page = 1, limit = 10 } = req.query;
    const result = await UserService.findAll({
      page: Number(page),
      limit: Number(limit),
    });
    res.json({ success: true, ...result });
  });

  getById = asyncHandler(async (req: Request, res: Response) => {
    const user = await UserService.findById(req.params.id);
    if (!user) throw new AppError('👤 User not found', 404);
    res.json({ success: true, data: user });
  });

  create = asyncHandler(async (req: Request, res: Response) => {
    const user = await UserService.create(req.body);
    res.status(201).json({ success: true, data: user });
  });

  update = asyncHandler(async (req: Request, res: Response) => {
    const user = await UserService.update(req.params.id, req.body);
    if (!user) throw new AppError('👤 User not found', 404);
    res.json({ success: true, data: user });
  });

  delete = asyncHandler(async (req: Request, res: Response) => {
    await UserService.delete(req.params.id);
    res.status(204).send();
  });
}
```

---

## 🗄️ Database Integration

```typescript
// config/database.ts (MongoDB + Mongoose)
import mongoose from 'mongoose';

export async function connectDB(): Promise<void> {
  try {
    await mongoose.connect(process.env.MONGODB_URI!);
    console.log('✅ MongoDB connected');

    mongoose.connection.on('error', (err) => {
      console.error('❌ MongoDB error:', err);
    });

    mongoose.connection.on('disconnected', () => {
      console.warn('⚠️ MongoDB disconnected. Reconnecting...');
    });
  } catch (err) {
    console.error('❌ Failed to connect to MongoDB:', err);
    process.exit(1);
  }
}

// models/User.ts
import { Schema, model, Document } from 'mongoose';
import bcrypt from 'bcryptjs';

export interface IUser extends Document {
  name: string;
  email: string;
  password: string;
  role: 'user' | 'admin';
  comparePassword(password: string): Promise<boolean>;
}

const userSchema = new Schema<IUser>({
  name:  { type: String, required: true, trim: true },
  email: { type: String, required: true, unique: true, lowercase: true },
  password: { type: String, required: true, select: false }, // Hidden by default
  role: { type: String, enum: ['user', 'admin'], default: 'user' },
}, { timestamps: true });

userSchema.pre('save', async function (next) {
  if (this.isModified('password')) {
    this.password = await bcrypt.hash(this.password, 12);
  }
  next();
});

userSchema.methods.comparePassword = async function (password: string): Promise<boolean> {
  return bcrypt.compare(password, this.password);
};

export const User = model<IUser>('User', userSchema);
```

---

## 🔐 Authentication

```typescript
// routes/auth.ts
import { Router } from 'express';
import jwt from 'jsonwebtoken';
import { User } from '../models/User';
import { asyncHandler } from '../utils/asyncHandler';
import { AppError } from '../utils/AppError';

const router = Router();

// 🔑 Register
router.post('/register', asyncHandler(async (req, res) => {
  const { name, email, password } = req.body;

  const exists = await User.findOne({ email });
  if (exists) throw new AppError('📧 Email already registered', 409);

  const user = await User.create({ name, email, password });

  const token = jwt.sign({ id: user._id, role: user.role }, process.env.JWT_SECRET!, {
    expiresIn: process.env.JWT_EXPIRES_IN || '7d',
  });

  res.status(201).json({
    success: true,
    token,
    user: { id: user._id, name: user.name, email: user.email, role: user.role },
  });
}));

// 🔐 Login
router.post('/login', asyncHandler(async (req, res) => {
  const { email, password } = req.body;

  const user = await User.findOne({ email }).select('+password');
  if (!user || !(await user.comparePassword(password))) {
    throw new AppError('❌ Invalid email or password', 401);
  }

  const token = jwt.sign({ id: user._id, role: user.role }, process.env.JWT_SECRET!, {
    expiresIn: '7d',
  });

  res.cookie('token', token, {
    httpOnly: true,
    secure: process.env.NODE_ENV === 'production',
    maxAge: 7 * 24 * 60 * 60 * 1000,
  });

  res.json({ success: true, token });
}));

export { router as authRouter };
```

---

## 📁 File Uploads

```bash
npm install multer @types/multer
npm install @aws-sdk/client-s3  # For S3 uploads
```

```typescript
import multer from 'multer';
import path from 'path';
import { v4 as uuid } from 'uuid';

// 💾 Local storage
const storage = multer.diskStorage({
  destination: 'uploads/',
  filename: (req, file, cb) => {
    const ext = path.extname(file.originalname);
    cb(null, `${uuid()}${ext}`);
  },
});

// 🔍 File filter
const fileFilter = (req: Request, file: Express.Multer.File, cb: multer.FileFilterCallback) => {
  const allowed = ['image/jpeg', 'image/png', 'image/webp', 'image/gif'];
  if (allowed.includes(file.mimetype)) cb(null, true);
  else cb(new AppError('⚠️ Only image files allowed', 400));
};

const upload = multer({
  storage,
  fileFilter,
  limits: { fileSize: 5 * 1024 * 1024 }, // 5MB max
});

// Routes
router.post('/avatar',  upload.single('avatar'),   uploadAvatar);
router.post('/gallery', upload.array('photos', 10), uploadGallery);
router.post('/profile', upload.fields([
  { name: 'avatar', maxCount: 1 },
  { name: 'cover', maxCount: 1 },
]), uploadProfile);
```

---

## 🧪 Testing Express APIs

```typescript
// tests/users.test.ts
import request from 'supertest';
import app from '../src/app';
import { connectDB, disconnectDB } from '../src/config/database';

describe('🧪 Users API', () => {
  beforeAll(() => connectDB());
  afterAll(() => disconnectDB());

  let authToken: string;

  beforeEach(async () => {
    // Login and get token
    const res = await request(app)
      .post('/api/v1/auth/login')
      .send({ email: 'admin@test.com', password: 'password123' });
    authToken = res.body.token;
  });

  describe('GET /api/v1/users', () => {
    it('✅ returns 200 with user list', async () => {
      const res = await request(app)
        .get('/api/v1/users')
        .set('Authorization', `Bearer ${authToken}`);

      expect(res.status).toBe(200);
      expect(res.body.success).toBe(true);
      expect(Array.isArray(res.body.data)).toBe(true);
    });

    it('❌ returns 401 without token', async () => {
      const res = await request(app).get('/api/v1/users');
      expect(res.status).toBe(401);
    });
  });

  describe('POST /api/v1/users', () => {
    it('✅ creates a user with valid data', async () => {
      const res = await request(app)
        .post('/api/v1/users')
        .send({ name: 'Alice', email: 'alice@test.com', password: 'password123' });

      expect(res.status).toBe(201);
      expect(res.body.data).toHaveProperty('id');
    });
  });
});
```

---

## 🚀 Production Setup

```typescript
// Clustering for multi-core usage
import cluster from 'cluster';
import os from 'os';

if (cluster.isPrimary) {
  const numCPUs = os.cpus().length;
  console.log(`🚀 Primary process ${process.pid}. Forking ${numCPUs} workers...`);
  for (let i = 0; i < numCPUs; i++) cluster.fork();
  cluster.on('exit', (worker) => {
    console.log(`⚠️ Worker ${worker.process.pid} died. Restarting...`);
    cluster.fork();
  });
} else {
  require('./app');
  console.log(`👷 Worker ${process.pid} started`);
}
```

---

## ✅ Best Practices

| 🏆 Practice | 📖 Description |
|---|---|
| 🏗️ MVC Architecture | Separate routes, controllers, services, models |
| 🔧 `asyncHandler` | Wrap all async routes to catch errors |
| 🚨 Global error handler | Centralize all error responses |
| 🛡️ Helmet | Always use security headers |
| 🚦 Rate limiting | Protect APIs from abuse |
| ✅ Validation | Validate ALL input before processing |
| 🌿 Environment vars | Use `.env` with validation on startup |
| 📝 Logging | Log requests, errors, and important events |
| 🧪 Integration tests | Test routes with Supertest |
| 🔐 Parameterized queries | Prevent SQL injection |

---

## 📚 Learning Resources

- 🌐 [Express.js Docs](https://expressjs.com) — Official documentation
- 📖 [Node.js Best Practices](https://github.com/goldbergyoni/nodebestpractices) — GitHub gold mine
- 📺 YouTube: Traversy Media, Fireship, Academind
- 📖 "Node.js Design Patterns" by Mario Casciaro

---

> 💡 **Pro Tip:** As your app grows, consider migrating to **NestJS** — it's built on Express but adds TypeScript decorators, dependency injection, and a module system that scales much better for large teams.

> 🚀 **Next Steps:** Build a complete REST API with Express + MongoDB (or PostgreSQL), add JWT auth, write integration tests with Supertest, and deploy with Docker.

---
*🚂 Express.js — Minimal. Flexible. Powerful. The backbone of Node.js APIs.*
