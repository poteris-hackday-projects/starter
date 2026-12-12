# Notes for coding agents

This is a hack day project's app, made from the hack day template. Read `README.md` first: it
explains hosting, secrets, and the database, file bucket and email address this app was given.

## The stack is an example

This repo starts as SvelteKit (Svelte 5, TypeScript) on Cloudflare Workers. That is the example
the template ships with, not a requirement. If the people you are working with want another
framework or language, use it, as long as Cloudflare Workers can run it. Code runs inside a Worker
per request: an app written for an ordinary server (Rails or PHP, say) or a Docker container won't
run as it is, and the database is D1 through `env.DB`. If their choice can't run on Workers, say so
rather than forcing it. Don't steer them back to SvelteKit, and don't rewrite their choice into it.

To switch, replace the app's code, and in the Cloudflare deployment details change only these, as
the README's "Using something other than SvelteKit" section sets out:

- `wrangler.jsonc`: `main`, `assets.directory`, and `compatibility_flags` if the runtime needs
  others. Edit the existing file: don't let a scaffolding tool replace or rename it.
- `.github/workflows/deploy.yml`: the four build steps between the scheduled jobs check and
  Deploy. Delete `pnpm-lock.yaml` if pnpm goes. For Python with packages, install uv and run
  `uv run pywrangler sync` before the Deploy step.

Then update the README and this file to describe what the repo has become.

## Keep these, whatever the stack

- `wrangler.jsonc`: `workers_dev: false`, and the `DB`, `BUCKET` and `EMAIL` bindings with the
  values already there. Add no bindings to other databases, buckets, Workers or Cloudflare
  services, and no other sender address: the hack day app checks the deployed app and pauses its
  deploys if it finds any.
- At most 3 cron triggers.
- `.github/workflows/deploy.yml`: the scheduled jobs check, `environment: production`, and the
  Deploy step (`deploy --name`, with the two secrets read only there). Never print, copy or move
  those secrets, and don't add workflows that use them.
- Secrets never go in the repo, the build, client-side code, logs or a chat. They are set on the
  project's page in the hack day app and reach the running app as environment values. Locally they
  live in a git-ignored file (`.env.development.local` with SvelteKit, `.dev.vars` otherwise).
- `OPENROUTER_API_KEY` is for the app's own AI features while it runs. Don't use it yourself to
  write code or run agent tasks.
- Every push to `main` deploys to the live app. Work on a branch and open a pull request unless
  the person you are working with asks you to push to `main`.

## While it is SvelteKit

- Node 22.12 or newer and pnpm. `pnpm install`, `pnpm dev` (http://localhost:5173), `pnpm preview`
  (builds, then runs in the Cloudflare runtime at http://localhost:8787), `pnpm check`,
  `pnpm format`.
- Environment values are declared in `src/env.ts` and read in server code from `$app/env/private`.
  Bindings are on `event.platform.env`.
- Server-only code goes under `src/lib/server/` or in `+page.server.ts` / `+server.ts`.
- Local data (D1, R2) is in `.wrangler/` and never touches the live app's.
