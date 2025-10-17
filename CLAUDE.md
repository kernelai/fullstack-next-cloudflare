# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A full-stack Next.js 15 application deployed on Cloudflare Workers using the `@opennextjs/cloudflare` adapter. The project uses a feature-based/module-sliced architecture with React Server Components, Server Actions, and Cloudflare's edge infrastructure (D1, R2, Workers AI).

## Essential Commands

### Development Setup
```bash
# First-time setup sequence (CRITICAL ORDER):
pnpm install
pnpm run cf-typegen              # Generate Cloudflare TypeScript bindings
pnpm run db:migrate:local        # Initialize local D1 database
pnpm run build:cf                # Build for Cloudflare Workers

# Daily development (run in separate terminals):
pnpm run wrangler:dev            # Terminal 1: Start Wrangler for D1 access
pnpm run dev                     # Terminal 2: Start Next.js with HMR

# Alternative single-command development (no HMR):
pnpm run dev:cf                  # Combined Cloudflare build + dev server
```

### Database Operations
```bash
# Schema changes workflow:
pnpm run db:generate             # Generate migration after schema change
pnpm run db:generate:named "migration_name"  # Named migration
pnpm run db:migrate:local        # Apply to local database
pnpm run db:migrate:prod         # Apply to production (remote)

# Database inspection:
pnpm run db:studio:local         # Open Drizzle Studio (local DB browser)
pnpm run db:inspect:local        # List local database tables
pnpm run db:inspect:prod         # List production database tables
pnpm run db:reset:local          # Reset and re-migrate local database

# Direct SQL queries:
wrangler d1 execute next-cf-app --local --command="SELECT * FROM todos LIMIT 5"
wrangler d1 execute next-cf-app --remote --command="SELECT COUNT(*) FROM users"
```

### Deployment
```bash
pnpm run deploy                  # Deploy to production
pnpm run deploy:preview          # Deploy to preview environment

# Secrets management:
pnpm run cf:secret BETTER_AUTH_SECRET
echo "value" | wrangler secret put SECRET_NAME
```

### Code Quality
```bash
pnpm run lint                    # Format with Biome (4-space indentation, double quotes)
```

## Architecture & Code Organization

### Feature-Based Module Structure

The codebase follows a strict module-sliced architecture. Each feature module contains:

```
src/modules/{feature}/
├── actions/        # Server Actions (use "use server" directive)
├── components/     # Feature-specific React components
├── schemas/        # Drizzle ORM schemas + Zod validation
├── models/         # TypeScript types and enums
├── utils/          # Feature-specific utilities
├── hooks/          # React hooks (if needed)
└── {feature}.route.ts  # Route constants
```

**Example structure:**
- `src/modules/auth/` - Authentication module (Better Auth + Google OAuth)
- `src/modules/todos/` - Todo CRUD with categories and R2 image uploads
- `src/modules/dashboard/` - Dashboard features

### Core Architecture Patterns

#### 1. Database Access Pattern
**CRITICAL**: Database connections are created per-request using Cloudflare context:

```typescript
import { getDb } from "@/db";

// In Server Actions or API Routes:
const db = await getDb();  // Creates connection from Cloudflare D1 binding
const results = await db.select().from(todos).where(eq(todos.userId, userId));
```

**Key Details:**
- Database binding name: `next_cf_app` (defined in `wrangler.jsonc:20`)
- Connection factory: `src/db/index.ts:5-10`
- Schema exports: `src/db/schema.ts` (re-exports all module schemas)

#### 2. Authentication Pattern
Uses Better Auth with cached singleton pattern:

```typescript
import { requireAuth, getCurrentUser } from "@/modules/auth/utils/auth-utils";

// In Server Actions requiring auth:
const user = await requireAuth();  // Throws if not authenticated

// For optional auth:
const user = await getCurrentUser();  // Returns null if not authenticated
```

**Auth Configuration:**
- Provider: Better Auth with Drizzle adapter (`src/modules/auth/utils/auth-utils.ts:18-44`)
- Methods: Google OAuth + Email/Password
- Session: Cookie-based with `next-js` plugin
- Cached singleton: Auth instance reused across requests

