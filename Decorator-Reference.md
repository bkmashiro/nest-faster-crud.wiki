# Decorator Reference

## Class Decorators

### `@Resource(name, options?)`

Marks a class as a CRUD resource. Must be applied for `NestCrudModule` to pick it up.

```typescript
@Resource('users', {
  operations: ['create', 'list', 'get', 'update', 'remove'],
  pagination: { max: 100 },
  guards: [JwtAuthGuard],   // applied to all routes
})
class User { ... }
```

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `operations` | `CrudOperation[]` | all 5 | Which routes to generate |
| `pagination.max` | `number` | `100` | Max allowed page size |
| `guards` | `GuardClass[]` | `[]` | NestJS guards applied to all routes |

---

## Property Decorators

### `@Col(options?)`

Declares a field as part of the CRUD schema. Provides label and UI hints for frontend generation.

```typescript
@Col({
  label: 'Username',
  ui: { widget: 'text', placeholder: 'Enter username', width: 160 },
  list: { sortable: true, filterable: true, width: 120 },
})
username: string;
```

| Option | Description |
|--------|-------------|
| `label` | Human-readable field name |
| `ui.widget` | Form widget hint: `text`, `number-input`, `password`, `email`, `select`, `date-picker`, `textarea`, `switch`, `checkbox` |
| `ui.placeholder` | Form placeholder |
| `ui.options` | Options for `select` widget |
| `list.sortable` | Enable column sorting in table |
| `list.filterable` | Enable column filtering |
| `list.width` | Column pixel width |

---

### `@Deny(...operations)`

Prevents a field from being accepted on the given operations.

```typescript
@Col({ label: 'Role' })
@Deny('create')           // role can't be set on create
role: string;

@Col({ label: 'Verified' })
@Deny('create', 'update') // only settable by internal logic
isVerified: boolean;
```

`operations`: `'create' | 'list' | 'get' | 'update' | 'remove'`

---

### `@Readonly()`

Shorthand for `@Deny('create', 'update')`. Use for server-generated fields.

```typescript
@Col({ label: 'Created At' })
@Readonly()
createdAt: Date;
```

---

### `@Hidden(...views)`

Omits the field from response objects for the given views.

```typescript
@Col({ label: 'Password' })
@Hidden('list', 'get')   // never returned in any response
password: string;

@Col({ label: 'Internal Notes' })
@Hidden('list')          // hidden in table, visible in detail
internalNotes: string;
```

`views`: `'list' | 'get'`

---

### `@Searchable()`

Allows the field to be used as a filter in `GET /resource?filters[field]=...` queries.

```typescript
@Col({ label: 'Username' })
@Searchable()
username: string;
```

---

### `@Ignore()`

Completely excludes the field from all CRUD operations, metadata, and responses.

```typescript
@Ignore()
_internalCache: Map<string, any>;
```

---

### `@AdminOnly(...operations)`

Marks that a field requires admin privileges for the given operations. Stores metadata for codegen; enforce via guards in your service.

```typescript
@Col({ label: 'Role' })
@AdminOnly('update')   // stored in meta; enforce in service
role: string;
```

---

## Rule Decorators

All `@Rule.*` decorators add runtime validation run during `this.validateCreate()` / `this.validateUpdate()` in your service.

### `@Rule.required(message?)`
Field must not be `undefined`, `null`, or empty string.

### `@Rule.length(min, max, message?)`
String length must be within range.

### `@Rule.range(min, max, message?)`
Numeric value must be within range.

### `@Rule.email(message?)`
String must match email format.

### `@Rule.pattern(regex, message?)`
String must match the given regular expression.
