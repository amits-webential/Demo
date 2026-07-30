# Ask Hayley API — Developer Guide

This is a plain-language guide to the framework built on top of NestJS for this project. It's
written for a developer picking up the codebase for the first time — it explains how things are
wired together and how to build a new module the same way `jobs` was built, without having to
reverse-engineer the core framework code first.

Read this alongside `src/modules/job/` — every pattern described here is implemented there, so
when in doubt, go look at how the job module does it.

---

## 1. Setting up the project

1. Install dependencies:
   ```
   npm install
   ```
2. Copy the environment template and fill in your local database/Redis details:
   ```
   copy .env.example .env
   ```
3. Create the three MySQL databases (see section 2) and make sure Redis is running locally.
4. Start the dev server (auto-restarts on file changes):
   ```
   npm run start:dev
   ```
5. Swagger API docs are available at `http://localhost:3000/docs` once the server is running.

In development, TypeORM's `synchronize` option is on, meaning it creates/updates tables to match
your entity files automatically — you do not need to hand-write `CREATE TABLE` statements while
building a module. `synchronize` is switched off in production (see `database.module.ts`); a real
migration workflow will be needed before this goes anywhere near production.

---

## 2. Environment file & the three databases

Only **database connection details and secrets** belong in `.env` — everything else (feature
flags, business settings, etc.) is meant to live in the `settings` table in the database instead,
so dev/staging/production can differ without a redeploy. See `.env.example` for the full list.

The platform uses three separate MySQL databases, matching the architecture doc:

| Connection name | Env prefix | Purpose |
|---|---|---|
| `main` | `DB_MAIN_*` | Real business data — users, businesses, jobs, invoices, quotes, etc. |
| `log` | `DB_LOG_*` | Activity/audit log tables only (`log_jobs`, `log_invoices`, ...). No foreign keys. |
| `ai` | `DB_AI_*` | AI/voice assistant data — sessions, transcripts, summaries. Not built out yet. |

Each needs its own `HOST`/`PORT`/`USER`/`PASSWORD`/`DATABASE` values in `.env` (see
`database.module.ts` for the exact variable names). When you inject a repository for an entity,
you tell TypeORM which of the three connections it lives in:

```ts
@InjectRepository(Job, 'main') repo: Repository<Job>
```

Get the connection name wrong and TypeORM will either fail to find the table or create it in the
wrong database — always double check the second argument.

---

## 3. What each major npm package is for

| Package | Why it's here |
|---|---|
| `@nestjs/*` (common, core, platform-express) | The web framework itself — routing, DI, request pipeline. |
| `@nestjs/config` | Reads `.env` into a typed `ConfigService`. |
| `@nestjs/typeorm` + `typeorm` + `mysql2` | ORM and MySQL driver — entities, repositories, query builder, the three DB connections. |
| `@nestjs/swagger` + `swagger-ui-express` | Auto-generates the `/docs` API documentation from `@ActionRoute()`/`@ApiTags()` decorators. |
| `@nestjs/jwt` | Signs/verifies the login JWT used by `JwtAuthGuard`. |
| `class-validator` / `class-transformer` | Pulled in by Nest's built-in `ValidationPipe`; the framework's own field-rule validation (see section 10) does **not** depend on these — they're just standard Nest plumbing. |
| `ioredis` | Redis client, wrapped by `RedisService`. |
| `ulid` | Generates the `public_id` for every record (see `core/id/public-id.util.ts`). |
| `winston` + `winston-daily-rotate-file` | Per-business, per-day system log files (see section 13). |
| `luxon` | UTC ↔ user-timezone conversion in `TimezoneInterceptor`. |

---

## 4. How Redis is used today

Redis is **never** the source of truth — MySQL always is. Right now, the only thing actually
wired up is:

- **Settings cache** (`SettingsService`): reads/writes go to the `settings` table in MySQL, but
  are cached in Redis under the key `settings:<key>` for 1 hour (`CACHE_TTL_SECONDS` in
  `settings.service.ts`).

The architecture doc lists more Redis use cases (sessions, OTP, rate limiting, dashboard caching,
temporary AI context, queues) — those are **planned, not implemented yet**. `RedisService`
(`core/redis/redis.service.ts`) is a plain `ioredis` client, so building any of those later is just
using the normal Redis commands (`set`, `get`, `expire`, etc.) through it.

**When do you need to clear it?** Because everything uses a TTL, keys expire and disappear on
their own — you should almost never need to clear anything by hand. The one case where it matters:
if you ever update a row in the `settings` table directly in the database (instead of going
through `SettingsService.set()`), the old cached value will keep being served for up to an hour.

**How to clear it:**
- Preferred: call `SettingsService.set(key, value)` instead of writing to the DB directly — it
  updates the cache immediately.
- Targeted manual clear (dev): `redis-cli DEL settings:<key>`, or programmatically
  `redisService.del('settings:<key>')` since `RedisService` exposes every normal `ioredis` command.
- Avoid `FLUSHALL`/`FLUSHDB` outside of local development — on a shared Redis instance it would
  wipe unrelated keys too (sessions, rate limits, etc., once those exist).