#### 3. Server Actions Pattern
All data mutations use Next.js Server Actions with this structure:

```typescript
"use server";  // CRITICAL: Must be first line

import { revalidatePath } from "next/cache";
import { redirect } from "next/navigation";
import { requireAuth } from "@/modules/auth/utils/auth-utils";
import { getDb } from "@/db";

export async function someAction(formData: FormData) {
    try {
        // 1. Authenticate
        const user = await requireAuth();

        // 2. Validate input (Zod schemas)
        const validated = schema.parse(data);

        // 3. Perform database operation
        const db = await getDb();
        await db.insert(table).values(validated);

        // 4. Revalidate cache and redirect
        revalidatePath("/path");
        redirect("/path");
    } catch (error) {
        // Handle NEXT_REDIRECT separately
        if (error instanceof Error && error.message === "NEXT_REDIRECT") {
            throw error;
        }
        // Handle other errors
        throw new Error(error instanceof Error ? error.message : "Operation failed");
    }
}
```

**Critical Notes:**
- Always re-throw `NEXT_REDIRECT` errors (Next.js uses them for redirects)
- Use `revalidatePath()` before `redirect()` for cache invalidation
- Validate all inputs with Zod schemas before database operations

#### 4. API Routes Pattern
For external API access (non-form submissions):

```typescript
import { getCloudflareContext } from "@opennextjs/cloudflare";
import { headers } from "next/headers";
import handleApiError from "@/lib/api-error";
import { getAuthInstance } from "@/modules/auth/utils/auth-utils";

export async function POST(request: Request) {
    try {
        // 1. Authenticate
        const auth = await getAuthInstance();
        const session = await auth.api.getSession({ headers: await headers() });
        if (!session?.user) {
            return new Response(JSON.stringify({ success: false, error: "Authentication required" }), {
                status: 401,
                headers: { "Content-Type": "application/json" }
            });
        }

        // 2. Access Cloudflare bindings
        const { env } = await getCloudflareContext();

        // 3. Process request
        // ...

        return new Response(JSON.stringify({ success: true, data: result }), {
            status: 200,
            headers: { "Content-Type": "application/json" }
        });
    } catch (error) {
        return handleApiError(error);  // Handles Zod, JSON, and generic errors
    }
}
```

Example: `src/app/api/summarize/route.ts`

#### 5. R2 Storage Pattern
File uploads use R2 object storage:

```typescript
import { uploadToR2 } from "@/lib/r2";

const file = formData.get("image") as File;
const result = await uploadToR2(file, "folder-name");

if (result.success && result.url) {
    // Use result.url (format: https://pub-xxx.r2.dev/folder/file.ext)
}
```

**Key Details:**
- R2 binding name: `next_cf_app_bucket` (defined in `wrangler.jsonc:29`)
- Upload helper: `src/lib/r2.ts:10-63`
- Base URL from environment: `env.CLOUDFLARE_R2_URL`

#### 6. Cloudflare Workers AI Pattern
AI inference at the edge:

```typescript
import { getCloudflareContext } from "@opennextjs/cloudflare";
import { SummarizerService } from "@/services/summarizer.service";

const { env } = await getCloudflareContext();
const service = new SummarizerService(env.AI);
const result = await service.summarize(text, config);
```

**Available Models:**
- `@cf/meta/llama-3.2-1b-instruct` - Text generation (current implementation)
- `@cf/meta/llama-3.2-3b-instruct` - More capable text generation
- `@cf/meta/m2m100-1.2b` - Translation
- `@cf/baai/bge-base-en-v1.5` - Embeddings

See `src/services/summarizer.service.ts` for service pattern.

### Schema and Validation Pattern

Schemas are colocated in module directories:

