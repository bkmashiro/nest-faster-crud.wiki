# Roadmap

## Phase 1 — Core + NestJS Integration (Complete)

- `@faster-crud/core` v0.1.0 — all decorators, types, metadata system
- `@faster-crud/nest` v0.1.1 — `NestCrudModule`, `ResourceService` mixin, auto controller
- `bkmashiro/nest-faster-crud-template` — ready-to-use NestJS starter

## Phase 2 — Database Adapters + Tooling (Complete)

- `@faster-crud/typeorm` — TypeORM adapter with repository-backed service
  - Soft delete (auto-detected from `@DeleteDateColumn`)
  - Advanced filter operators (`eq`, `ne`, `gt`, `gte`, `lt`, `lte`, `like`, `in`, `between`)
  - Lifecycle hooks (`onBeforeCreate`, `onAfterCreate`, `onBeforeUpdate`, `onAfterUpdate`, `onBeforeRemove`, `onAfterRemove`)
- `@faster-crud/gen` — CLI code generator
  - `npx fcrud add <Name> --fields "field:type,..." --outdir <path>`
  - Generates entity + service + module with TypeORM integration
- `@faster-crud/hono` — Hono framework adapter
  - Works on Bun, Deno, Cloudflare Workers, Node.js
  - `HonoCrudRouter(Entity, service)` for instant REST endpoints
- Swagger auto-integration — `@ApiProperty` generated from `@Col` / `@Rule` metadata
- class-validator auto-integration — validation decorators applied from `@Rule` metadata

## Phase 3 — Vue Component Library

**`@faster-crud/vue`** — Vue 3 + Naive UI component library that reads entity metadata to auto-configure UI.

Components:
- `CrudPage` — full CRUD page (table + modal form + search)
- `CrudTable` — configurable NDataTable (columns from `@Col` metadata)
- `CrudForm` — configurable NForm (widgets from `ui.widget`)
- `useCrud(api, meta)` — composable for pagination state, form state, CRUD actions

## Future

- `@faster-crud/prisma` — Prisma adapter for `ResourceService`
- React + shadcn/ui frontend template
- WebSocket support for real-time CRUD updates
- Extended codegen CLI — generate typed frontend components from running server
