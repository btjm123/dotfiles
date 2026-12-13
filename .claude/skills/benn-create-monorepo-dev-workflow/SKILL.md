---
name: benn-create-monorepo-dev-workflow
description: >-
  Scaffolds and ships a TypeScript pnpm monorepo (React + Vite + ShadCN frontend,
  Express + Drizzle + Postgres backend, shared Zod schemas) to a single AWS EC2
  instance behind Caddy, with Docker Compose, Terraform, and a GitHub Actions
  pipeline that builds to ECR and deploys over SSM with health checks and
  rollback. Use when asked to set up a new full-stack monorepo, containerise and
  deploy one to AWS, wire CI/CD to EC2, put a custom domain with HTTPS in front
  of an app, or add Better Auth to such a stack. Triggers: "monorepo scaffold",
  "deploy to EC2", "ECR + SSM deploy", "Caddy HTTPS", "Terraform EC2 app",
  "pnpm workspace frontend backend shared".
version: 1
---

# Monorepo → EC2 development workflow

Builds the stack below and deploys it. The architecture is settled; what this
skill mainly carries is the set of failures that are **not** obvious from the
official docs of each tool. Read "Traps" before writing any code — most of the
entries cost an hour each to find the first time.

## Target architecture

```
frontend/   React + Vite + Tailwind + ShadCN   (components/ui, pages, hooks, lib)
backend/    Express + Drizzle + Postgres       (routes, services, middleware, db/{schema,migrations})
shared/     types/ + schemas/ + index.ts       (Zod schemas imported by both)
terraform/  VPC, EC2, EIP, SG, IAM, ECR, GitHub OIDC
scripts/    deploy + remote-deploy
Dockerfile, docker-compose{,.dev,.prod}.yml, Caddyfile, .dockerignore, .env.example
```

- **One EC2 instance**, three containers: `caddy` → `app` → `db`.
- The **app image serves the API and the built SPA**, so Caddy has one upstream
  and production has no CORS.
- Postgres publishes **no host port**; it is reachable only as `db:5432` on the
  compose network. Data lives in a named volume.
- All AWS infrastructure in Terraform. Validate before apply; no console edits.

## Build order

1. Scaffold the workspace; pin `packageManager` and verify `pnpm -v` **inside**
   the repo.
2. `shared/` first (it is a build dependency of both others), then backend,
   then frontend.
3. Docker Compose locally until `/api/health` is green **and** the SPA serves.
4. Terraform: network → IAM → instance → EIP. `fmt`, `validate`, `plan`, apply.
5. DNS A record → Caddy issues the certificate automatically.
6. Lint/test tooling, then the GitHub Actions pipeline.
7. Auth last, if required (see `references/auth.md`).

## Non-negotiables

- **Verify by running it.** A deploy script that "looks right" is not done.
  Curl the endpoint, check the container image actually changed, read the row
  in the database. Several traps below were invisible to inspection and obvious
  to a single command.
- **Secrets are generated on the instance**, never passed through CI logs or
  Terraform state. `openssl rand -base64 32` inside an SSM command, appended to
  the server's `.env`.
- **Health checks go through the public URL**, not just the container, so the
  check covers Caddy and DNS too.
- **A failed deploy must exit non-zero** even when rollback succeeds.

## Traps

Each of these produced a real failure. They are ordered by how much time they
cost, not by topic.

### Deployment that silently does nothing

`remote-deploy.sh` sources `.env` to read config, which **exports** the old
`APP_IMAGE`. Docker Compose gives environment variables precedence over the
`.env` file, so rewriting the file changes nothing: Compose keeps the old
image, the health check passes against the still-good container, and the deploy
reports success having deployed nothing.

```bash
set_image() {
  sed -i "s|^APP_IMAGE=.*|APP_IMAGE=$1|" .env
  export APP_IMAGE="$1"   # without this the deploy is a no-op that reports healthy
}
```

Confirm with `docker compose ps` output showing `Recreated`, not `Running`.

### Rollback that reinstalls the failure

Read the previous image from the **running container**, not from `.env` —
after a failed deploy the file records the broken image, so rolling back to it
reinstalls the failure.

```bash
cid="$(docker compose ... ps -q app)"
PREVIOUS_IMAGE="$(docker inspect -f '{{.Config.Image}}' "$cid")"
```

Also guard `previous == new`, and test rollback by deploying a deliberately
broken image (`RUN echo 'process.exit(1)' > dist/server.js`, as root — the
runtime stage runs as `node`).

### GitHub OIDC: immutable subject claims

Repos with immutable subject claims send
`repo:owner@<ownerId>/repo@<repoId>:ref:refs/heads/main`, **not** the
`repo:owner/repo:...` form in every tutorial and in AWS's docs. STS rejects the
mismatch with a generic "Not authorized to perform sts:AssumeRoleWithWebIdentity"
that never mentions the subject. Check first, make it a variable:

```bash
gh api repos/OWNER/REPO/actions/oidc/customization/sub
```

The numeric ids change if the repo is renamed or transferred.

### Cross-architecture images

An x86 runner building for a Graviton (`t4g`) instance needs
`docker/setup-qemu-action`, or the build fails at the first `RUN` in the target
stage. Keep the heavy stages native so only a tiny stage is emulated:

```dockerfile
FROM --platform=$BUILDPLATFORM node:XX-alpine AS build   # native: install + bundle
FROM node:XX-alpine AS runtime                           # target arch: COPY the output
```

Verify with `docker image inspect --format '{{.Architecture}}'`.

### Migrations against a table that already has rows