---

## 5. Folder structure

```
src/
  core/            ← framework internals — you should rarely need to edit these
    context/       ← per-request tenant context (bus_id/workspace_id/user/timezone)
    database/      ← the 3 DB connections, BaseEntity/TenantEntity
    repository/    ← BaseRepository (list/get/create/update/delete + auto scoping + auto logging)
    validation/     ← ValidationService (definition-driven field rules)
    definition/     ← ActionDefinition type, @ActionRoute() decorator, ActionRegistryService
    decorators/     ← @ActionPayload() (merges params+query+body)
    logging/        ← ActivityLogService (audit DB), SystemLoggerService (per-business log files)
    interceptors/    ← response envelope, timezone conversion
    guards/          ← ApiKeyGuard, JwtAuthGuard
    redis/, settings/
  modules/
    job/            ← the reference module — copy this shape for every new module
  assets/           ← static files (logos, icons, etc.)
```

---

## 6. How to create a new module

Use `src/modules/job/` as the template. Say you're building `quotes` — you'd create
`src/modules/quote/` with these files:

1. **`quote.entity.ts`** — extends `TenantEntity` (gives you `id`, `public_id`, `bus_id`,
   `workspace_id`, `created_date`, `updated_date` for free). Add your own columns.
2. **`quote.definition.ts`** — one `ActionDefinition` per action (`list`, `get`, `create`,
   `update`, `changeStatus`, `delete`, or whatever your module needs). Each key here **must**
   match a method name on `QuoteController` and `QuoteService` — that's what lets the AI call the
   service directly later using the same name it would hit over HTTP. See `job.definition.ts`.
3. **`quote.repository.ts`** — extends `BaseRepository<Quote>`. Set `protected alias = 'quote'`
   and `protected logTable = 'log_quotes'` (or leave `logTable` unset if you don't want automatic
   activity logging for this table).
4. **`quote.service.ts`** — all business logic. Each public method takes the single merged payload
   object and calls into `quoteRepository`. No separate helper file — if a method needs breaking
   up, add a `private` method on the same class.
5. **`quote.controller.ts`** — one line per action:
   ```ts
   @ActionRoute(QuoteDefinitions.create)
   create(@ActionPayload() payload: Record<string, any>) {
     return this.quoteService.create(payload);
   }
   ```
6. **`entities/quote-log.entity.ts`** — a plain entity registered on the `'log'` connection
   (mirrors `job-log.entity.ts`) so `synchronize` creates the `log_quotes` table shape in dev.
7. **`quote.module.ts`** — registers the entities (on the right connections), controller, service,
   repository.
8. Add `QuoteModule` to the `imports` array in `app.module.ts`.

That's it — pagination, search, tenant scoping, and activity logging all come for free from
`BaseRepository`.

---

## 7. Handling multiple tables in one module

Some modules need more than one table — e.g. `jobs` also has `jobs_products`. The rule is: **the
framework never fans a single save out across tables automatically.** You write that
orchestration explicitly, one repository call per table, inside the service method. See the
comment in `job.service.ts`'s `create()` method for where this goes:

```ts
async create(payload: Record<string, any>): Promise<Job> {
  // ...validate...
  const job = await this.jobRepository.create({ ... });

  if (payload.products?.length) {
    await this.jobProductRepository.createMany(job.id, payload.products);
  }

  return job;
}
```

Each child table gets its own entity + repository the same way the parent does, if it needs
tenant scoping, pagination, or logging. If it's simpler data that doesn't need its own audit
trail, you can just use the injected TypeORM `Repository<JobProduct>` directly without wrapping it
in `BaseRepository`.

**Important caveat:** right now, writing to two tables in two separate repository calls is **not**
wrapped in a database transaction automatically. If the second write fails, the first one is not
rolled back. Until the framework grows a built-in transaction helper, wrap multi-table writes
yourself using TypeORM's `DataSource.transaction()` on the `'main'` connection when atomicity
actually matters (e.g. money-related writes like invoices + payments).

---

## 8. Calling another service from a different module

Example: creating a job should also create a draft invoice, so `JobService` needs to call
`InvoiceService`.

1. In `InvoiceModule`, export the service so other modules are allowed to use it:
   ```ts
   @Module({
     providers: [InvoiceService, InvoiceRepository],
     exports: [InvoiceService],
   })
   export class InvoiceModule {}
   ```
2. In `JobModule`, import `InvoiceModule`:
   ```ts
   @Module({
     imports: [TypeOrmModule.forFeature([Job, JobProduct], 'main'), InvoiceModule],
     ...
   })
   export class JobModule {}
   ```
3. Inject it into `JobService` like any other dependency:
   ```ts
   constructor(
     private readonly jobRepository: JobRepository,
     private readonly invoiceService: InvoiceService,
   ) {}

   async create(payload: Record<string, any>) {
     const job = await this.jobRepository.create({ ... });
     await this.invoiceService.create({ jobId: job.id, ... });
     return job;
   }
   ```

Always call the other module's **service**, never its repository directly — that keeps each
module's business rules and validation in one place. If two modules ever need to call *each
other* (a real circular dependency), use Nest's `forwardRef()` on both sides' module imports.

