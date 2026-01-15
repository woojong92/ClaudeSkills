# NestJS Setup Guide

## Prerequisites

- Node.js (v16+)
- npm or yarn

## 1. Installation

Install the Nest CLI globally:

```bash
npm i -g @nestjs/cli
```

## 2. Create New Project

Create a new project with the CLI (strict mode recommended):

```bash
nest new my-nest-app --strict
cd my-nest-app
```

## 3. Configuration Setup

Install ConfigModule:

```bash
npm i --save @nestjs/config
```

Setup `app.module.ts` to use `ConfigModule` globally:

```typescript
// src/app.module.ts
import { Module } from "@nestjs/common";
import { ConfigModule } from "@nestjs/config";

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true, // Make config available everywhere
      envFilePath: ".env", // Load from .env file
    }),
  ],
})
export class AppModule {}
```

Create a `.env` file in the root:

```env
PORT=3000
DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_USER=postgres
DATABASE_PASSWORD=postgres
DATABASE_NAME=mydb
JWT_SECRET=supersecretkey
```

## 4. Bootstrap Configuration (main.ts)

Configure `main.ts` with best practices:

- **ValidationPipe**: For DTO validation
- **Global Prefix**: e.g., `/api`
- **Swagger**: For API documentation
- **CORS**: For frontend integration

Install necessary packages:

```bash
npm i --save class-validator class-transformer @nestjs/swagger
```

Update `src/main.ts`:

```typescript
// src/main.ts
import { NestFactory } from "@nestjs/core";
import { AppModule } from "./app.module";
import { ValidationPipe } from "@nestjs/common";
import { DocumentBuilder, SwaggerModule } from "@nestjs/swagger";
import { ConfigService } from "@nestjs/config";

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  // 1. Global Prefix
  app.setGlobalPrefix("api");

  // 2. Validation Pipe
  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true, // properties explicitly not allowed in the DTO will be stripped
      forbidNonWhitelisted: true, // throw an error if non-whitelisted properties are present
      transform: true, // automatically transform payloads to be objects typed according to their DTO classes
    })
  );

  // 3. CORS
  app.enableCors({
    origin: "*", // Adjust for production
    methods: "GET,HEAD,PUT,PATCH,POST,DELETE",
    credentials: true,
  });

  // 4. Swagger Setup
  const config = new DocumentBuilder()
    .setTitle("NestJS API")
    .setDescription("The NestJS API description")
    .setVersion("1.0")
    .addBearerAuth()
    .build();
  const document = SwaggerModule.createDocument(app, config);
  SwaggerModule.setup("api/docs", app, document);

  // 5. Start Server
  const configService = app.get(ConfigService);
  const port = configService.get("PORT") || 3000;
  await app.listen(port);
  console.log(`Application is running on: ${await app.getUrl()}`);
}
bootstrap();
```
