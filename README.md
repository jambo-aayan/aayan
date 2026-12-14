# Life

Life is a personal life-management app for a single user, its owner. It
organises life into Pillars, and the MVP covers two of them: Health and
Finances.

## What it is

One person uses the app, behind a single password. It has no sign-up and no user
profiles.

- **Pillars and Areas.** A Pillar is a top-level part of life, and an Area is a
  topic within it, such as Sleep in Health. You can add your own of both.
- **Tasks, Habits, and Goals.** Tasks have lists, due dates, repeat rules, and a
  My Day view. Habits have schedules, check-ins, and streaks.
- **Systems.** Step-by-step routines and time-boxed experiments, with
  evaluations and optional photos on checkpoint steps.
- **Logging and charts.** Custom metrics, pain and mobility scores, journal
  entries (Thoughts), and charts and tables on Pillar and Area pages.
- **Insights.** Scores, correlations, a guided weekly review, and in-app
  nudges.
- **Finances.** Accounts, net worth, transactions, budgets, and goals. You can
  upload bank statements for parsing or link a bank account.

The app is also installable on a phone as a progressive web app.

## Tech stack

- Next.js 16 (App Router), React 19, and TypeScript
- PostgreSQL, hosted on Neon, accessed through Prisma 7
- A password gate with `bcryptjs` and database-backed sessions
- Vercel for hosting, Cron, and Blob file storage
- Gemini 2.5 Flash for statement parsing
- Recharts for charts, Vitest for tests, and ESLint

[ADR-0001](./docs/adr/0001-stack-choice.md) explains the main stack choices.

## Run it locally

### Prerequisites

- Node.js 22.13 or later on the 22.x line, or Node.js 24 or later, with npm. The
  repo doesn't pin a version. These versions satisfy the `engines` fields of the
  installed packages.
- Git.
- A PostgreSQL database, such as a free [Neon](https://neon.tech) project or a
  local server. For Neon, use the direct connection string, not the `-pooler`
  one, because Prisma migrations can time out on a pooled connection.

### Steps

1. Clone the repo.

   ```bash
   git clone https://github.com/jambo-aayan/aayan.git
   cd aayan
   ```

2. Install the dependencies. This also generates the Prisma client.

   ```bash
   npm install
   ```

3. Create your `.env` file.

   ```bash
   cp .env.example .env
   ```

4. Generate the password hash. Replace `your-password` with the password you
   want to log in with, and copy the output into `APP_PASSWORD_HASH_B64`.

   ```bash
   node -e "console.log(Buffer.from(require('bcryptjs').hashSync(process.argv[1], 10)).toString('base64'))" "your-password"
   ```

5. Fill in the rest of `.env`. See [Environment variables](#environment-variables).

6. Create the database tables. Point `DATABASE_URL` at a development database,
   never the production one, because `prisma migrate dev` can ask to reset it.

   ```bash
   npx prisma migrate dev
   ```

7. Start the dev server.

   ```bash
   npm run dev
   ```

8. Open [http://localhost:3000](http://localhost:3000). The app redirects you to
   `/login`. Enter the password from step 4.

### Environment variables

| Variable | What it is | Needed locally? |
| --- | --- | --- |
| `DATABASE_URL` | PostgreSQL connection string. | Required |
| `APP_PASSWORD_HASH_B64` | Base64-encoded bcrypt hash of the login password. | Required |
| `BLOB_READ_WRITE_TOKEN` | Vercel Blob token, copied from the Vercel dashboard. | Optional. Needed to upload statements and checkpoint photos. |
| `GEMINI_API_KEY` | API key from [Google AI Studio](https://aistudio.google.com/apikey) for statement parsing. | Optional. Needed to upload statements. |
| `CRON_SECRET` | Secret that protects `/api/cron/nudges`. When set, requests must send `Authorization: Bearer <CRON_SECRET>`. | Optional with `npm run dev` and `npm test`. Required in production, including `npm run start`, where the route returns 500 without it. |

The code also reads three variables that `.env.example` doesn't list. `DIRECT_URL`
overrides `DATABASE_URL` for Prisma CLI commands. `ENABLE_BANKING_APPLICATION_ID`
and `ENABLE_BANKING_PRIVATE_KEY_B64` are needed only to link a bank account.

## Scripts

- `npm run dev`: start the dev server.
- `npm run build`: create a production build. It needs a reachable database with
  the tables in place.
- `npm run start`: serve the production build.
- `npm test`: run the unit tests with Vitest.
- `npm run typecheck`: check types with TypeScript, without emitting files.
- `npm run lint`: run ESLint.
- `postinstall`: generate the Prisma client. npm runs it after `npm install`.
- `vercel-build`: mark the initial migration as applied (ignoring failure),
  apply pending migrations, then build. Vercel uses it, so don't run it locally
  against a database you care about.

## Project layout

| Directory | Contents |
| --- | --- |
| `app/` | Next.js pages and API routes |
| `components/` | React components |
| `lib/` | Domain logic, data access, and unit tests |
| `prisma/` | Database schema and migrations |
| `public/` | Static files, the web app manifest, and the service worker |
| `docs/` | Decision records, agent notes, and research |
| `prototype/` | The original single-file HTML prototype |

## Deploying

[DEPLOY.md](./DEPLOY.md) has the Vercel and Neon setup steps.

## More docs

- [CONTEXT.md](./CONTEXT.md): domain vocabulary and product scope
- [docs/adr/](./docs/adr/): architecture decision records
- [DEPLOY.md](./DEPLOY.md): deployment guide
