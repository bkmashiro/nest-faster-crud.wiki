# Advanced Filters

The `@faster-crud/typeorm` adapter supports advanced filter operators beyond simple equality matching.

## Operators

| Operator | Description | Example Value |
|----------|-------------|---------------|
| `eq` | Equals (default) | `5` |
| `ne` | Not equals | `'admin'` |
| `gt` | Greater than | `18` |
| `gte` | Greater than or equal | `18` |
| `lt` | Less than | `100` |
| `lte` | Less than or equal | `50` |
| `like` | Substring match (wraps with `%`) | `'john'` |
| `in` | Value in array | `[1, 2, 3]` |
| `between` | Range (inclusive) | `[10, 100]` |

## HTTP Query Syntax

```
# Simple equality (no operator needed)
GET /users?filters[role]=admin

# With operator
GET /users?filters[age][op]=gt&filters[age][value]=18
GET /users?filters[name][op]=like&filters[name][value]=john
GET /users?filters[status][op]=in&filters[status][value]=active,pending
GET /users?filters[price][op]=between&filters[price][value]=10,100
```

## Programmatic Usage

```typescript
import { PageQuery, FilterValue } from '@faster-crud/core';

const query: PageQuery<User> = {
  filters: {
    age: { op: 'gte', value: 18 },
    name: { op: 'like', value: 'john' },
    status: { op: 'in', value: ['active', 'pending'] },
    createdAt: { op: 'between', value: [startDate, endDate] },
  },
  page: { current: 1, size: 20 },
};
```

## Types

```typescript
type FilterOperator = 'eq' | 'ne' | 'lt' | 'lte' | 'gt' | 'gte' | 'like' | 'in' | 'between';

interface FilterValue {
  op: FilterOperator;
  value: any;
}

// Filters accept either a direct value (eq) or a FilterValue object
type PageFilters<T> = Partial<{
  [K in keyof T]: T[K] | FilterValue;
}>;
```

## TypeORM Mapping

Each operator maps to the corresponding TypeORM `FindOperator`:

| Filter Operator | TypeORM Function |
|----------------|-----------------|
| `eq` | Direct value |
| `ne` | `Not(value)` |
| `lt` | `LessThan(value)` |
| `lte` | `LessThanOrEqual(value)` |
| `gt` | `MoreThan(value)` |
| `gte` | `MoreThanOrEqual(value)` |
| `like` | `Like('%value%')` |
| `in` | `In(values)` |
| `between` | `Between(min, max)` |
