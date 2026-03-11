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
// → Swagger docs auto-generated from decorators
```

---

## Packages

| Package | Version | Description |
|---------|---------|-------------|
| [`@faster-crud/core`](https://npmjs.com/package/@faster-crud/core) | [![npm](https://img.shields.io/npm/v/@faster-crud/core?style=flat-square)](https://npmjs.com/package/@faster-crud/core) | Decorators, types, metadata — zero framework deps |
| [`@faster-crud/nest`](https://npmjs.com/package/@faster-crud/nest) | [![npm](https://img.shields.io/npm/v/@faster-crud/nest?style=flat-square)](https://npmjs.com/package/@faster-crud/nest) | NestJS module + auto-generated controllers |
| `@faster-crud/typeorm` | TypeORM adapter — soft delete, advanced filters, lifecycle hooks |
| `@faster-crud/gen` | CLI code generator — scaffold resources from the command line |
| `@faster-crud/hono` | Hono adapter — use @faster-crud on Bun, Deno, Cloudflare Workers |
| `@faster-crud/vue` | _coming soon_ | Vue 3 + Naive UI component library |

## Quick Links

- [[Getting Started]]
- [[Decorator Reference]]
- [[ResourceService API]]
- [[Lifecycle Hooks]]
- [[Advanced Filters]]
- [[Architecture]]
- [[Roadmap]]
