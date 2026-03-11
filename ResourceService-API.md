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

## Query Types

### `PageQuery<T>`

```typescript
interface PageQuery<T> {
  page?:    { current: number; size: number };
  filters?: Partial<T>;   // only @Searchable fields honored
  sort?:    { field: keyof T; order: 'asc' | 'desc' };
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

## TypeORM Integration (Phase 2)

In Phase 2, `@faster-crud/typeorm` will provide a drop-in `TypeOrmResourceService(Entity, repo)` that handles all database queries automatically:

```typescript
// Phase 2 (coming soon)
@Injectable()
export class UserService extends TypeOrmResourceService(User, UserRepository) {
  // All 5 methods implemented automatically
  // Override only what you need to customize
}
```