```typescript
// src/modules/todos/schemas/todo.schema.ts
import { sqliteTable, text, integer } from "drizzle-orm/sqlite-core";
import { createInsertSchema, createSelectSchema } from "drizzle-zod";
import { z } from "zod";

// 1. Define Drizzle schema
export const todos = sqliteTable("todos", {
    id: integer("id").primaryKey({ autoIncrement: true }),
    title: text("title").notNull(),
    userId: text("user_id").notNull().references(() => user.id, { onDelete: "cascade" }),
    // ...
});

// 2. Generate Zod schemas from Drizzle schema
export const insertTodoSchema = createInsertSchema(todos, {
    title: z.string().min(3).max(255),
    // Override/refine specific fields
});

export const selectTodoSchema = createSelectSchema(todos);
export const updateTodoSchema = insertTodoSchema.partial().omit({ id: true, userId: true });

// 3. Export types
export type Todo = typeof todos.$inferSelect;
export type NewTodo = typeof todos.$inferInsert;
```

**Schema Registration:**
All schemas MUST be exported from `src/db/schema.ts` for Drizzle to include them in migrations.

## Critical Configuration Files

### wrangler.jsonc
Cloudflare Workers configuration with all bindings:

**Key Bindings:**
- `next_cf_app` - D1 database (database_id: `757a32d1-5779-4f09-bcf3-b268013395d4`)
- `next_cf_app_bucket` - R2 storage
- `AI` - Workers AI binding
- `VECTORIZE` - Vector database binding (configured but not yet used)

**IMPORTANT**: After modifying `wrangler.jsonc`, ALWAYS run:
```bash
pnpm run cf-typegen  # Regenerates TypeScript bindings
```

### drizzle.config.ts vs drizzle.local.config.ts

**drizzle.config.ts** (Remote/Studio):
- Uses D1 HTTP API with `CLOUDFLARE_ACCOUNT_ID` and `CLOUDFLARE_D1_TOKEN`
- Used by: `pnpm run db:studio`, `pnpm run db:generate`

**drizzle.local.config.ts** (Local Development):
- Auto-discovers local SQLite file in `.wrangler/` directory
- Fallback: `file:./dev.db`
- Used by: `pnpm run db:studio:local`

### Environment Variables

**Development (.dev.vars):**
```bash
CLOUDFLARE_ACCOUNT_ID=        # From Cloudflare dashboard
CLOUDFLARE_D1_TOKEN=          # API token with D1 permissions
CLOUDFLARE_R2_URL=            # R2 public development URL (https://pub-xxx.r2.dev)
BETTER_AUTH_SECRET=           # Generate with: openssl rand -base64 32
GOOGLE_CLIENT_ID=             # From Google Cloud Console
GOOGLE_CLIENT_SECRET=         # From Google Cloud Console
```

**Production (Wrangler Secrets):**
Set via: `echo "value" | wrangler secret put SECRET_NAME`

Required secrets: `BETTER_AUTH_SECRET`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `CLOUDFLARE_R2_URL`

## Database Workflow

### Making Schema Changes

1. **Modify schema file** in appropriate module (e.g., `src/modules/todos/schemas/todo.schema.ts`)
2. **Export schema** from `src/db/schema.ts`
3. **Generate migration**: `pnpm run db:generate:named "add_user_column"`
4. **Review migration** in `src/drizzle/` directory
5. **Apply locally**: `pnpm run db:migrate:local`
6. **Test changes** with `pnpm run db:studio:local`
7. **Commit migration files** (`.sql` files in `src/drizzle/`)
8. **Deploy**: Migrations apply automatically via GitHub Actions or run `pnpm run db:migrate:prod`

### Database Inspection Commands
```bash
# View all tables
pnpm run db:inspect:local
pnpm run db:inspect:prod

# Query data
wrangler d1 execute next-cf-app --local --command="SELECT * FROM todos"

# Export backup
wrangler d1 export next-cf-app --output backup.sql

# Execute SQL file
wrangler d1 execute next-cf-app --local --file=seed.sql
```

## Development Tips

### Cloudflare Context Access
Always use `getCloudflareContext()` to access environment variables and bindings:

```typescript
import { getCloudflareContext } from "@opennextjs/cloudflare";

const { env } = await getCloudflareContext();
// Access: env.next_cf_app, env.next_cf_app_bucket, env.AI, env.BETTER_AUTH_SECRET, etc.
```

### Two-Terminal Development
The recommended workflow uses two terminals:

1. **Terminal 1** (`pnpm run wrangler:dev`): Provides D1 database access on port 8787
2. **Terminal 2** (`pnpm run dev`): Provides Next.js HMR on port 3000

