# ResourceService API

`ResourceService(Entity)` is a mixin factory that returns an abstract base class. Extend it in your NestJS service to get type-aware helpers and a consistent interface.

## Usage

```typescript
import { Injectable } from '@nestjs/common';
import { ResourceService } from '@faster-crud/nest';
import { PageQuery, PageResult } from '@faster-crud/core';
import { User } from './user.entity';

@Injectable()
export class UserService extends ResourceService(User) {
  async create(dto: Partial<User>): Promise<User> { ... }
  async list(query: PageQuery<User>): Promise<PageResult<User>> { ... }
  async get(id: number): Promise<User | null> { ... }
  async update(id: number, dto: Partial<User>): Promise<User> { ... }
  async remove(id: number): Promise<void> { ... }
}
```

---

## Protected Helpers

### `this.validateCreate(dto)`

Runs all `@Rule.*` validations and checks that no `@Deny('create')` fields are present.

```typescript
async create(dto: Partial<User>): Promise<User> {
  this.validateCreate(dto);  // throws Error if invalid
  // ...
}
```

Throws `Error` with descriptive message if:
- A field with `@Deny('create')` is present in `dto`
- A `@Rule.required()` field is missing
- Any other `@Rule.*` constraint fails

### `this.filterForView(record, view)`

Strips `@Hidden(view)` fields from a record before returning it.

```typescript
async list(query: PageQuery<User>): Promise<PageResult<User>> {
  const raw = await this.db.find(...);
  return {
    data: raw.map(u => this.filterForView(u, 'list')),
    // password removed, internalNotes removed (if @Hidden('list'))
    ...
  };
}
```

`view`: `'list' | 'get'`

### `this.entityMeta`

The full `ResourceMeta` object parsed from `@Resource(...)`:

```typescript
console.log(this.entityMeta);
// { name: 'users', operations: [...], pagination: { max: 50 }, fields: { ... } }
```

### `this.fieldsMeta`

Map of all field metadata keyed by field name:

```typescript
console.log(this.fieldsMeta.username);
// { key: 'username', type: 'String', searchable: true, rules: [...], ... }
```

---

## Lifecycle Hooks

All services that extend `ResourceService` or `TypeOrmResourceService` can override lifecycle hooks. Default implementations are no-ops.

| Hook | Signature | Called |
|------|-----------|--------|
| `onBeforeCreate` | `(dto: Partial<T>) => Promise<Partial<T>>` | Before entity creation; return modified DTO |
| `onAfterCreate` | `(entity: T) => Promise<void>` | After entity is saved |
| `onBeforeUpdate` | `(id: number, dto: Partial<T>) => Promise<Partial<T>>` | Before update; return modified DTO |
| `onAfterUpdate` | `(entity: T) => Promise<void>` | After entity is updated |
| `onBeforeRemove` | `(id: number) => Promise<void>` | Before entity deletion |
| `onAfterRemove` | `(id: number) => Promise<void>` | After entity is deleted |

```typescript
@Injectable()
export class UserService extends TypeOrmResourceService(User) {
  constructor(@InjectRepository(User) repo: Repository<User>) {
    super(repo);
  }

  async onBeforeCreate(dto: Partial<User>): Promise<Partial<User>> {
    dto.createdAt = new Date();
    return dto;
  }

  async onAfterCreate(entity: User): Promise<void> {
    await this.notificationService.sendWelcome(entity.email);
  }
}
```

---

## Query Types

### `PageQuery<T>`

```typescript
interface PageQuery<T> {
  page?:    { current: number; size: number };
  filters?: PageFilters<T>;   // supports FilterValue operators
  sort?:    { field: keyof T; order: 'asc' | 'desc' };
}
```

### `PageFilters<T>`

```typescript
type PageFilters<T> = Partial<{
  [K in keyof T]: T[K] | FilterValue;
}>;
```

### `FilterValue`

```typescript
type FilterOperator = 'eq' | 'ne' | 'lt' | 'lte' | 'gt' | 'gte' | 'like' | 'in' | 'between';

interface FilterValue {
  op: FilterOperator;
  value: any;
}
```

### `PageResult<T>`

```typescript
interface PageResult<T> {
  data:  T[];
  total: number;
  page:  number;
  size:  number;
}
```

---

## TypeORM Integration

`@faster-crud/typeorm` provides `TypeOrmResourceService` — a drop-in service with all CRUD methods, lifecycle hooks, soft delete, and advanced filters implemented automatically:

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
  // All 5 CRUD methods + lifecycle hooks + soft delete + advanced filters
  // Override only what you need to customize
}
```

### Soft Delete

Soft delete is auto-detected from TypeORM's `@DeleteDateColumn()`:

```typescript
@Entity()
@Resource('posts')
export class Post {
  @PrimaryGeneratedColumn() id: number;
  @Column() @Col({ label: 'Title' }) title: string;
  @DeleteDateColumn() deletedAt?: Date;  // ← enables soft delete automatically
}
```

### Advanced Filters

Filters support operators beyond simple equality:

```
GET /users?filters[age][op]=gt&filters[age][value]=18
GET /users?filters[name][op]=like&filters[name][value]=john
```

See [[Advanced Filters]] for the full operator reference.
