# Architecture

## Overview

```
┌─────────────────────────────────────────────────┐
│                  Your Entity Class               │
│                                                  │
│  @Resource('users')                              │
│  class User {                                    │
│    @Col() @Rule.required() @Searchable()         │
│    username: string;                             │
│                                                  │
│    @Col() @Deny('create') @Hidden('list')        │
│    role: string;                                 │
│  }                                               │
└───────────────────┬─────────────────────────────┘
                    │ reflect-metadata
          ┌─────────┴──────────┐
          │                    │
          ▼                    ▼
┌──────────────────┐  ┌───────────────────────────┐
│ @faster-crud/    │  │ TypeScript type system     │
│ nest             │  │                            │
│                  │  │ (Phase 3 codegen)          │
│ NestCrudModule   │  │ → CreateDto<User>          │
│  ↓               │  │ → UpdateDto<User>          │
│ CrudController   │  │ → UserListItem             │
│  POST /users     │  └───────────┬───────────────┘
│  GET  /users     │              │
│  PATCH /users/:id│              ▼
│  ...             │  ┌───────────────────────────┐
│                  │  │ @faster-crud/gen (Phase 3) │
│ GET /__crud/meta │  │                            │
│  → JSON schema   │──│ npx @faster-crud/gen       │
└──────────────────┘  │  --from http://localhost   │
                       │  --ui vue-naive            │
                       │  → UserPage.vue            │
                       │  → UserForm.vue            │
                       │  → UserTable.vue           │
                       │  → user.api.ts             │
                       └───────────────────────────┘
```

## Package Responsibilities

### `@faster-crud/core`

- **Decorators**: `@Resource`, `@Col`, `@Deny`, `@Readonly`, `@Hidden`, `@Searchable`, `@Ignore`, `@AdminOnly`, `@Rule.*`
- **Metadata storage**: `Reflect.defineMetadata` / `Reflect.getMetadata` with Symbol keys
- **Types**: `FieldMeta`, `ResourceMeta`, `PageQuery<T>`, `PageResult<T>`, etc.
- **Utils**: `getResourceMeta(entity)`, `getFieldsMeta(entity)`
- **Zero deps** besides `reflect-metadata`; works in any TS environment

### `@faster-crud/nest`

- **`NestCrudModule.forFeature([])`**: Dynamic module that creates controllers
- **`CrudControllerFactory`**: Builds NestJS `@Controller` classes at runtime with proper decorators
- **`ResourceService(Entity)`**: Abstract base mixin with `validateCreate`, `filterForView`, metadata access
- **`GET /__crud/meta`**: Exposes full ResourceMeta as JSON for codegen

### `@faster-crud/vue` _(Phase 2)_

- **`CrudPage.vue`**: Complete CRUD page (table + modal form)
- **`CrudTable.vue`**: NDataTable auto-configured from field metadata
- **`CrudForm.vue`**: NForm with auto-mapped widgets
- **`useCrud(api, meta)`**: Composable for CRUD state

### `@faster-crud/gen` _(Phase 3)_

- CLI: `npx @faster-crud/gen --from <url> --ui vue-naive --out ./views`
- Reads `GET /__crud/meta` from a running server
- Generates typed Vue+NaiveUI components
- Template system: built-in `vue-naive`, extensible with custom templates

## Metadata Flow

```
@Col({ label: 'Username' }) on User.username
    │
    ▼
Reflect.defineMetadata(FIELDS_META, { username: { key, type, label, ... } }, User.prototype)

@Resource('users') on User
    │
    ▼
reads FIELDS_META from User.prototype
Reflect.defineMetadata(RESOURCE_META, { name, operations, fields }, User)

NestCrudModule.forFeature([{ resource: User, service: UserService }])
    │
    ▼
getResourceMeta(User) → ResourceMeta
CrudControllerFactory.create(User, UserService) → @Controller('users') class
    │
    ▼
NestJS DI injects the controller
Routes: POST/GET/GET:id/PATCH:id/DELETE:id /users
```