---

## 9. Overriding or extending default behaviour

The framework never claims to handle every case — here's the ladder of options, from lightest to
heaviest.

**a) Per-call options (no code changes to the base class needed)**
Every write on `BaseRepository` takes an options object:
```ts
await this.jobRepository.updateByPublicId(publicId, data, {
  skipBusScope: true,       // don't add WHERE bus_id = ?
  skipWorkspaceScope: true, // don't add WHERE workspace_id = ?
  skipLog: true,            // don't write an activity log row for this call
  logCode: 'change_status', // override the auto-derived log code
  logDescription: '...',    // override the auto-generated description
});
```

**b) Override a hook method**
`BaseRepository.buildLogDescription(code, before, after)` is called to generate the activity log
description unless you passed `logDescription` explicitly. Override it in your repository subclass
for a nicer message than the generic default:
```ts
protected buildLogDescription(code: string, before: any, after: any): string {
  return `${code} job "${after?.jobTitle ?? before?.jobTitle}"`;
}
```

**c) Override the whole method, optionally calling `super`**
Because `JobRepository extends BaseRepository<Job>`, you can override `list()`, `create()`, etc.
directly — call `super.list(options)` and post-process the result if you just need to add
something on top, or skip `super` entirely and write the query by hand if the shape is too
different (e.g. a list that needs a join). This is plain TypeScript inheritance, nothing
framework-specific.

**d) Custom validation**
Field rules in a `*.definition.ts` file support a `custom` type with your own function — this is
how you handle anything the built-in rule types (`required`, `email`, `maxLength`, etc.) can't
express, including rules that need a database lookup:
```ts
jobStatus: [
  { type: 'custom', validator: validateJobStatus, message: 'Job status is not valid' },
],
```
See `job.definition.ts` for a real example.

**e) Escape hatch — write plain code**
For anything that doesn't fit the list/get/create/update/delete shape at all (bulk import, a
report, a multi-step wizard), just write a normal service method using the repository/query
builder/raw SQL directly. The framework doesn't need to own every operation.

---

## 10. How authentication works

Two credentials travel with every authenticated request:

1. **API access key** — sent in the `x-dtk` header (deliberately not named anything obvious).
   Checked first by `ApiKeyGuard`. **Currently a stub**: it only checks the header is present, not
   yet verified against a real device-key record — the device public/private-key challenge-response
   handshake described in the architecture doc isn't built yet (see the `TODO` in
   `core/guards/api-key.guard.ts`).
2. **JWT** — sent as `Authorization: Bearer <token>`, issued at login, checked by `JwtAuthGuard`.
   On success it decodes `userId`/`busId`/`workspaceId`/`timezone` from the token and writes them
   into the current request's tenant context — this is what makes `bus_id`/`workspace_id` scoping
   in `BaseRepository` work automatically without you passing them around.

Guards run in the order you list them:
```ts
@UseGuards(ApiKeyGuard, JwtAuthGuard)
```
means the API key is checked first; if that fails, the JWT is never even looked at.

**Not implemented yet**, called out honestly so nobody assumes otherwise: the 30-day sliding
expiry (extending the token's life on activity) and the device-key challenge/response
verification. Both are next-phase work on the auth guards.

---

## 11. Creating a public API (no JWT, but API key still required)

Routes like signup, login, and forgot-password must work without a JWT (the user doesn't have one
yet) but should still require the API access key, since that identifies the calling device/app.

Just leave `JwtAuthGuard` off that controller (or that specific method):

```ts
@Controller('auth')
@UseGuards(ApiKeyGuard) // API key required, no JWT
export class AuthController {
  @Post('login')
  login(@Body() body: Record<string, any>) { ... }
}
```

If a controller needs a **mix** of public and protected routes, put `ApiKeyGuard` on the class
(applies to everything) and add `@UseGuards(JwtAuthGuard)` only on the specific methods that need
a logged-in user:

```ts
@Controller('account')
@UseGuards(ApiKeyGuard)
export class AccountController {
  @Post('signup')
  signup(@Body() body: Record<string, any>) { ... } // public

  @UseGuards(JwtAuthGuard)
  @Get('profile')
  profile() { ... } // requires login
}
```

Routes like this don't need an `ActionDefinition`/`@ActionRoute()` either — plain `@Get()`/`@Post()`
is fine, since the AI is never going to call login/logout/signup itself.

---

## 12. A few things still on the "not built yet" list

So nobody spends time hunting for something that isn't there:

- Device-key challenge/response verification in `ApiKeyGuard`.
- Sliding 30-day session expiry.
- Automatic multi-table transactions (see section 7).
- A generic AI action executor that looks up an `ActionDefinition` by code and actually invokes
  the matching service method — `ActionRegistryService` currently only *discovers* definitions for
  Swagger/documentation purposes, it doesn't dispatch calls yet.
- Any kind of status/lookup table — `job_status` is intentionally a plain unchecked number with a
  stub `custom` validator right now (see `job.definition.ts`) until that's designed.

If you're about to build one of these, check with the team first — some of these have open design
questions that haven't been settled yet.
