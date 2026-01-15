# DTOs & Validation

NestJS uses DTOs (Data Transfer Objects) combined with `class-validator` to ensure data integrity.

## 1. Setup

Ensure the `ValidationPipe` is set globally in `main.ts` (see [setup-guide.md](setup-guide.md)).

```typescript
app.useGlobalPipes(
  new ValidationPipe({
    whitelist: true,
    forbidNonWhitelisted: true,
    transform: true,
  })
);
```

## 2. Creating DTOs

Create DTO classes with validator decorators.

```typescript
// src/users/dto/create-user.dto.ts
import {
  IsString,
  IsInt,
  IsEmail,
  IsNotEmpty,
  IsOptional,
  Min,
  MaxLength,
} from "class-validator";
import { ApiProperty } from "@nestjs/swagger";

export class CreateUserDto {
  @ApiProperty({ description: "The name of the user" }) // For Swagger
  @IsString()
  @IsNotEmpty()
  name: string;

  @ApiProperty()
  @IsEmail()
  email: string;

  @ApiProperty({ required: false })
  @IsOptional()
  @IsInt()
  @Min(18)
  age?: number;
}
```

## 3. Extending DTOs (Mapped Types)

Avoid code duplication for Update DTOs by using `PartialType`.

```typescript
// src/users/dto/update-user.dto.ts
import { PartialType } from "@nestjs/swagger"; // or '@nestjs/mapped-types'
import { CreateUserDto } from "./create-user.dto";

export class UpdateUserDto extends PartialType(CreateUserDto) {}
```

## 4. Usage in Controller

The `ValidationPipe` automatically validates the request body against the DTO.

```typescript
@Post()
create(@Body() createUserDto: CreateUserDto) {
  // createUserDto is automatically validated and transformed to an instance of CreateUserDto
  console.log(createUserDto instanceof CreateUserDto); // true
  return this.usersService.create(createUserDto);
}
```

## 5. Parameter Validation (Pipes)

You can also validate route parameters using built-in pipes.

```typescript
import { ParseIntPipe } from '@nestjs/common';

@Get(':id')
findOne(@Param('id', ParseIntPipe) id: number) {
  // id is automatically converted to a number
  // Throws 400 if id is not a number
  return this.usersService.findOne(id);
}
```
