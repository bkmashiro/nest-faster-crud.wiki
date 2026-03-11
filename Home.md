# @faster-crud

**End-to-end type-safe CRUD for NestJS — decorator-driven API generation + auto-generated frontend components.**

Write your entity once, get REST API, validation, and frontend components for free.

```typescript
@Resource('users')
class User {
  @Col({ label: 'Username' }) @Rule.required() @Searchable()
  username: string;

  @Col({ label: 'Role' }) @Deny('create')
  role: string;

  @Col({ label: 'Password' }) @Hidden('list', 'get')
  password: string;
}
// → POST/GET/PATCH/DELETE /users, auto-validated, auto-filtered
// → CrudPage component that matches your entity
```

---

## Packages

| Package | Version | Description |
|---------|---------|-------------|
| [`@faster-crud/core`](https://npmjs.com/package/@faster-crud/core) | [![npm](https://img.shields.io/npm/v/@faster-crud/core?style=flat-square)](https://npmjs.com/package/@faster-crud/core) | Decorators, types, metadata — zero framework deps |
| [`@faster-crud/nest`](https://npmjs.com/package/@faster-crud/nest) | [![npm](https://img.shields.io/npm/v/@faster-crud/nest?style=flat-square)](https://npmjs.com/package/@faster-crud/nest) | NestJS module + auto-generated controllers |
| `@faster-crud/vue` | _coming soon_ | Vue 3 + Naive UI component library |
| `@faster-crud/gen` | _Phase 3_ | CLI codegen — generate typed Vue components from running server |

## Quick Links

- [[Getting Started]]
- [[Decorator Reference]]
- [[ResourceService API]]
- [[Architecture]]
- [[Roadmap]]
