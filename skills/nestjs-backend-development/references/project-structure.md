# Project Structure & Architecture

NestJS uses a modular architecture. The application is organized into modules, each encapsulating closely related capabilities.

## Standard Directory Structure

```
src/
├── app.module.ts          # Root module
├── main.ts                # Application entry point
├── common/                # Shared resources
│   ├── decorators/        # Custom decorators
│   ├── filters/           # Global exception filters
│   ├── guards/            # Global guards (Auth, Roles)
│   ├── interceptors/      # Global interceptors (Logging, Transform)
│   └── pipes/             # Global pipes
└── users/                 # "Users" Feature Module
    ├── dto/               # Data Transfer Objects
    │   ├── create-user.dto.ts
    │   └── update-user.dto.ts
    ├── entities/          # Database Entities
    │   └── user.entity.ts
    ├── users.controller.ts # Route handlers
    ├── users.module.ts     # Module definition
    └── users.service.ts    # Business logic
```

## Core Components

### 1. Modules (`*.module.ts`)

Modules organize the application structure. Every application has at least one module, the root module.

```typescript
@Module({
  imports: [TypeOrmModule.forFeature([User])], // Import other modules or ORM features
  controllers: [UsersController], // Register controllers
  providers: [UsersService], // Register providers (services, repos)
  exports: [UsersService], // Make providers available to other modules
})
export class UsersModule {}
```

### 2. Controllers (`*.controller.ts`)

Controllers handle incoming requests and return responses to the client.

```typescript
@Controller("users")
export class UsersController {
  constructor(private readonly usersService: UsersService) {}

  @Post()
  create(@Body() createUserDto: CreateUserDto) {
    return this.usersService.create(createUserDto);
  }

  @Get()
  findAll() {
    return this.usersService.findAll();
  }
}
```

### 3. Services (`*.service.ts`)

Services contain the business logic. They are providers that can be injected into controllers or other services.

```typescript
@Injectable()
export class UsersService {
  constructor(
    @InjectRepository(User)
    private usersRepository: Repository<User>
  ) {}

  create(createUserDto: CreateUserDto) {
    const user = this.usersRepository.create(createUserDto);
    return this.usersRepository.save(user);
  }
}
```

### 4. DTOs (Data Transfer Objects)

DTOs define how data is sent over the network. They are classes using `class-validator` decorators.

```typescript
export class CreateUserDto {
  @IsString()
  @IsNotEmpty()
  name: string;

  @IsEmail()
  email: string;
}
```

### 5. Entities

Entities represent database tables (when using TypeORM).

```typescript
@Entity()
export class User {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  name: string;
}
```

## CLI Generators

Use the CLI to generate components quickly:

```bash
nest g module users
nest g controller users
nest g service users
nest g resource products # Generates a complete CRUD resource
```