`ADD COLUMN ... NOT NULL` fails on a non-empty table. Generated migrations do
not know this. Add the data step by hand and say why in a comment:

```sql
-- Rows predate the column and cannot be attributed; they are pre-release data.
DELETE FROM "<table>";--> statement-breakpoint
ALTER TABLE "<table>" ADD COLUMN "<column>" text NOT NULL;
```

If the existing rows must be kept, add the column nullable, backfill, then set
`NOT NULL` in a third statement.

### `.env` is sourced by bash

The deploy script sources it, so a value containing spaces or `<`/`>` is shell
syntax and aborts the deploy under `set -e`. Quote in `.env.example` and say so:

```bash
EMAIL_FROM="App <noreply@example.com>"   # unquoted '<' is a redirect
```

### Workspace package resolution in CI

`@scope/shared` resolves to `shared/dist`, which a fresh clone does not have —
so `typecheck` passes locally and fails in CI. Make the script self-sufficient:

```json
"typecheck": "pnpm --filter ./shared build && pnpm -r typecheck"
```

Test it by deleting every `dist/` and running the script.

### Toolchain versions move faster than the ecosystem

- **Node 24+ images dropped corepack.** Install pnpm explicitly and pin it:
  `RUN npm install -g pnpm@<same as packageManager>`.
- **pnpm 10+ self-manages its version** from `packageManager`, so `pnpm -v`
  inside the repo differs from outside. Not a broken install.
- **pnpm 12 renamed the build-script allowlist** to `allowBuilds:` in
  `pnpm-workspace.yaml`. esbuild (Vite, drizzle-kit) needs it or installs abort
  with `ERR_PNPM_IGNORED_BUILDS`. `pnpm approve-builds <pkg>` writes it for you.
- **TypeScript 7** removed `baseUrl` and rejects constructor parameter
  properties under `erasableSyntaxOnly`. **typescript-eslint refuses to run
  against TS 7**, and resolves `typescript` from the workspace root — so pin
  TS 6 at the root while packages build with 7, and comment why.
- **Node's native TS runner does not remap `.js` specifiers to `.ts`.** Import
  with `.ts` and let tsc rewrite them, which removes the need for a loader:
  `"allowImportingTsExtensions": true, "rewriteRelativeImportExtensions": true`.
- **Postgres 18 moved its volume mount** to `/var/lib/postgresql` (not
  `/var/lib/postgresql/data`); the old path makes the container unhealthy.
- **Amazon Linux's Docker ships a buildx too old** for `compose build`. Install
  the plugin; its release assets are version-named, so resolve the tag first —
  there is no `latest/download` path.
- **The ShadCN CLI writes to a literal `@/` directory** when the root
  `tsconfig.json` only holds project references. Duplicate `paths` there.

### Terraform

- `ignore_changes = [ami]` or a new AMI replaces the instance and its database
  volume.
- `ignore_changes = [user_data]` too: `user_data` only runs at first boot, so
  editing the bootstrap script achieves nothing except a stop/start (EC2
  requires the instance be stopped to modify the attribute). Apply bootstrap
  changes by hand, or taint deliberately.
- Keep state off the laptop (S3 backend) before the stack matters. Local state
  lost means Terraform forgets it manages the instance and builds a second one.
- Validate `ssh_allowed_cidrs` rejects `0.0.0.0/0`.

### Access to the instance

Prefer **SSH tunnelled through SSM** over an allowlisted IP: a home IP rotates
and breaks deploys, and port 22 stays closed to the internet entirely.

```bash
ssh -o ProxyCommand="aws ssm start-session --target %h \
  --document-name AWS-StartSSHSession --parameters portNumber=%p" ec2-user@i-0123...
```

Needs `session-manager-plugin` locally and `AmazonSSMManagedInstanceCore` on the
instance role. Put it in a wrapper script: rsync cannot reliably take a
transport string containing spaces, and `${var@Q}` is bash 4.4+ (macOS ships
3.2).

### Caddy

- Set `X-Real-IP` with `header_up X-Real-IP {remote_host}` and have the app
  trust **only** that header for client identity. `X-Forwarded-For` is
  client-settable and will be forged past any rate limit.
- `request_body { max_size 1MB }` — a raw-body handler mounted before the JSON
  parser has no size cap of its own.
- Certificates live in a named volume, or a redeploy re-issues them and hits
  Let's Encrypt rate limits.

## Verification checklist

Run these, do not reason about them:

```bash
curl -s https://DOMAIN/api/health                   # through Caddy, not the container
curl -s -o /dev/null -w "%{http_code}" https://DOMAIN/some/client/route   # SPA fallback
nc -z DOMAIN 5432                                   # must fail: db is internal only
docker compose ps                                   # app must say Recreated after deploy
grep APP_IMAGE /opt/<app>/.env                      # must equal the new commit SHA
terraform plan -detailed-exitcode                   # no drift
```

Plus: deploy a deliberately broken image once and watch rollback restore the
previous one and still exit non-zero.

## Scope notes

- "Use AWS MCP" in a brief may not be actionable — an MCP server for AWS is
  often not connected. Terraform plus the AWS CLI satisfies the intent; say so
  rather than pretending.
- Briefs routinely omit: lint/test tooling, database backups, secret
  generation, SPA fallback routing, and who serves the frontend. Decide these
  explicitly and write them down.
- A single `t4g.micro` (1 GiB + swap) builds the image on-box. `t4g.nano` does
  not — build elsewhere and ship the image.

## References

- `references/pipeline.md` — workflow, SSM deploy script, rollback mechanics.
- `references/auth.md` — Better Auth with Drizzle: linking rules, mount order,
  rate limiting behind a proxy.
