# 🟢 Node.js — The Complete Guide

> ⚡ **JavaScript on the server — fast, event-driven, non-blocking I/O**
> Built on Chrome's V8 engine · Powers millions of production servers worldwide

---

## 📋 Table of Contents

1. [What is Node.js?](#what-is-nodejs)
2. [Why Node.js?](#why-nodejs)
3. [Installation & Setup](#installation--setup)
4. [How Node.js Works](#how-nodejs-works)
5. [Core Modules](#core-modules)
6. [NPM & Package Management](#npm--package-management)
7. [File System](#file-system)
8. [HTTP Server](#http-server)
9. [Express.js Framework](#expressjs-framework)
10. [REST API Design](#rest-api-design)
11. [Middleware](#middleware)
12. [Database Integration](#database-integration)
13. [Authentication & Security](#authentication--security)
14. [Async Patterns](#async-patterns)
15. [Error Handling](#error-handling)
16. [Environment Variables](#environment-variables)
17. [Streams & Buffers](#streams--buffers)
18. [Testing Node.js](#testing-nodejs)
19. [Deployment](#deployment)
20. [Best Practices](#best-practices)

---

## 🧠 What is Node.js?

**Node.js** is a **JavaScript runtime environment** built on Chrome's **V8 engine**. It allows you to run JavaScript code **outside the browser** — on the server, your local machine, or in the cloud.

> 💡 Before Node.js (2009), JavaScript only ran in browsers. Node.js brought JavaScript to the server, making it a universal language for the entire stack.

### 🏗️ Key Characteristics
```
⚡ Non-blocking I/O    → Handles thousands of concurrent requests
🔄 Event-driven        → Uses callbacks, promises, and events
🧵 Single-threaded     → One thread, event loop handles concurrency
📦 NPM Ecosystem       → 2M+ packages available
🔁 Same language       → JavaScript everywhere (front + back)
```

---

## 🤔 Why Node.js?

| Feature | Benefit |
|---|---|
| ⚡ High Performance | V8 engine + non-blocking I/O = very fast |
| 🔁 Full-stack JS | One language for frontend and backend |
| 📦 NPM Ecosystem | The world's largest package registry |
| 🔄 Real-time Ready | Perfect for chat, streaming, live apps |
| 🌐 Microservices | Lightweight, great for distributed systems |
| 🏢 Industry Proven | Netflix, LinkedIn, PayPal, NASA use it |
| 🛠️ Rich Tooling | Webpack, ESLint, Prettier all run on Node |

---

## 🚀 Installation & Setup

```bash
# Download from nodejs.org, or use a version manager

# 🔥 Recommended: Use NVM (Node Version Manager)
# Windows: https://github.com/coreybutler/nvm-windows
# Mac/Linux:
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash

# Install latest LTS version
nvm install --lts
nvm use --lts

# Verify installation
node --version    # e.g., v20.11.0
npm --version     # e.g., 10.2.4

# Create a simple script
echo "console.log('🟢 Node.js is running!')" > hello.js
node hello.js
```

---

## ⚙️ How Node.js Works

```
📥 Request 1  ──┐
📥 Request 2  ──┤──→  📋 Event Queue  ──→  🔄 Event Loop
📥 Request 3  ──┘                              │
                                               ↓
                              ┌─── 🧵 Thread Pool (libuv) ───┐
                              │  File I/O  DB  Network  Timer │
                              └───────────────────────────────┘
                                               │
                                    📤 Callbacks/Promises
```

> 💡 Node.js doesn't create a new thread per request. Instead, the **event loop** manages all concurrent operations — making it extremely memory-efficient.

---

## 📦 Core Modules

Built-in modules — no installation needed.

```javascript
// 🗂️ path — File path utilities
const path = require('path');
path.join('/users', 'alice', 'docs');   // /users/alice/docs
path.resolve('src', 'index.js');         // Absolute path
path.extname('image.png');               // .png
path.basename('/path/to/file.txt');      // file.txt
path.dirname('/path/to/file.txt');       // /path/to

// 📂 fs — File System
const fs = require('fs');
const { promises: fsp } = require('fs'); // Async version

// 🌐 http — HTTP server
const http = require('http');

// 🌍 os — Operating system info
const os = require('os');
os.platform();     // 'win32', 'linux', 'darwin'
os.cpus().length;  // Number of CPU cores
os.freemem();      // Free memory in bytes

// 🔐 crypto — Cryptographic utilities
const crypto = require('crypto');
crypto.randomBytes(32).toString('hex'); // Random token

// 🌊 stream — Stream handling
const { Readable, Writable } = require('stream');

// ⚙️ process — Current Node.js process
process.env.NODE_ENV;  // Environment
process.argv;           // Command-line arguments
process.exit(0);        // Exit with code 0
process.cwd();          // Current working directory
```

---

## 📦 NPM & Package Management

```bash
# Initialize a new project
npm init -y

# Install a package
npm install express                    # 🔧 Production dependency
npm install --save-dev nodemon jest    # 🧪 Dev dependency
npm install -g typescript              # 🌐 Global install

# Install all dependencies (from package.json)
npm install

# Update packages
npm update
npm outdated   # Check for outdated packages

# Remove a package
npm uninstall express

# Scripts in package.json
```

```json
{
  "name": "my-node-app",
  "version": "1.0.0",
  "scripts": {
    "start":   "node src/index.js",
    "dev":     "nodemon src/index.js",
    "test":    "jest --coverage",
    "lint":    "eslint src/",
    "build":   "tsc"
  },
  "dependencies": {
    "express": "^4.18.2",
    "dotenv":  "^16.3.1"
  },
  "devDependencies": {
    "nodemon": "^3.0.2",
    "jest":    "^29.7.0"
  }
}
```

---

## 📂 File System

```javascript
const { promises: fs } = require('fs');
const path = require('path');

// 📖 Read a file
async function readConfig() {
  const content = await fs.readFile('./config.json', 'utf-8');
  return JSON.parse(content);
}

// ✍️ Write a file
async function saveData(data) {
  await fs.writeFile('./data.json', JSON.stringify(data, null, 2), 'utf-8');
  console.log('✅ Data saved!');
}

// 📋 Append to a file
async function appendLog(message) {
  const timestamp = new Date().toISOString();
  await fs.appendFile('./app.log', `[${timestamp}] ${message}\n`);
}

// 📁 List directory contents
async function listDir(dirPath) {
  const entries = await fs.readdir(dirPath, { withFileTypes: true });
  entries.forEach(entry => {
    const icon = entry.isDirectory() ? '📁' : '📄';
    console.log(`${icon} ${entry.name}`);
  });
}

// 🗑️ Delete a file
async function deleteFile(filePath) {
  await fs.unlink(filePath);
  console.log(`🗑️ Deleted: ${filePath}`);
}

// 📊 Get file info
async function getFileInfo(filePath) {
  const stats = await fs.stat(filePath);
  return {
    size:     `${(stats.size / 1024).toFixed(2)} KB`,
    created:  stats.birthtime,
    modified: stats.mtime,
    isFile:   stats.isFile(),
  };
}
```

---

## 🌐 HTTP Server

```javascript
const http = require('http');
const url = require('url');

const server = http.createServer((req, res) => {
  const parsedUrl = url.parse(req.url, true);
  const pathname = parsedUrl.pathname;
  const method = req.method;

  // 🔧 Set response headers
  res.setHeader('Content-Type', 'application/json');
  res.setHeader('Access-Control-Allow-Origin', '*');

  // 🗺️ Simple routing
  if (pathname === '/' && method === 'GET') {
    res.writeHead(200);
    res.end(JSON.stringify({ message: '🟢 Server is running!' }));
  } else if (pathname === '/health' && method === 'GET') {
    res.writeHead(200);
    res.end(JSON.stringify({ status: 'healthy', uptime: process.uptime() }));
  } else {
    res.writeHead(404);
    res.end(JSON.stringify({ error: '🔍 Route not found' }));
  }
});

const PORT = process.env.PORT || 3000;
server.listen(PORT, () => {
  console.log(`🚀 Server running at http://localhost:${PORT}`);
});
```

---

## ⚡ Express.js Framework

Express is the most popular Node.js web framework.

```bash
npm install express
npm install --save-dev @types/express  # For TypeScript
```

### 🏗️ Basic Express App
```javascript
const express = require('express');
const app = express();

// 🔧 Global middleware
app.use(express.json());                        // Parse JSON bodies
app.use(express.urlencoded({ extended: true })); // Parse URL-encoded bodies
app.use(express.static('public'));               // Serve static files

// 🗺️ Routes
app.get('/', (req, res) => {
  res.json({ message: '👋 Hello from Express!' });
});

// 🔗 Route with parameter
app.get('/users/:id', async (req, res) => {
  const { id } = req.params;
  const { include } = req.query;

  const user = await User.findById(id);
  if (!user) return res.status(404).json({ error: '👤 User not found' });

  res.json({ user });
});

// 📮 POST route
app.post('/users', async (req, res) => {
  const { name, email } = req.body;
  const newUser = await User.create({ name, email });
  res.status(201).json({ user: newUser });
});

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => console.log(`🚀 Express running on port ${PORT}`));
```

---

## 🏗️ REST API Design

```javascript
// routes/products.js
const express = require('express');
const router = express.Router();

// GET  /api/products         → Get all products
// GET  /api/products/:id     → Get single product
// POST /api/products         → Create product
// PUT  /api/products/:id     → Replace product
// PATCH /api/products/:id    → Update product fields
// DELETE /api/products/:id   → Delete product

router.get('/', async (req, res) => {
  const { page = 1, limit = 10, sort = 'createdAt', order = 'desc' } = req.query;
  const products = await Product.find()
    .sort({ [sort]: order === 'asc' ? 1 : -1 })
    .limit(parseInt(limit))
    .skip((parseInt(page) - 1) * parseInt(limit));

  const total = await Product.countDocuments();
  res.json({
    data: products,
    meta: { page, limit, total, pages: Math.ceil(total / limit) },
  });
});

router.get('/:id', async (req, res, next) => {
  try {
    const product = await Product.findById(req.params.id);
    if (!product) return res.status(404).json({ error: '🔍 Product not found' });
    res.json({ data: product });
  } catch (err) {
    next(err); // Pass to error handler
  }
});

module.exports = router;

// In app.js
app.use('/api/products', productRouter);
```

---

## 🔧 Middleware

```javascript
// 📝 Logging middleware
const logger = (req, res, next) => {
  const start = Date.now();
  res.on('finish', () => {
    const duration = Date.now() - start;
    console.log(`${req.method} ${req.url} ${res.statusCode} ⏱️ ${duration}ms`);
  });
  next(); // ✅ Always call next!
};

// 🔒 Authentication middleware
const authenticate = async (req, res, next) => {
  const token = req.headers.authorization?.split(' ')[1];
  if (!token) return res.status(401).json({ error: '🔒 No token provided' });

  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    req.user = decoded;
    next();
  } catch (err) {
    res.status(401).json({ error: '🔑 Invalid token' });
  }
};

// ✅ Validation middleware
const validateBody = (schema) => (req, res, next) => {
  const { error } = schema.validate(req.body);
  if (error) return res.status(400).json({ error: error.details[0].message });
  next();
};

// 🌐 CORS middleware
const cors = require('cors');
app.use(cors({
  origin: ['http://localhost:3000', 'https://myapp.com'],
  methods: ['GET', 'POST', 'PUT', 'DELETE', 'PATCH'],
  allowedHeaders: ['Content-Type', 'Authorization'],
  credentials: true,
}));

// Apply middleware
app.use(logger);
app.use('/api/protected', authenticate);
```

---

## 🗄️ Database Integration

### 🔹 MongoDB with Mongoose
```javascript
const mongoose = require('mongoose');

// 🔗 Connect
mongoose.connect(process.env.MONGODB_URI)
  .then(() => console.log('✅ MongoDB connected'))
  .catch(err => console.error('❌ MongoDB error:', err));

// 📋 Schema & Model
const userSchema = new mongoose.Schema({
  name:      { type: String, required: true, trim: true },
  email:     { type: String, required: true, unique: true, lowercase: true },
  password:  { type: String, required: true, minlength: 8 },
  role:      { type: String, enum: ['user', 'admin'], default: 'user' },
  createdAt: { type: Date, default: Date.now },
});

userSchema.pre('save', async function(next) {
  if (this.isModified('password')) {
    this.password = await bcrypt.hash(this.password, 12);
  }
  next();
});

const User = mongoose.model('User', userSchema);
```

### 🔹 PostgreSQL with Prisma
```javascript
// prisma/schema.prisma
model User {
  id        Int      @id @default(autoincrement())
  email     String   @unique
  name      String
  posts     Post[]
  createdAt DateTime @default(now())
}

// Using Prisma Client
const { PrismaClient } = require('@prisma/client');
const prisma = new PrismaClient();

const users = await prisma.user.findMany({
  where: { role: 'admin' },
  include: { posts: true },
  orderBy: { createdAt: 'desc' },
});
```

---

## 🔐 Authentication & Security

```javascript
const jwt = require('jsonwebtoken');
const bcrypt = require('bcryptjs');
const rateLimit = require('express-rate-limit');
const helmet = require('helmet');

// 🛡️ Security headers
app.use(helmet());

// 🚦 Rate limiting
const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100,
  message: { error: '⏱️ Too many requests, please try again later' },
});
app.use('/api', limiter);

// 🔑 JWT Authentication
const generateTokens = (user) => ({
  accessToken: jwt.sign(
    { id: user.id, role: user.role },
    process.env.JWT_SECRET,
    { expiresIn: '15m' }
  ),
  refreshToken: jwt.sign(
    { id: user.id },
    process.env.REFRESH_SECRET,
    { expiresIn: '7d' }
  ),
});

// 🔐 Login endpoint
app.post('/api/auth/login', async (req, res) => {
  const { email, password } = req.body;
  const user = await User.findOne({ email });

  if (!user || !(await bcrypt.compare(password, user.password))) {
    return res.status(401).json({ error: '❌ Invalid credentials' });
  }

  const tokens = generateTokens(user);
  res.json({ ...tokens, user: { id: user.id, name: user.name } });
});
```

---

## 🔄 Async Patterns

```javascript
// ❌ Callback Hell (old way — avoid)
fs.readFile('a.txt', (err, a) => {
  fs.readFile('b.txt', (err, b) => {
    fs.writeFile('c.txt', a + b, (err) => { /* ... */ });
  });
});

// ✅ Promises
fs.promises.readFile('a.txt', 'utf8')
  .then(a => fs.promises.readFile('b.txt', 'utf8').then(b => [a, b]))
  .then(([a, b]) => fs.promises.writeFile('c.txt', a + b));

// ✅✅ Async/Await (best)
async function combineFiles() {
  const [a, b] = await Promise.all([
    fs.promises.readFile('a.txt', 'utf8'),
    fs.promises.readFile('b.txt', 'utf8'),
  ]);
  await fs.promises.writeFile('c.txt', a + b);
  console.log('✅ Files combined!');
}

// 🔄 Promise.allSettled — handle partial failures
const results = await Promise.allSettled([
  fetchUser(1),
  fetchUser(2),
  fetchUser(99), // This might fail
]);
results.forEach(result => {
  if (result.status === 'fulfilled') console.log('✅', result.value);
  else console.error('❌', result.reason);
});
```

---

## 🚨 Error Handling

```javascript
// 🛡️ Async error wrapper
const asyncHandler = (fn) => (req, res, next) =>
  Promise.resolve(fn(req, res, next)).catch(next);

// Use it on routes
router.get('/products', asyncHandler(async (req, res) => {
  const products = await Product.find(); // If this throws, error goes to handler
  res.json(products);
}));

// 🏭 Custom Error Class
class AppError extends Error {
  constructor(message, statusCode) {
    super(message);
    this.statusCode = statusCode;
    this.isOperational = true;
  }
}

// 🌐 Global Error Handler (must have 4 params!)
app.use((err, req, res, next) => {
  const status = err.statusCode || 500;
  const message = err.isOperational ? err.message : '💥 Internal Server Error';

  if (process.env.NODE_ENV === 'development') {
    console.error('💥 Error:', err);
  }

  res.status(status).json({
    error: message,
    ...(process.env.NODE_ENV === 'development' && { stack: err.stack }),
  });
});

// Handle unhandled rejections
process.on('unhandledRejection', (err) => {
  console.error('⚠️ Unhandled Rejection:', err);
  process.exit(1);
});
```

---

## 🌿 Environment Variables

```bash
# .env file (never commit to git!)
NODE_ENV=development
PORT=3000
MONGODB_URI=mongodb://localhost:27017/myapp
JWT_SECRET=your-super-secret-key-here
JWT_EXPIRES_IN=15m
```

```javascript
// Load early in app entry point
require('dotenv').config();

// Access variables
const port = process.env.PORT || 3000;
const dbUri = process.env.MONGODB_URI;

// ✅ Validate required env vars on startup
const required = ['JWT_SECRET', 'MONGODB_URI', 'PORT'];
required.forEach(key => {
  if (!process.env[key]) {
    console.error(`❌ Missing required env var: ${key}`);
    process.exit(1);
  }
});
```

---

## 🌊 Streams & Buffers

```javascript
const fs = require('fs');
const { Transform } = require('stream');

// 📥📤 Pipe file streams (memory-efficient for large files)
const readStream = fs.createReadStream('./large-input.txt');
const writeStream = fs.createWriteStream('./output.txt');

// 🔄 Transform stream: convert to uppercase
const upperCase = new Transform({
  transform(chunk, encoding, callback) {
    callback(null, chunk.toString().toUpperCase());
  },
});

readStream
  .pipe(upperCase)   // Transform data
  .pipe(writeStream) // Write to file
  .on('finish', () => console.log('✅ Stream processing complete!'));

// 📡 HTTP response streaming
app.get('/large-data', (req, res) => {
  res.setHeader('Content-Type', 'application/json');
  const readStream = fs.createReadStream('./large-data.json');
  readStream.pipe(res); // Stream directly to HTTP response
});
```

---

## 🧪 Testing Node.js

```bash
npm install --save-dev jest supertest
```

```javascript
// tests/users.test.js
const request = require('supertest');
const app = require('../src/app');

describe('🧪 Users API', () => {
  describe('GET /api/users', () => {
    test('✅ returns list of users', async () => {
      const res = await request(app).get('/api/users');
      expect(res.status).toBe(200);
      expect(res.body).toHaveProperty('data');
      expect(Array.isArray(res.body.data)).toBe(true);
    });
  });

  describe('POST /api/users', () => {
    test('✅ creates a new user', async () => {
      const res = await request(app)
        .post('/api/users')
        .send({ name: 'Alice', email: 'alice@example.com', password: 'password123' });
      expect(res.status).toBe(201);
      expect(res.body.data).toHaveProperty('id');
      expect(res.body.data.email).toBe('alice@example.com');
    });

    test('❌ fails with invalid email', async () => {
      const res = await request(app)
        .post('/api/users')
        .send({ name: 'Bob', email: 'not-an-email' });
      expect(res.status).toBe(400);
    });
  });
});
```

---

## 🚀 Deployment

```bash
# 🐳 Docker
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY src/ ./src/
EXPOSE 3000
USER node
CMD ["node", "src/index.js"]
```

```bash
# ☁️ PM2 — Process manager for Node.js
npm install -g pm2
pm2 start src/index.js --name "my-api" --instances max
pm2 startup   # Auto-start on reboot
pm2 save
pm2 logs      # View logs
pm2 monit     # Monitor dashboard
```

---

## ✅ Best Practices

| 🏆 Practice | 📖 Description |
|---|---|
| 🏗️ MVC/Layered architecture | Separate routes, controllers, services, models |
| 🌿 Environment variables | All config in `.env`, validate on startup |
| 🚨 Global error handler | Catch all errors in one place |
| 🔒 Security first | helmet, rate-limit, validate all input |
| 🧹 Async/await | Avoid callback hell, prefer async/await |
| 📝 Request logging | Log all requests with method, URL, status, timing |
| 🧪 Test your routes | Use supertest for integration tests |
| 🐳 Docker | Containerize for consistent deployments |
| ♻️ Graceful shutdown | Handle SIGTERM, close DB connections cleanly |
| 📏 Linting | ESLint + Prettier for consistent code style |

---

## 📚 Learning Resources

- 🌐 [Official Node.js Docs](https://nodejs.org/docs) — Start here
- 📖 [Node.js Best Practices](https://github.com/goldbergyoni/nodebestpractices) — GitHub gold mine
- 📺 YouTube: Fireship, Traversy Media, The Net Ninja
- 📖 "Node.js Design Patterns" by Mario Casciaro

---

> 💡 **Pro Tip:** Master asynchronous programming with async/await. Everything in Node.js is non-blocking, and understanding the event loop will make you a significantly better Node.js developer.

> 🚀 **Next Steps:** Build a REST API with Express, connect it to MongoDB or PostgreSQL, add JWT authentication, and deploy it with Docker or a cloud service like Railway or Render.

---
*🟢 Node.js — JavaScript everywhere. Build anything.*
