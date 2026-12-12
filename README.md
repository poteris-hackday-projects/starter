# Charity Tools Hack Day starter

Your project's app, made from the hack day template: [SvelteKit](https://svelte.dev/docs/kit) on
[Cloudflare Workers](https://developers.cloudflare.com/workers/), with one working LLM call
through [OpenRouter](https://openrouter.ai). Every push to `main` deploys it, and it's live at
`https://<this-repo-name>.poteris.dev` (the hack day app shows the exact address on your project
page). Keep `workers_dev` set to `false` in `wrangler.jsonc`: your repo's deploy token can only
touch this app's Worker.

The example page rewrites text in plain English. Replace it with whatever your charity partner
needs. Not writing code? A form, a spreadsheet or a good prompt can be the right answer too.

**SvelteKit is only the example.** You can replace it with another framework or language that
Cloudflare Workers can run, and only the Cloudflare deployment details in two files change: see
[Using something other than SvelteKit](#using-something-other-than-sveltekit).

## Run it on your laptop

You need Node 22.12 or newer and pnpm (`npm i -g pnpm`).

```sh
pnpm install
# paste the block from your project's page (Environment) into .env.development.local
pnpm dev                          # http://localhost:5173
```

`pnpm preview` builds the app and runs it in the same runtime as Cloudflare, at
`http://localhost:8787`. Your database (`DB`) and file bucket (`BUCKET`) run locally through
Wrangler (in `.wrangler/`), so nothing you do on your laptop touches the live app's data.

## Working together

Everyone in the project can push branches to this repo and open pull requests. Only people with
full access (on the project page) can change `main`, by pushing to it or merging a pull request: a
rule on the repo enforces that. Code on `main` deploys with the deploy token and runs with the app's
secrets, so read a pull request before you merge it.

## Settings and secrets

- **Plain settings** (not secret) for the live app are in `wrangler.jsonc` (`"vars"`), and the build
  command is in `.github/workflows/deploy.yml`: change them with a commit, like any other code.
- **On your laptop** the app uses `.env.development`, committed, with laptop-safe values: the
  app's address `http://localhost:8787`, and email over SMTP to
  [Mailpit](https://mailpit.axllent.org) (run `npx mailpit`, read mail at `http://localhost:8025`).
- **Secrets** are on your project's page in the hack day app, in the Environment section, for
  people with full access (and organisers). It lists every secret the app uses, including the ones the hack day
  set: your LLM key (`OPENROUTER_API_KEY`) and the Cloudflare deploy token and account id.
  Add, change or remove your own; change the hack day's, or reset them to their original value.
  Each secret goes into the live app (the Worker) straight away, with no deploy: the app reads
  it while it runs, through `src/env.ts`. Secrets never go into this repo or the build. The only
  ones on GitHub are the deploy token and account id, in this repo's `production` environment,
  which only `main` can deploy from: `.github/workflows/deploy.yml` reads them by name in its
  Deploy step and nowhere else, and a workflow on any other branch gets neither.
  Names your app or its build already use are refused (bindings like `DB`, plain settings like
  `SITE_URL`, and names starting `GITHUB_`, `CLOUDFLARE_` or `WRANGLER_`, `NODE_OPTIONS` and
  similar).
- **Secrets on your laptop**: tick "Use in local dev" on a secret (the LLM key is ticked already)
  and copy the block from the project page into a file called `.env.development.local` here. It
  wins over `.env.development` in both `pnpm dev` and `pnpm preview` (which makes an empty one if
  you have none), and git ignores it. **Never commit it, or paste a secret into the doc or a chat: this repository is
  public.**

Read secrets in server code only (under `src/lib/server/`, or `+page.server.ts`), from
`$app/env/private`, so they never reach a browser. They are read when the app runs, not when it
builds.

The LLM key works with any model on [openrouter.ai/models](https://openrouter.ai/models) through
the OpenAI-compatible API at `https://openrouter.ai/api/v1`. Set `OPENROUTER_MODEL` to pick one;
the default, `openrouter/auto`, lets OpenRouter choose. The whole project shares its credit, and
it stops working 72 hours after the event starts.

The key is for your app to use while it runs, for its AI features. It isn't for coding agents or
other AI tools that help you write the code (Claude Code, Cursor, Copilot and so on): use your own
for those.

## Your app's database, files and email

When the hack day app made this repo, it gave your app its own Cloudflare resources, named after
the repo, and wrote them into `wrangler.jsonc`. Keep the binding names; your code reaches them
through the Worker's `env` (in SvelteKit, `event.platform.env`):

| Binding  | What                                                                                                                                                  |
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| `DB`     | A [D1](https://developers.cloudflare.com/d1/) (SQLite) database                                                                                       |
| `BUCKET` | An [R2](https://developers.cloudflare.com/r2/) bucket for files                                                                                       |
| `EMAIL`  | [Sending email](https://developers.cloudflare.com/email-routing/email-workers/send-email-workers/) from `<this-repo-name>@poteris.dev`, and only that |

Mail sent to `<this-repo-name>@poteris.dev` is passed to the app's Worker (its `email` handler).

**Scheduled jobs:** your app may have at most **3** cron triggers (`"triggers": { "crons": [...] }`
in `wrangler.jsonc`). A deploy with more is refused, with a message saying why. The hack day app
also checks your deployed app: more than 3 shows to your project and the organisers, who may pause
your deploys.

**Keep your own bindings.** The hack day app checks what your deployed app is bound to. If it is
bound to another database or bucket, sends email as another address, or uses other Cloudflare
services, its deploys are paused until an organiser unpauses them.

## Where things are

| Path                           | What                                                                               |
| ------------------------------ | ---------------------------------------------------------------------------------- |
| `src/routes/+page.svelte`      | The page                                                                           |
| `src/routes/+page.server.ts`   | The form action that calls the LLM, and its prompt                                 |
| `src/lib/server/llm.ts`        | The OpenRouter call (server-only, so the key never reaches the browser)            |
| `src/env.ts`                   | Environment variables the app reads                                                |
| `.env.development`             | Settings for your laptop (secrets go in `.env.development.local`, never committed) |
| `.github/workflows/deploy.yml` | Build and deploy on every push to `main`                                           |

Add a page by adding a folder under `src/routes/` with a `+page.svelte` in it. Code under
`src/lib/server/` can only run on the server.

## Using something other than SvelteKit

SvelteKit is only the example. You can replace it with another framework or language, as long as
[Cloudflare Workers](https://developers.cloudflare.com/workers/) can run it: another JavaScript
or TypeScript framework, plain HTML and JavaScript, or
[Python](https://developers.cloudflare.com/workers/languages/python/), for example.

Your code runs inside a Worker when a request comes in: there is no machine to start a server on,
and no Docker. An app written for an ordinary server (Rails or PHP, say) won't run as it is.
Whatever the language, the database is D1 through `env.DB`, not a driver with a connection string.
If what you want to build can't run on Workers, build it elsewhere and add a link on your project's
page instead.

Only the Cloudflare deployment details change, and they are in two files:

- **`wrangler.jsonc`**: point `main` at your Worker's entry file, and `assets.directory` at the
  folder of static files your build makes (remove `assets` if you have none). Change
  `compatibility_flags` if your runtime needs others, such as `python_workers`. Keep everything
  else: `workers_dev: false`, and the `DB`, `BUCKET` and `EMAIL` bindings with the values the hack
  day app wrote in. Edit this file rather than letting a new framework's setup tool write its own,
  and keep its name: the deploy reads it, and the hack day app won't fill the values in again. If
  the framework's adapter wants bindings of its own, such as a KV namespace for sessions or a
  cache, turn that off: see "Keep your own bindings" above.
- **`.github/workflows/deploy.yml`**: replace the four build steps between the scheduled jobs
  check and Deploy (`pnpm/action-setup`, `actions/setup-node`, `pnpm install` and `pnpm build`)
  with whatever installs and builds your app, or remove them if nothing needs building. If you
  stop using pnpm, delete `pnpm-lock.yaml` too: the Deploy step uses pnpm when it sees that file,
  and fails without it. Keep the rest as it is: the scheduled jobs check,
  `environment: production`, and the Deploy step with its `deploy --name` command.

Two cases need a little more:

- **A site with no server code** (plain HTML and JavaScript): remove `main`, and also the
  `"binding": "ASSETS"` part of `assets`, or the deploy fails. Such a site can't use the secrets,
  database, bucket or email, which need server code. Never put the LLM key in a page.
- **Python with packages**: list them in `pyproject.toml`, and make the build steps install
  [uv](https://docs.astral.sh/uv/) (`astral-sh/setup-uv`) and run `uv run pywrangler sync`, which
  collects your packages for the Deploy step to upload. A Python Worker with no packages needs no
  build step. See Cloudflare's
  [Python packages](https://developers.cloudflare.com/workers/languages/python/packages/) page.
  We haven't tried a Python app on this hosting, so allow time for it.

What stays the same whatever you use: every push to `main` deploys, the app's address, and the
secrets on your project's page. Outside SvelteKit, secrets and plain settings arrive on the
Worker's `env` (`env.OPENROUTER_API_KEY`; `self.env` in Python) next to the bindings (`env.DB`).

On your laptop, run the app with `npx wrangler dev` (`uv run pywrangler dev` for Python). Wrangler
is Cloudflare's command-line tool, and it needs Node whatever language your app is in. It runs the
database and bucket locally, takes plain settings from `wrangler.jsonc`, and reads secrets from a
`.dev.vars` file of `NAME=value` lines, which git ignores here: paste the block from your project's
page into it.

The rest of this README describes the SvelteKit example: `src/env.ts`, `$app/env/private`,
`.env.development`, `package.json`, `pnpm-lock.yaml` and the `pnpm` commands are SvelteKit's, and
are removed with it. Update this README and `AGENTS.md` to match what you build.

## After the event

Apps on hack day hosting may be taken down after the event, and the project's LLM key stops
working. To keep going, fork this repository to your own account.

## Licence

GNU Affero General Public License v3.0 or later (AGPL-3.0): anyone, charities included, can use
and build on what you make, and anyone who runs a changed version as a web app has to share their
changes too. See `LICENSE`. The hack day terms ask for an open source licence approved by the Open
Source Initiative (https://opensource.org/licenses), so you can switch to another one of those.
