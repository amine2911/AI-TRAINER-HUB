# AI TRAINER HUB — Local foundation (Phase 32)

This is an incremental development build of AI TRAINER HUB. It includes authentication scaffolding, manual trainee management, cohorts, attendance, Arabic/French/English UI, and an initial dashboard. It is **not yet a production-ready release**.

## Requirements
- Node.js 20+
- PostgreSQL 16+
- npm

## Setup
1. Copy `.env.example` to `.env` and set a strong `AUTH_SECRET` and database credentials.
2. `npm install`
3. `npx prisma generate`
4. `npx prisma migrate dev --name initial`
5. `npm run dev`

The API routes expect an authenticated user. The `getCurrentUser` helper reads a signed-in session from the database. An administrator bootstrap is provided through the seed script.

## Important
- The source archive has not yet passed a dependency install, production build, database migration, end-to-end test, or security audit in this environment.
- Do not use it with real trainee data until these checks, backup/restore procedures, and a deployment review are completed.
- The trainer's access is scoped to assigned cohorts.
- Trainees are added manually through the internal API/UI; no spreadsheet import is required.


## Dashboard
After signing in, the application opens `/[locale]/dashboard`, which summarizes trainees, cohorts, and training sessions according to the signed-in user’s access scope.

## First administrator
Set these variables in `.env` before seeding:
```env
ADMIN_EMAIL="admin@example.local"
ADMIN_PASSWORD="Use-A-Unique-Password-14-Chars-Minimum"
ADMIN_NAME="مدير النظام"
DB_PASSWORD="A-Strong-Database-Password"
```
Start PostgreSQL with `docker compose up -d db`, then run:
```bash
npm install
npx prisma generate
npx prisma migrate dev --name initial
npm run db:seed
npm run dev
```
Open `http://localhost:3000/ar/login`. Change the example credentials before use.

## Trainer management (Phase 34 implementation)
- Admin and pedagogical managers can open `/ar/trainers` from the dashboard.
- Create trainer user accounts and professional profiles, associate specialties, update records, search, export CSV, and deactivate accounts without deleting historical records.
- Trainer credentials are stored as bcrypt hashes. New trainer passwords must be at least 12 characters.
- The original Phase 33 archive did not include a checked-in migration history. For a fresh database, run `npx prisma migrate dev --name initial_phase34` after `npm install` and `npx prisma generate`. For an existing database, first back it up, then run `npx prisma migrate dev --name trainer_management` in a development environment, review the generated SQL, and use `npm run db:deploy` in the target environment. Do not run migration commands against production without a verified backup.
- Dependency installation and full build could not be verified in this environment because `npm install` timed out.

## Phase 35 — Subject management

This phase adds a subject catalog linked to specialties. Administrators and pedagogical managers can list subjects and create a subject with an optional unique code and weekly hours. The API enforces authenticated role checks and records creation in the audit log.

Apply the database change with:

```bash
npm run db:generate
npm run db:deploy
```

Then open `/{locale}/subjects` (Arabic: `/ar/subjects`). The page requires an authenticated ADMIN or PEDAGOGICAL_MANAGER account. A specialty must exist before a subject can be created.

This phase has not been validated against a live PostgreSQL database; configure `DATABASE_URL` and apply migrations before use.

## Phase 36 — Cohort management

This phase adds a management interface for training cohorts. Administrators and pedagogical managers can create, edit, and delete cohorts; assign active trainers; choose a training program; set dates and lifecycle status; and search cohorts. Trainer accounts can only view cohorts assigned to them. Cohorts with enrollments or training sessions cannot be deleted, preventing accidental loss of training records. Create, update, and delete actions are written to the audit log.

### API
- `GET /api/cohorts`: list cohorts within the current user's scope.
- `POST /api/cohorts`: create a cohort (ADMIN / PEDAGOGICAL_MANAGER).
- `PATCH /api/cohorts/:id`: update cohort details and trainer assignments (ADMIN / PEDAGOGICAL_MANAGER).
- `DELETE /api/cohorts/:id`: delete only an unused cohort (ADMIN / PEDAGOGICAL_MANAGER).

### Verification status
The ZIP archive is validated. A full TypeScript/Next.js build and database integration test remain outstanding because dependency installation did not complete in the available execution window. Configure `DATABASE_URL`, run `npm install`, `npm run db:generate`, `npm run db:deploy`, then `npm run typecheck` and `npm run build` before production use.
