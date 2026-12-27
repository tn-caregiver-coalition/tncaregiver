# TCC Group Respite Volunteer Portal

A registration portal for the Tennessee Caregiver Coalition's Group Respite Program. Volunteers and caregivers register for respite events, and TCC staff manage events and participants from one dashboard. Built by a Develop for Good student team.

## Tech stack

| Layer                              | Tool                                           |
| ---------------------------------- | ---------------------------------------------- |
| Frontend                           | [Next.js](https://nextjs.org/) (React)         |
| Database, auth, row-level security | [Supabase](https://supabase.com/) (PostgreSQL) |
| Hosting                            | [Vercel](https://vercel.com/)                  |
| Design source                      | Figma (previous DFG team's designs)            |

---

## 1. Get access

You'll find the environment variable values in the **internal Slack channel's canvas**. Only the public `NEXT_PUBLIC_*` values are kept there. Never commit them or post them outside the internal channel. Secret keys are shared only when needed, by a student manager.

## 2. Install the prerequisites

- [Node.js](https://nodejs.org/) 20 LTS or newer: check with `node -v`
- [Git](https://git-scm.com/): check with `git --version`
- A code editor (VS Code recommended)
- Optional: [Docker Desktop](https://www.docker.com/products/docker-desktop/), only if you want to run Supabase locally

## 3. Set up the project locally

```bash
# Clone the repo
git clone https://github.com/tn-caregiver-coalition/tncaregiver.git
cd tncaregiver

# Install dependencies
npm install

# Create your local env file from the template
cp .env.example .env.local
```

Open `.env.local` and fill in the values from the internal Slack canvas:

```
NEXT_PUBLIC_SUPABASE_URL=your-project-url
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=your-publishable-key
```

Then start the app:

```bash
npm run dev
```

Open http://localhost:3000. If the page loads, you're set up.

## 4. Working with the database

Schema changes are made with **migration files** in `supabase/migrations/`, not by editing tables in the Supabase dashboard. That keeps the schema versioned and reviewable.

```bash
# Log in and link to the project (one time)
npx supabase login
npx supabase link --project-ref <project-ref>   # ask a student manager for the ref

# Create a new migration
npx supabase migration new add_events_table
```

Write your SQL in the new file, then open a pull request.

> **Don't run `supabase db push` against production.** Migrations deploy automatically when a pull request is merged into `main`.

Every new table must have **Row Level Security turned on**:

```sql
alter table public.your_table enable row level security;
```

## 5. Team workflow

1. Pull the latest `main`: `git checkout main && git pull`
2. Create a branch named after your task: `git checkout -b 5-3-volunteer-form`
3. Commit small, clear changes
4. Push your branch and open a pull request into `main`
5. Get at least **one approving review** before merging

`main` is protected: no direct pushes. Merging to `main` deploys the app to Vercel and applies database migrations to Supabase, so review carefully.

Use the task numbers from the Notion detail plan (for example `5-3`) in branch names and PR titles so work is easy to trace.

## 6. Security rules

This repository is **public**. Anyone can read it.

- **Never commit secrets.** `.env` and `.env.local` are already in `.gitignore`. Only `.env.example`, with empty placeholder values, is committed.
- **Never use the secret key (`sb_secret_...`, or the legacy `service_role` key) in frontend code.** It bypasses all security rules. Server-only code may use it, through an environment variable without the `NEXT_PUBLIC_` prefix.
- **Never commit real participant data**, including in seed files or screenshots. Use made-up test data.
- GitHub push protection blocks most secrets automatically. If it blocks your push, remove the secret instead of bypassing the warning.
- If a key is ever exposed, tell a student manager right away so it can be rotated in Supabase.

---

## First-time initialization (one time only)

These steps were run once to create the project. You don't need to repeat them.

```bash
# Create the Next.js app in the repo folder
npx create-next-app@latest . --typescript --eslint --app --src-dir

# Add the Supabase client libraries
npm install @supabase/supabase-js @supabase/ssr

# Add the Supabase CLI and create the supabase/ folder
npm install supabase --save-dev
npx supabase init
```

If `create-next-app` refuses because the folder isn't empty, move `README.md` and `.gitignore` out temporarily, run the command, then move them back.

Then:

- Connect the GitHub repo in **Supabase → Project Settings → Integrations → GitHub** (working directory `.`, production branch `main`)
- Import the repo into **Vercel** and add the two `NEXT_PUBLIC_SUPABASE_*` environment variables
- Protect `main` in **GitHub → Settings → Branches** (require one PR review)

## Questions

Ask in the internal Slack channel or message a student manager!
