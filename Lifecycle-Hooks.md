# Lifecycle Hooks

Lifecycle hooks let you run custom logic before and after CRUD operations without overriding the entire method.

## Available Hooks

| Hook | Signature | Description |
|------|-----------|-------------|
| `onBeforeCreate` | `(dto: Partial<T>) => Promise<Partial<T>>` | Transform DTO before creation. Must return the (modified) DTO. |
| `onAfterCreate` | `(entity: T) => Promise<void>` | Run side effects after entity is saved (notifications, audit logs). |
| `onBeforeUpdate` | `(id: number, dto: Partial<T>) => Promise<Partial<T>>` | Transform DTO before update. Must return the (modified) DTO. |
| `onAfterUpdate` | `(entity: T) => Promise<void>` | Run side effects after entity is updated. |
| `onBeforeRemove` | `(id: number) => Promise<void>` | Validate or clean up before deletion. |
| `onAfterRemove` | `(id: number) => Promise<void>` | Clean up after deletion (remove related data, log). |

## Example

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

  async onBeforeCreate(dto: Partial<User>): Promise<Partial<User>> {
    dto.createdAt = new Date();
    return dto;
  }

  async onAfterCreate(entity: User): Promise<void> {
    console.log(`User ${entity.username} created`);
  }

  async onBeforeRemove(id: number): Promise<void> {
    // Check for related records before allowing delete
    const hasOrders = await this.orderRepo.count({ where: { userId: id } });
    if (hasOrders) throw new Error('Cannot delete user with existing orders');
  }
}
```

## Execution Flow

```
create(dto)
  │
  ├─ onBeforeCreate(dto)  →  modified dto
  ├─ validateCreate(dto)
  ├─ repo.save(entity)
  └─ onAfterCreate(entity)

update(id, dto)
  │
  ├─ onBeforeUpdate(id, dto)  →  modified dto
  ├─ repo.save(entity)
  └─ onAfterUpdate(entity)

remove(id)
  │
  ├─ onBeforeRemove(id)
  ├─ repo.delete(id)  or  repo.softDelete(id)
  └─ onAfterRemove(id)
```

All hooks have default no-op implementations. Override only the ones you need.
