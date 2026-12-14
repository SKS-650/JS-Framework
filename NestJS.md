# 🐱 NestJS — The Complete Guide

> 🏢 **A progressive Node.js framework for building efficient, scalable server-side applications**
> Built with TypeScript · Angular-inspired architecture · Enterprise-grade

---

## 📋 Table of Contents

1. [What is NestJS?](#what-is-nestjs)
2. [Why NestJS?](#why-nestjs)
3. [Installation & Setup](#installation--setup)
4. [Project Structure](#project-structure)
5. [Modules](#modules)
6. [Controllers](#controllers)
7. [Providers & Services](#providers--services)
8. [Dependency Injection](#dependency-injection)
9. [DTOs & Validation](#dtos--validation)
10. [Middleware](#middleware)
11. [Guards](#guards)
12. [Interceptors](#interceptors)
13. [Pipes](#pipes)
14. [Exception Filters](#exception-filters)
15. [Database with TypeORM](#database-with-typeorm)
16. [Authentication (JWT)](#authentication-jwt)
17. [WebSockets](#websockets)
18. [Testing](#testing)
19. [Best Practices](#best-practices)

---

## 🧠 What is NestJS?

**NestJS** is a framework for building efficient, scalable **server-side Node.js applications** using TypeScript. It leverages decorators and dependency injection — inspired by Angular — to create a highly modular, testable, and maintainable architecture.

> 💡 NestJS sits on top of Express (or Fastify) and provides the structure and conventions that plain Express lacks, making it the go-to choice for enterprise Node.js applications.

### 🏗️ The Core Idea
```
Express: "Here's the basics — build your own architecture"
NestJS:  "Here's a proven enterprise architecture — just fill it in"

Result: Code that scales from 1 developer to 100 developers
```

---

## 🤔 Why NestJS?

| Feature | Benefit |
|---|---|
| 🏗️ Opinionated Structure | Consistent code across large teams |
| 📘 TypeScript First | Full type safety throughout |
| 💉 Dependency Injection | Loosely coupled, highly testable code |
| 🔌 Platform Agnostic | Swap Express ↔ Fastify with no code changes |
| 🌍 Everything Included | REST, GraphQL, WebSockets, Microservices |
| 🧪 Built for Testing | DI makes mocking trivial |
| 🏢 Enterprise Proven | Used at Adidas, Roche, and thousands of companies |
| 📖 Excellent Docs | The best backend framework documentation |

---

## 🚀 Installation & Setup

```bash
# Install Nest CLI globally
npm install -g @nestjs/cli

# Create a new project
nest new my-nest-app

# Navigate and start
cd my-nest-app
npm run start:dev   # Hot reload in development
npm run build       # Production build
npm run start:prod  # Run production build
```

### 🔧 Nest CLI Commands
```bash
nest generate module    users           # 📦 Generate module
nest generate controller users          # 🎮 Generate controller
nest generate service   users           # ⚙️ Generate service
nest generate guard     auth            # 🛡️ Generate guard
nest generate middleware logger         # 🔧 Generate middleware
nest generate interceptor logging       # 🔭 Generate interceptor
nest generate pipe      validation      # 🔄 Generate pipe
nest generate filter    http-exception  # 🚨 Generate filter

# Short aliases
nest g mo users     # module
nest g co users     # controller
nest g s  users     # service
nest g r  users     # resource (all files at once!)
```

---

## 📁 Project Structure

```
my-nest-app/
├── 📂 src/
│   ├── 📂 auth/              # Authentication module
│   │   ├── auth.module.ts
│   │   ├── auth.controller.ts
│   │   ├── auth.service.ts
│   │   ├── jwt.strategy.ts
│   │   └── jwt-auth.guard.ts
│   ├── 📂 users/             # Users feature module
│   │   ├── users.module.ts
│   │   ├── users.controller.ts
│   │   ├── users.service.ts
│   │   ├── user.entity.ts
│   │   └── 📂 dto/
│   │       ├── create-user.dto.ts
│   │       └── update-user.dto.ts
│   ├── 📂 common/            # Shared utilities
│   │   ├── 📂 decorators/    # Custom decorators
│   │   ├── 📂 filters/       # Exception filters
│   │   ├── 📂 guards/        # Guards
│   │   ├── 📂 interceptors/  # Interceptors
│   │   ├── 📂 pipes/         # Pipes
│   │   └── 📂 middleware/    # Middleware
│   ├── 📂 config/            # App configuration
│   ├── app.module.ts         # Root module
│   └── main.ts               # Bootstrap entry
├── test/                     # E2E tests
├── nest-cli.json
└── tsconfig.json
```

---

## 📦 Modules

Modules organize your application into cohesive feature slices.

```typescript
// users/users.module.ts
import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { UsersController } from './users.controller';
import { UsersService } from './users.service';
import { User } from './user.entity';

@Module({
  imports: [
    TypeOrmModule.forFeature([User]),  // 🗄️ Database entities for this module
  ],
  controllers: [UsersController],      // 🎮 HTTP handlers
  providers:   [UsersService],          // ⚙️ Business logic
  exports:     [UsersService],          // 📤 Available to importing modules
})
export class UsersModule {}

// app.module.ts — Root module
@Module({
  imports: [
    ConfigModule.forRoot({ isGlobal: true }),
    TypeOrmModule.forRootAsync({ ... }),
    UsersModule,
    AuthModule,
    PostsModule,
  ],
})
export class AppModule {}
```

---

## 🎮 Controllers

Controllers handle incoming HTTP requests.

```typescript
// users/users.controller.ts
import {
  Controller, Get, Post, Put, Patch, Delete,
  Param, Body, Query, UseGuards, HttpCode, HttpStatus,
  ParseIntPipe, ParseUUIDPipe, DefaultValuePipe,
} from '@nestjs/common';
import { ApiTags, ApiOperation, ApiBearerAuth } from '@nestjs/swagger';
import { UsersService } from './users.service';
import { CreateUserDto } from './dto/create-user.dto';
import { UpdateUserDto } from './dto/update-user.dto';
import { JwtAuthGuard } from '../auth/jwt-auth.guard';
import { Roles } from '../common/decorators/roles.decorator';

@ApiTags('👥 Users')       // Swagger tag
@Controller('users')        // Route prefix: /users
export class UsersController {
  constructor(private readonly usersService: UsersService) {}

  // GET /users?page=1&limit=10
  @Get()
  @ApiOperation({ summary: 'Get all users' })
  findAll(
    @Query('page',  new DefaultValuePipe(1),  ParseIntPipe) page: number,
    @Query('limit', new DefaultValuePipe(10), ParseIntPipe) limit: number,
  ) {
    return this.usersService.findAll({ page, limit });
  }

  // GET /users/:id
  @Get(':id')
  @UseGuards(JwtAuthGuard)
  @ApiBearerAuth()
  findOne(@Param('id', ParseUUIDPipe) id: string) {
    return this.usersService.findOne(id);
  }

  // POST /users
  @Post()
  @HttpCode(HttpStatus.CREATED)
  create(@Body() createUserDto: CreateUserDto) {
    return this.usersService.create(createUserDto);
  }

  // PATCH /users/:id
  @Patch(':id')
  @UseGuards(JwtAuthGuard)
  @Roles('admin', 'self')
  update(
    @Param('id', ParseUUIDPipe) id: string,
    @Body() updateUserDto: UpdateUserDto,
  ) {
    return this.usersService.update(id, updateUserDto);
  }

  // DELETE /users/:id
  @Delete(':id')
  @UseGuards(JwtAuthGuard)
  @Roles('admin')
  @HttpCode(HttpStatus.NO_CONTENT)
  remove(@Param('id', ParseUUIDPipe) id: string) {
    return this.usersService.remove(id);
  }
}
```

---

## ⚙️ Providers & Services

Services contain the business logic of your application.

```typescript
// users/users.service.ts
import { Injectable, NotFoundException, ConflictException } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import * as bcrypt from 'bcryptjs';
import { User } from './user.entity';
import { CreateUserDto } from './dto/create-user.dto';
import { UpdateUserDto } from './dto/update-user.dto';

@Injectable()
export class UsersService {
  constructor(
    @InjectRepository(User)
    private readonly userRepository: Repository<User>,
  ) {}

  async findAll({ page, limit }: { page: number; limit: number }) {
    const [users, total] = await this.userRepository.findAndCount({
      skip: (page - 1) * limit,
      take: limit,
      order: { createdAt: 'DESC' },
    });

    return {
      data: users,
      meta: { page, limit, total, pages: Math.ceil(total / limit) },
    };
  }

  async findOne(id: string): Promise<User> {
    const user = await this.userRepository.findOne({ where: { id } });
    if (!user) {
      throw new NotFoundException(`👤 User #${id} not found`);
    }
    return user;
  }

  async create(createUserDto: CreateUserDto): Promise<User> {
    const exists = await this.userRepository.findOne({
      where: { email: createUserDto.email },
    });
    if (exists) {
      throw new ConflictException('📧 Email already registered');
    }

    const hashedPassword = await bcrypt.hash(createUserDto.password, 12);
    const user = this.userRepository.create({
      ...createUserDto,
      password: hashedPassword,
    });
    return this.userRepository.save(user);
  }

  async update(id: string, updateUserDto: UpdateUserDto): Promise<User> {
    const user = await this.findOne(id); // Throws if not found
    Object.assign(user, updateUserDto);
    return this.userRepository.save(user);
  }

  async remove(id: string): Promise<void> {
    const user = await this.findOne(id);
    await this.userRepository.remove(user);
  }
}
```

---

## 💉 Dependency Injection

NestJS has a powerful IoC container.

```typescript
// 🔹 Inject a service into another service
@Injectable()
export class EmailService {
  sendWelcomeEmail(email: string) { /* ... */ }
}

@Injectable()
export class AuthService {
  constructor(
    private readonly usersService: UsersService,  // 💉 Injected
    private readonly emailService: EmailService,  // 💉 Injected
    private readonly jwtService: JwtService,      // 💉 Injected
  ) {}

  async register(dto: RegisterDto) {
    const user = await this.usersService.create(dto);
    await this.emailService.sendWelcomeEmail(user.email); // 🤝 Used here
    return this.generateToken(user);
  }
}

// 🔹 Custom providers
@Module({
  providers: [
    // Factory provider
    {
      provide: 'CONFIG',
      useFactory: (configService: ConfigService) => ({
        apiKey: configService.get('API_KEY'),
      }),
      inject: [ConfigService],
    },
    // Value provider
    {
      provide: 'APP_NAME',
      useValue: 'My Nest App',
    },
  ],
})
export class AppModule {}

// Using in service
@Injectable()
class MyService {
  constructor(@Inject('APP_NAME') private appName: string) {}
}
```

---

## 📋 DTOs & Validation

DTOs define the shape of incoming request data, with automatic validation.

```bash
npm install class-validator class-transformer
```

```typescript
// dto/create-user.dto.ts
import {
  IsEmail, IsString, MinLength, MaxLength,
  IsEnum, IsOptional, IsUrl, Matches,
} from 'class-validator';
import { ApiProperty, ApiPropertyOptional } from '@nestjs/swagger';
import { Transform } from 'class-transformer';

export enum UserRole {
  Admin  = 'admin',
  Editor = 'editor',
  User   = 'user',
}

export class CreateUserDto {
  @ApiProperty({ example: 'Alice Johnson', description: 'Full name' })
  @IsString()
  @MinLength(2, { message: '⚠️ Name too short' })
  @MaxLength(50, { message: '⚠️ Name too long' })
  @Transform(({ value }) => value.trim())
  name: string;

  @ApiProperty({ example: 'alice@example.com' })
  @IsEmail({}, { message: '⚠️ Invalid email format' })
  @Transform(({ value }) => value.toLowerCase())
  email: string;

  @ApiProperty({ minLength: 8 })
  @IsString()
  @MinLength(8, { message: '⚠️ Password must be at least 8 characters' })
  @Matches(/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)/, {
    message: '⚠️ Password must contain uppercase, lowercase, and a number',
  })
  password: string;

  @ApiPropertyOptional({ enum: UserRole, default: UserRole.User })
  @IsOptional()
  @IsEnum(UserRole)
  role?: UserRole = UserRole.User;

  @ApiPropertyOptional()
  @IsOptional()
  @IsUrl()
  avatar?: string;
}

// dto/update-user.dto.ts
import { PartialType } from '@nestjs/swagger';
export class UpdateUserDto extends PartialType(CreateUserDto) {}
// ✅ All fields from CreateUserDto become optional!
```

```typescript
// Enable global validation pipe in main.ts
import { ValidationPipe } from '@nestjs/common';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  app.useGlobalPipes(new ValidationPipe({
    whitelist:        true,   // Strip unknown properties
    forbidNonWhitelisted: true, // Throw on unknown properties
    transform:        true,   // Auto-transform types
    transformOptions: { enableImplicitConversion: true },
  }));
  await app.listen(3000);
}
```

---

## 🛡️ Guards

Guards determine whether a request should be processed (authentication/authorization).

```typescript
// auth/jwt-auth.guard.ts
import { Injectable } from '@nestjs/common';
import { AuthGuard } from '@nestjs/passport';

@Injectable()
export class JwtAuthGuard extends AuthGuard('jwt') {}

// common/guards/roles.guard.ts
import { Injectable, CanActivate, ExecutionContext } from '@nestjs/common';
import { Reflector } from '@nestjs/core';

@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private reflector: Reflector) {}

  canActivate(context: ExecutionContext): boolean {
    const requiredRoles = this.reflector.getAllAndOverride<string[]>('roles', [
      context.getHandler(),
      context.getClass(),
    ]);
    if (!requiredRoles) return true;

    const { user } = context.switchToHttp().getRequest();
    return requiredRoles.some(role => user.roles?.includes(role));
  }
}

// Using guards
@Controller('admin')
@UseGuards(JwtAuthGuard, RolesGuard)
@Roles('admin')
export class AdminController { ... }
```

---

## 🔭 Interceptors

Interceptors transform responses, add logging, and handle caching.

```typescript
// common/interceptors/logging.interceptor.ts
import { Injectable, NestInterceptor, ExecutionContext, CallHandler, Logger } from '@nestjs/common';
import { Observable } from 'rxjs';
import { tap } from 'rxjs/operators';

@Injectable()
export class LoggingInterceptor implements NestInterceptor {
  private readonly logger = new Logger('HTTP');

  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    const req = context.switchToHttp().getRequest();
    const { method, url } = req;
    const start = Date.now();

    return next.handle().pipe(
      tap((data) => {
        const duration = Date.now() - start;
        this.logger.log(`${method} ${url} ⏱️ ${duration}ms`);
      }),
    );
  }
}

// common/interceptors/transform.interceptor.ts
// Wraps all responses in a consistent format
@Injectable()
export class TransformInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    return next.handle().pipe(
      map(data => ({
        success: true,
        data,
        timestamp: new Date().toISOString(),
      }))
    );
  }
}
```

---

## 🚨 Exception Filters

```typescript
// common/filters/all-exceptions.filter.ts
import {
  ExceptionFilter, Catch, ArgumentsHost,
  HttpException, HttpStatus, Logger,
} from '@nestjs/common';

@Catch()
export class AllExceptionsFilter implements ExceptionFilter {
  private readonly logger = new Logger(AllExceptionsFilter.name);

  catch(exception: unknown, host: ArgumentsHost): void {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse();
    const request = ctx.getRequest();

    const status =
      exception instanceof HttpException
        ? exception.getStatus()
        : HttpStatus.INTERNAL_SERVER_ERROR;

    const message =
      exception instanceof HttpException
        ? exception.getResponse()
        : '💥 Internal server error';

    this.logger.error(`${request.method} ${request.url} ${status}`, exception);

    response.status(status).json({
      success: false,
      statusCode: status,
      timestamp: new Date().toISOString(),
      path: request.url,
      message,
    });
  }
}
```

---

## 🗄️ Database with TypeORM

```bash
npm install @nestjs/typeorm typeorm pg  # PostgreSQL
# or:
npm install @nestjs/typeorm typeorm mongoose  # MongoDB
```

```typescript
// user.entity.ts
import {
  Entity, PrimaryGeneratedColumn, Column,
  CreateDateColumn, UpdateDateColumn, BeforeInsert,
  OneToMany, ManyToMany, JoinTable,
} from 'typeorm';
import * as bcrypt from 'bcryptjs';

@Entity('users')
export class User {
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @Column({ length: 50 })
  name: string;

  @Column({ unique: true, transformer: { from: v => v, to: v => v.toLowerCase() } })
  email: string;

  @Column({ select: false })  // ✅ Excluded from queries by default
  password: string;

  @Column({ type: 'enum', enum: UserRole, default: UserRole.User })
  role: UserRole;

  @Column({ nullable: true })
  avatar?: string;

  @Column({ default: true })
  isActive: boolean;

  @OneToMany(() => Post, post => post.author, { cascade: true })
  posts: Post[];

  @CreateDateColumn()
  createdAt: Date;

  @UpdateDateColumn()
  updatedAt: Date;

  @BeforeInsert()
  async hashPassword() {
    if (this.password) {
      this.password = await bcrypt.hash(this.password, 12);
    }
  }
}
```

---

## 🔐 Authentication (JWT)

```bash
npm install @nestjs/passport @nestjs/jwt passport passport-jwt
npm install --save-dev @types/passport-jwt
```

```typescript
// auth/auth.module.ts
@Module({
  imports: [
    UsersModule,
    PassportModule.register({ defaultStrategy: 'jwt' }),
    JwtModule.registerAsync({
      imports: [ConfigModule],
      useFactory: (config: ConfigService) => ({
        secret: config.get('JWT_SECRET'),
        signOptions: { expiresIn: config.get('JWT_EXPIRES_IN', '7d') },
      }),
      inject: [ConfigService],
    }),
  ],
  controllers: [AuthController],
  providers: [AuthService, JwtStrategy],
  exports: [AuthService, JwtModule],
})
export class AuthModule {}

// auth/jwt.strategy.ts
@Injectable()
export class JwtStrategy extends PassportStrategy(Strategy) {
  constructor(configService: ConfigService) {
    super({
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
      ignoreExpiration: false,
      secretOrKey: configService.get('JWT_SECRET'),
    });
  }

  async validate(payload: JwtPayload) {
    return { id: payload.sub, email: payload.email, role: payload.role };
  }
}

// auth/auth.service.ts
@Injectable()
export class AuthService {
  constructor(
    private usersService: UsersService,
    private jwtService: JwtService,
  ) {}

  async login(email: string, password: string) {
    const user = await this.usersService.findByEmail(email);
    if (!user || !(await bcrypt.compare(password, user.password))) {
      throw new UnauthorizedException('❌ Invalid credentials');
    }

    return {
      access_token: this.jwtService.sign({ sub: user.id, email: user.email, role: user.role }),
      user: { id: user.id, name: user.name, email: user.email },
    };
  }
}
```

---

## 🔌 WebSockets

```bash
npm install @nestjs/websockets @nestjs/platform-socket.io socket.io
```

```typescript
// chat/chat.gateway.ts
import {
  WebSocketGateway, WebSocketServer,
  SubscribeMessage, MessageBody, ConnectedSocket,
  OnGatewayConnection, OnGatewayDisconnect,
} from '@nestjs/websockets';
import { Server, Socket } from 'socket.io';
import { UseGuards } from '@nestjs/common';

@WebSocketGateway({
  cors: { origin: process.env.CLIENT_URL },
  namespace: '/chat',
})
export class ChatGateway implements OnGatewayConnection, OnGatewayDisconnect {
  @WebSocketServer()
  server: Server;

  handleConnection(client: Socket) {
    console.log(`🔗 Client connected: ${client.id}`);
  }

  handleDisconnect(client: Socket) {
    console.log(`🔌 Client disconnected: ${client.id}`);
  }

  @SubscribeMessage('join_room')
  handleJoinRoom(@MessageBody() room: string, @ConnectedSocket() client: Socket) {
    client.join(room);
    this.server.to(room).emit('user_joined', { userId: client.id });
  }

  @SubscribeMessage('send_message')
  handleMessage(
    @MessageBody() data: { room: string; message: string },
    @ConnectedSocket() client: Socket,
  ) {
    this.server.to(data.room).emit('receive_message', {
      message: data.message,
      sender: client.id,
      timestamp: new Date(),
    });
  }
}
```

---

## 🧪 Testing

```typescript
// users/users.service.spec.ts
import { Test, TestingModule } from '@nestjs/testing';
import { getRepositoryToken } from '@nestjs/typeorm';
import { UsersService } from './users.service';
import { User } from './user.entity';

describe('🧪 UsersService', () => {
  let service: UsersService;

  const mockRepository = {
    findOne:         jest.fn(),
    findAndCount:    jest.fn(),
    create:          jest.fn(),
    save:            jest.fn(),
    remove:          jest.fn(),
  };

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [
        UsersService,
        { provide: getRepositoryToken(User), useValue: mockRepository },
      ],
    }).compile();

    service = module.get<UsersService>(UsersService);
  });

  it('✅ should be defined', () => {
    expect(service).toBeDefined();
  });

  it('✅ should find a user by id', async () => {
    const user = { id: '1', name: 'Alice', email: 'alice@test.com' };
    mockRepository.findOne.mockResolvedValue(user);

    const result = await service.findOne('1');
    expect(result).toEqual(user);
    expect(mockRepository.findOne).toHaveBeenCalledWith({ where: { id: '1' } });
  });

  it('❌ should throw NotFoundException for unknown id', async () => {
    mockRepository.findOne.mockResolvedValue(null);
    await expect(service.findOne('999')).rejects.toThrow(NotFoundException);
  });
});
```

---

## ✅ Best Practices

| 🏆 Practice | 📖 Description |
|---|---|
| 🧩 Feature modules | One module per feature — `UsersModule`, `AuthModule`, etc. |
| 📋 DTOs for all input | Validate every request with class-validator |
| 💉 DI everywhere | Let Nest manage all dependencies |
| 🚨 Exception filters | Centralize error handling with global filter |
| 🔭 Interceptors for transforms | Wrap all responses in a consistent format |
| 🛡️ Guards for auth | Use Passport strategies + JWT guards |
| 🔑 ConfigModule | Never hardcode config — use `@nestjs/config` |
| 📖 Swagger | Document all endpoints with `@nestjs/swagger` |
| 🧪 Unit test services | Test business logic with mocked repositories |
| 🔬 E2E test controllers | Test HTTP flow with Supertest + TestingModule |

---

## 📚 Learning Resources

- 🌐 [Official NestJS Docs](https://docs.nestjs.com) — Comprehensive and excellent
- 🎓 [NestJS Fundamentals Course](https://courses.nestjs.com) — Official course
- 📺 YouTube: Fireship, Marius Espejo, Tomasz Łakomy
- 📖 "NestJS: A Progressive Node.js Framework" articles on Medium

---

> 💡 **Pro Tip:** Use `nest g resource` to scaffold a complete CRUD module (entity, service, controller, DTOs, and tests) in one command. It saves 30+ minutes of boilerplate.

> 🚀 **Next Steps:** Add Swagger documentation (`@nestjs/swagger`), integrate with Prisma or TypeORM, and deploy using Docker with a PostgreSQL database.

---
*🐱 NestJS — Structure. Scale. Sophistication. The Angular of backends.*