This setup requires `initOpenNextCloudflareForDev()` in `next.config.ts` which:
- Proxies Cloudflare bindings to Next.js dev server
- Enables HMR for rapid development
- Connects to Wrangler's D1 instance

**Why two terminals?**
- Wrangler provides actual D1 database access
- Next.js dev server provides fast HMR
- `@opennextjs/cloudflare` bridges them together

### After Wrangler Config Changes
```bash
pnpm run cf-typegen  # Regenerates worker-configuration.d.ts and cloudflare-env.d.ts
```

### Code Formatting
Uses Biome (not Prettier/ESLint):
- 4-space indentation
- Double quotes
- Auto-organize imports
- Run: `pnpm run lint`

### Form Handling Pattern
Use Zod + React Hook Form for client forms, Server Actions for submission:

```typescript
// Client component
"use client";
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";

const form = useForm({
    resolver: zodResolver(insertTodoSchema),
});

<form action={createTodoAction}>
    {/* form fields */}
</form>
```

## CI/CD Pipeline

GitHub Actions automatically:
1. Builds application with `pnpm run build:cf`
2. Backs up production database (main branch only)
3. Applies database migrations
4. Deploys to Cloudflare Workers
5. Comments PR with preview URL (PRs only)

**Environments:**
- `preview` - Pull requests
- `production` - `main` branch

**Required GitHub Secrets:**
- `CLOUDFLARE_API_TOKEN`
- `CLOUDFLARE_ACCOUNT_ID`
- `BETTER_AUTH_SECRET`
- `GOOGLE_CLIENT_ID`
- `GOOGLE_CLIENT_SECRET`
- `CLOUDFLARE_R2_URL`

## Common Tasks

### Adding a New Feature Module
1. Create directory: `src/modules/{feature}/`
2. Add subdirectories: `actions/`, `components/`, `schemas/`, `models/`
3. Create schemas in `schemas/` directory
4. Export schemas from `src/db/schema.ts`
5. Generate migration: `pnpm run db:generate:named "create_{feature}_table"`
6. Apply migration: `pnpm run db:migrate:local`
7. Create Server Actions in `actions/` directory
8. Build UI components in `components/`

### Testing AI Features
AI endpoints require authentication. Test via browser console:

```javascript
// 1. Login at http://localhost:3000
// 2. Open DevTools Console
// 3. Run:
fetch('/api/summarize', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    credentials: 'include',
    body: JSON.stringify({
        text: "Your long text here...",
        config: { maxLength: 100, style: "concise" }
    })
}).then(r => r.json()).then(console.log);
```

### Debugging Database Issues
```bash
# Check if database exists
wrangler d1 list

# Inspect local D1 database file location
ls -la .wrangler/state/v3/d1/

# Reset and recreate local database
pnpm run db:reset:local

# View schema in Drizzle Studio
pnpm run db:studio:local
```

### Handling NEXT_REDIRECT Errors
Next.js throws special errors for redirects. Always handle them in Server Actions:

```typescript
try {
    // ... action logic
    redirect("/path");
} catch (error) {
    if (error instanceof Error && error.message === "NEXT_REDIRECT") {
        throw error;  // Re-throw, don't catch
    }
    // Handle actual errors
}
```

## Technology Versions

- **Next.js**: 15.4.6 (App Router)
- **React**: 19.1.0
- **Node.js**: 20+
- **TypeScript**: 5.x
- **Drizzle ORM**: 0.44.5
- **Zod**: 4.1.8
- **Better Auth**: 1.3.9
- **TailwindCSS**: 4.x
- **Biome**: 2.2.4

## Important Notes

- Database binding name and R2 bucket binding name are referenced in multiple files (search `!starterconf` comments)
- All Server Actions MUST start with `"use server"` directive
- Always validate inputs with Zod schemas before database operations
- Use `requireAuth()` for protected actions, `getCurrentUser()` for optional auth
- R2 URLs should use custom domains in production (not `pub-xxx.r2.dev`)
- Cloudflare bindings are only available via `getCloudflareContext()`, not `process.env`
