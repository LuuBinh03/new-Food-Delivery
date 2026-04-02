# Drizzle ORM — Concise & Comprehensive Guide

## What is Drizzle ORM?

Drizzle ORM is a lightweight, type-safe TypeScript/JavaScript ORM that gives you SQL-like query building with full TypeScript inference. It is headless (no CLI required at runtime), zero-dependency at its core, and works with many SQL databases.

---

## 1. Schema Definition

Schemas are written in TypeScript using helper functions that map directly to SQL columns. The schema file is the single source of truth for both the database structure and TypeScript types.

```ts
// src/db/schema.ts
import { pgTable, serial, varchar, integer, timestamp } from "drizzle-orm/pg-core";

export const users = pgTable("users", {
  id:        serial("id").primaryKey(),
  name:      varchar("name", { length: 255 }).notNull(),
  email:     varchar("email", { length: 255 }).notNull().unique(),
  createdAt: timestamp("created_at").defaultNow(),
});

export const orders = pgTable("orders", {
  id:     serial("id").primaryKey(),
  userId: integer("user_id").notNull().references(() => users.id),
  total:  integer("total").notNull(),
});
```

### Column helpers by dialect

| Dialect    | Import path                  |
|------------|------------------------------|
| PostgreSQL | `drizzle-orm/pg-core`        |
| MySQL      | `drizzle-orm/mysql-core`     |
| SQLite     | `drizzle-orm/sqlite-core`    |

---

## 2. Database Drivers

Drizzle wraps existing Node.js/edge database drivers; you install both Drizzle and the driver.

```ts
// src/db/index.ts
import { drizzle } from "drizzle-orm/node-postgres";
import { Pool }    from "pg";
import * as schema from "./schema";

const pool = new Pool({ connectionString: process.env.DATABASE_URL });
export const db = drizzle(pool, { schema });
```

### Common driver adapters

| Database        | Driver package        | Drizzle adapter import                   |
|-----------------|-----------------------|------------------------------------------|
| PostgreSQL      | `pg`                  | `drizzle-orm/node-postgres`              |
| PostgreSQL      | `postgres` (js)       | `drizzle-orm/postgres-js`                |
| MySQL           | `mysql2`              | `drizzle-orm/mysql2`                     |
| SQLite (Node)   | `better-sqlite3`      | `drizzle-orm/better-sqlite3`             |
| SQLite (Bun)    | `bun:sqlite`          | `drizzle-orm/bun-sqlite`                 |
| Turso / libSQL  | `@libsql/client`      | `drizzle-orm/libsql`                     |
| Neon serverless | `@neondatabase/serverless` | `drizzle-orm/neon-serverless`       |

---

## 3. Query Building

Drizzle's query API mirrors SQL closely.

### Select

```ts
import { eq, and, gt } from "drizzle-orm";

// All rows
const allUsers = await db.select().from(users);

// With filter
const user = await db.select().from(users).where(eq(users.id, 1));

// Join
const result = await db
  .select({ userName: users.name, orderTotal: orders.total })
  .from(orders)
  .innerJoin(users, eq(orders.userId, users.id))
  .where(gt(orders.total, 100));
```

### Relational Queries (Query API)

The optional Query API provides a higher-level, object-graph style:

```ts
const userWithOrders = await db.query.users.findFirst({
  where: eq(users.id, 1),
  with:  { orders: true },
});
```

> Requires passing `{ schema }` when calling `drizzle()`.

### Insert

```ts
const [newUser] = await db
  .insert(users)
  .values({ name: "Alice", email: "alice@example.com" })
  .returning();
```

### Update

```ts
await db
  .update(users)
  .set({ name: "Alice Smith" })
  .where(eq(users.id, newUser.id));
```

### Delete

```ts
await db.delete(users).where(eq(users.id, newUser.id));
```

---

## 4. Type Safety

Drizzle infers TypeScript types automatically from the schema — no manual type declarations needed.

```ts
import { InferSelectModel, InferInsertModel } from "drizzle-orm";

type User       = InferSelectModel<typeof users>;  // { id: number; name: string; email: string; createdAt: Date | null }
type NewUser    = InferInsertModel<typeof users>;  // { name: string; email: string; id?: number; createdAt?: Date }
```

- Query results are fully typed — mismatched field names cause compile errors.
- Filter operators (`eq`, `gt`, `like`, etc.) are also typed to match column types.

---

## 5. Migrations

Drizzle Kit is a companion CLI tool for generating and running SQL migrations from the schema.

### Installation

```bash
npm install -D drizzle-kit
```

### Configuration (`drizzle.config.ts`)

```ts
import { defineConfig } from "drizzle-kit";

export default defineConfig({
  schema:    "./src/db/schema.ts",
  out:       "./drizzle",           // migration output folder
  dialect:   "postgresql",
  dbCredentials: {
    url: process.env.DATABASE_URL!,
  },
});
```

### Workflow

```bash
# 1. Generate SQL migration files from schema changes
npx drizzle-kit generate

# 2. Apply migrations to the database
npx drizzle-kit migrate

# 3. (Optional) Push schema directly to DB without migration files (dev only)
npx drizzle-kit push

# 4. Open Drizzle Studio — a GUI to inspect the database
npx drizzle-kit studio
```

Generated migration files are plain `.sql` files stored in the `out` directory and can be committed to version control.

---

## 6. Transactions

```ts
await db.transaction(async (tx) => {
  const [user] = await tx.insert(users).values({ name: "Bob", email: "bob@example.com" }).returning();
  await tx.insert(orders).values({ userId: user.id, total: 250 });
});
```

---

## 7. Typical Application Workflow

```
┌──────────────────────────────────────────────┐
│  1. Define schema (schema.ts)                │
│     └─ pgTable / mysqlTable / sqliteTable    │
│                                              │
│  2. Create DB connection (db/index.ts)       │
│     └─ drizzle(driver, { schema })           │
│                                              │
│  3. Generate & apply migrations              │
│     └─ drizzle-kit generate → migrate        │
│                                              │
│  4. Use db in application code               │
│     └─ db.select / insert / update / delete  │
│     └─ db.query.* (relational API)           │
│     └─ db.transaction(...)                   │
│                                              │
│  5. Types are inferred automatically         │
│     └─ InferSelectModel / InferInsertModel   │
└──────────────────────────────────────────────┘
```

---

## 8. Key Advantages

| Feature              | Description                                                          |
|----------------------|----------------------------------------------------------------------|
| **Type safety**      | Full end-to-end TypeScript inference with zero manual type writing   |
| **SQL-like API**     | Queries read like SQL — minimal magic, easy to debug                 |
| **Lightweight**      | No code generation at runtime; tree-shakable                        |
| **Flexible drivers** | Works with every major SQL database and serverless/edge runtimes     |
| **Plain SQL output** | Migrations are plain `.sql` — no proprietary formats                |
| **Dual query API**   | Low-level builder + high-level relational query API                  |

---

## 9. Quick Reference

```ts
import { drizzle }    from "drizzle-orm/node-postgres";
import { eq, like }   from "drizzle-orm";
import { Pool }        from "pg";
import { users }       from "./schema";

const db = drizzle(new Pool({ connectionString: process.env.DATABASE_URL }), { schema: { users } });

// SELECT
await db.select().from(users).where(like(users.name, "%Alice%"));

// INSERT
await db.insert(users).values({ name: "Carol", email: "carol@example.com" }).returning();

// UPDATE
await db.update(users).set({ name: "Carol J." }).where(eq(users.id, 3));

// DELETE
await db.delete(users).where(eq(users.id, 3));
```

---

*Drizzle ORM docs: https://orm.drizzle.team*
