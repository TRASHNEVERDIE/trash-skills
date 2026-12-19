---
name: supabase-basics
description: Build apps on Supabase with Postgres, Auth, Row Level Security, Storage, and realtime.
---

# Supabase Basics

## When to use

- Starting a project with Supabase as the backend.
- Designing tables and enabling Row Level Security (RLS) policies.
- Adding email or OAuth authentication and user profiles.
- Using Storage buckets or realtime subscriptions.
- Debugging queries that return empty results due to RLS.

## Workflow

1. Create separate projects for development and production; store the project URL and anon key in environment variables.
2. Design tables in SQL or the table editor with primary keys, foreign keys, and timestamps, as you would in plain Postgres.
3. Enable RLS on every table in the `public` schema immediately — a table without RLS is readable by anyone with the anon key.
4. Write policies per operation: for example, users can `select`/`insert`/`update` rows where `auth.uid() = user_id`.
5. Test policies as an authenticated user and as anon; empty results usually mean a missing or wrong policy, not missing data.
6. Use the client library (`@supabase/supabase-js`) with typed queries; generate types from the schema for TypeScript projects.
7. Keep the `service_role` key server-side only (environment variable in your backend or Edge Functions) — it bypasses RLS completely.
8. Store files in Storage buckets with policies mirroring your table rules; use signed URLs for private files.
9. Subscribe to realtime changes only for tables that need it, and remove channels on unmount.
10. Manage schema with migrations via the Supabase CLI so changes are versioned and reproducible.

```sql
-- Enable RLS and let users manage only their own notes
alter table public.notes enable row level security;

create policy "Users can view own notes"
  on public.notes for select
  using (auth.uid() = user_id);

create policy "Users can create own notes"
  on public.notes for insert
  with check (auth.uid() = user_id);

create policy "Users can update own notes"
  on public.notes for update
  using (auth.uid() = user_id)
  with check (auth.uid() = user_id);
```

```js
import { createClient } from "@supabase/supabase-js";

const supabase = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL,
  process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY,
);

const { data, error } = await supabase
  .from("notes")
  .select("id, title, created_at")
  .order("created_at", { ascending: false })
  .limit(20);
```

## Quality checks

- [ ] RLS is enabled on every public table, with policies per operation.
- [ ] The `service_role` key never appears in client code or git.
- [ ] Policies tested as anon, owner, and a different authenticated user.
- [ ] Schema changes are migrations in git, not only dashboard clicks.
- [ ] Storage buckets are private unless content is intentionally public.
- [ ] Queries select only needed columns and paginate lists.

## Pitfalls

- Forgetting to enable RLS, exposing the whole table via the anon key.
- Shipping the `service_role` key to the browser, bypassing all policies.
- Writing a permissive `using (true)` policy "temporarily" and forgetting it.
- Debugging empty results as a data problem when RLS is filtering rows.
- Doing authorisation only in the UI while policies allow everything.
- Editing production schema in the dashboard with no migration record.
