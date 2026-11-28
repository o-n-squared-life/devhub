# DevHub

DevHub is a developer dashboard that keeps projects, tasks, issues, notes, and a few external services in one interface. It runs as a Next.js 16 app, reads and writes PostgreSQL through Neon's serverless driver, and uses a PIN for sign-in. GitHub, Google Drive, Vercel, WakaTime, and WhatsApp can be connected from the settings screens. None of those connections is required to start the app.

> [!NOTE]
> If no PIN hash has been stored yet, the sign-in PIN is `123456`. Change it in Settings before putting the app on a shared network.

## Features

### Projects and tasks

- Projects carry a status, a tech stack, a description, and release versions.
- Tasks can be viewed on a drag-and-drop Kanban board or in a table. Priorities, due dates, sections, and subtasks are supported.
- AI helpers can turn a feature description into tasks and split an existing task into subtasks. Gemini and OpenRouter are supported, with the API key entered in Settings.
- GitHub issues can be imported and converted into tasks.

### Issues and notes

- Local issue tracking includes labels and due dates, alongside issue import from GitHub.
- The notes editor uses Markdown with a live preview, syntax highlighting, and Mermaid diagrams.
- Each project has an Assets tab for environment files, diagrams, and links, with Google Drive available as a connection.

### Repository view

Linking a GitHub repository to a project adds a Repository tab with the file tree, a viewer for non-binary files, commits, contributors, a language breakdown, and branches. Tasks can be linked to a specific commit or branch. Deployment data from Vercel and coding statistics from WakaTime appear on the project and dashboard pages.

## Tech stack

| Area | Used in DevHub |
| --- | --- |
| Framework | Next.js 16 (App Router, Server Actions, React Compiler), React 19 |
| Language | TypeScript 5 |
| Styling | Tailwind CSS 4, Radix UI primitives |
| Database | Neon serverless PostgreSQL, queried with raw SQL through `@neondatabase/serverless` and `pg` |
| Auth | NextAuth 5 beta with a PIN credentials provider and bcrypt-hashed PINs |
| Editors | TipTap, `@uiw/react-md-editor`, Mermaid, `react-syntax-highlighter` |
| AI | Google Generative AI SDK and OpenRouter |
| Charts | Recharts |

## Getting started

Prerequisites:

- Node.js with npm.
- A PostgreSQL database and a Neon connection string.
- Accounts for whichever integrations you plan to connect.

```bash
git clone https://github.com/zuckdorsey/devhub.git
cd devhub
npm install
```

Create `.env` in the project root:

```env
DATABASE_URL="postgresql://user:password@host/neondb?sslmode=require"
AUTH_SECRET="a-long-random-string"

# Optional fallback when no GitHub token is stored in Settings
GITHUB_TOKEN=""
```

| Variable | Required | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | Yes | Connection string used by `src/lib/db.ts` and the maintenance scripts. |
| `AUTH_SECRET` | Yes | Signs the NextAuth session. |
| `GITHUB_TOKEN` | No | Fallback token in `src/lib/github.ts` when a connection has no stored token. |

Apply the schema and add sample projects:

```bash
npx tsx src/scripts/seed.ts
```

The seed script reads `neon/schema.sql`, applies it, then inserts the projects defined in `src/data/mockData.ts`. Other one-off migration and test scripts live in `src/scripts/` and `scripts/`.

Start the app:

```bash
npm run dev
```

Sign in with the PIN, then open Settings to add an AI key, change the PIN, or connect the services you use.

## Scripts

| Command | Action |
| --- | --- |
| `npm run dev` | Start the development server. |
| `npm run build` | Build the production app. |
| `npm start` | Serve the production build. |
| `npm run lint` | Run ESLint. |

## Where to look

- `src/app/` holds the routes for projects, tasks, issues, notes, settings, and profile.
- `src/app/actions/` contains the Server Actions used by those pages.
- `src/lib/` has the database access layer and the service clients.
- `neon/schema.sql` is the database schema used by the seed script.
