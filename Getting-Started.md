# Getting Started

## Installation

```bash
# Core packages
pnpm add @faster-crud/core @faster-crud/nest reflect-metadata

# Optional: TypeORM adapter (recommended for database-backed services)
pnpm add @faster-crud/typeorm typeorm @nestjs/typeorm

# Optional: Swagger auto-integration (zero-config @ApiProperty from decorators)
pnpm add @nestjs/swagger

# Optional: class-validator auto-integration
pnpm add class-validator class-transformer

# Optional: CLI code generator
pnpm add -D @faster-crud/gen
```

Make sure your `tsconfig.json` has:
```json
{
  "compilerOptions": {
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true
  }
}
```

## 1. Define your entity

```typescript
// user.entity.ts
import { Resource, Col, Deny, Readonly, Hidden, Searchable, Rule } from '@faster-crud/core';

@Resource('users', {
  operations: ['create', 'list', 'get', 'update', 'remove'],
  pagination: { max: 50 },
})
export class User {
  id: number;

  @Col({ label: 'Username', list: { sortable: true, filterable: true } })
  @Rule.required()
  @Rule.length(3, 20)
  @Searchable()
  username: string;

  @Col({ label: 'Email', ui: { widget: 'email' } })
  @Rule.required()
  @Rule.email()
  email: string;

  @Col({ label: 'Role', ui: { widget: 'select' } })
  @Deny('create')         // role cannot be set on creation
  role: string;

  @Col({ label: 'Password', ui: { widget: 'password' } })
  @Rule.required()
  @Hidden('list', 'get')  // never returned in responses
  password: string;

  @Col({ label: 'Created At' })
  @Readonly()             // shorthand for @Deny('create', 'update')
  createdAt: Date;
}
```

## 2. Implement the service

```typescript
// user.service.ts
import { Injectable } from '@nestjs/common';
import { ResourceService } from '@faster-crud/nest';
import { PageQuery, PageResult } from '@faster-crud/core';
import { User } from './user.entity';

@Injectable()
export class UserService extends ResourceService(User) {
  async create(dto: Partial<User>): Promise<User> {
    this.validateCreate(dto); // runtime field access validation
    // ... your database logic
  }

  async list(query: PageQuery<User>): Promise<PageResult<User>> {
    // ... your database query
    // use this.filterForView(record, 'list') to strip @Hidden fields
  }

  async get(id: number): Promise<User | null> { /* ... */ }
  async update(id: number, dto: Partial<User>): Promise<User> { /* ... */ }
  async remove(id: number): Promise<void> { /* ... */ }
}
```

## 3. Register the module

```typescript
// user.module.ts
import { Module } from '@nestjs/common';
import { NestCrudModule } from '@faster-crud/nest';
import { User } from './user.entity';
import { UserService } from './user.service';

@Module({
  imports: [
    NestCrudModule.forFeature([{ resource: User, service: UserService }])
  ],
})
export class UserModule {}
```

## 4. That's it

`NestCrudModule` automatically creates:

```
POST   /users       → UserService.create  (validates @Rule, rejects @Deny('create') fields)
GET    /users       → UserService.list    (pagination + filters for @Searchable fields)
GET    /users/:id   → UserService.get
PATCH  /users/:id   → UserService.update
DELETE /users/:id   → UserService.remove
```

## Quick Scaffold with CLI

Generate a full resource (entity + service + module) in one command:

```bash
npx fcrud add Product --fields "name:string,price:number,inStock:boolean" --outdir src/resources
```

## Using TypeORM Adapter

With `@faster-crud/typeorm`, you get a fully implemented service with zero boilerplate:

```typescript
import { Injectable } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { TypeOrmResourceService } from '@faster-crud/typeorm';
import { User } from './user.entity';

@Injectable()
export class UserService extends TypeOrmResourceService(User) {
  constructor(@InjectRepository(User) repo: Repository<User>) {
    super(repo);
  }
  // All CRUD methods are implemented automatically
  // Includes: lifecycle hooks, soft delete, advanced filters
}
```

## Starter Template

Clone the ready-to-use template:

```bash
git clone https://github.com/bkmashiro/nest-faster-crud-template
cd nest-faster-crud-template
pnpm install && pnpm start
```
