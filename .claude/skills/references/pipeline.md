# CI/CD: GitHub Actions → ECR → SSM → EC2

Two jobs. `verify` runs on pushes and pull requests; `deploy` runs only on main.

## Workflow shape

```yaml
on:
  push: { branches: [main] }
  pull_request: { branches: [main] }
  workflow_dispatch:

concurrency:
  group: deploy-${{ github.ref }}
  cancel-in-progress: false      # never interrupt a deploy mid-rollback

jobs:
  verify:        # pnpm install --frozen-lockfile, lint, typecheck, test
  deploy:
    needs: verify
    if: >-
      github.ref == 'refs/heads/main' &&
      (github.event_name == 'push' || github.event_name == 'workflow_dispatch')
    permissions: { contents: read, id-token: write }   # id-token is required for OIDC
```

On a `pull_request` event `github.ref` is `refs/pull/<n>/merge`, so a PR can
never match the deploy guard — branch work gets the checks and stops there.

Steps in `deploy`:

1. `aws-actions/configure-aws-credentials` with `role-to-assume` (no keys).
2. `aws-actions/amazon-ecr-login`.
3. `docker/setup-qemu-action` with `platforms: arm64` — required when the
   runner is x86 and the instance is Graviton.
4. `docker/build-push-action` with `platforms: linux/arm64`, tags
   `<registry>/<project>:${{ github.sha }}` and `:latest`, `cache-from/to:
   type=gha`, `provenance: false`.
5. Run the SSM deploy script.
6. Poll `https://DOMAIN/api/health` until it reports ok, then fail the job if it
   never does. A green run must mean the public URL is serving.

## Why SSM rather than SSH from CI

No inbound port, no deploy key in GitHub, and every command is attributable in
CloudTrail. The compose files and the remote script travel as base64 inside the
command, so the instance needs no git credentials either.

```bash
INSTANCE_ID="$(aws ec2 describe-instances \
  --filters "Name=tag:Name,Values=${PROJECT}-app" "Name=instance-state-name,Values=running" \
  --query 'Reservations[0].Instances[0].InstanceId' --output text)"

COMMAND_ID="$(aws ssm send-command --instance-ids "$INSTANCE_ID" \
  --document-name AWS-RunShellScript --parameters "file://$PARAMS" \
  --query 'Command.CommandId' --output text)"

aws ssm wait command-executed --command-id "$COMMAND_ID" --instance-id "$INSTANCE_ID" || true
STATUS="$(aws ssm get-command-invocation --command-id "$COMMAND_ID" \
  --instance-id "$INSTANCE_ID" --query Status --output text)"
```

`wait` returns non-zero on failure, so swallow it and read `Status` yourself —
otherwise the job dies before printing the remote logs, which is exactly when
you need them. Always echo `StandardOutputContent` **and**
`StandardErrorContent` before deciding.

Build the parameters file with a JSON writer, not string concatenation: a
here-doc inside a JSON string loses its newlines and the remote script becomes
one broken line.

## Remote deploy script

Lives in the repo, shipped with the command, run on the box:

1. Refuse to run if `.env` is missing.
2. Record `PREVIOUS_IMAGE` from the **running container**.
3. `aws ecr get-login-password | docker login` using the instance role.
4. `docker pull` the new image.
5. Write `APP_IMAGE` into `.env` **and export it** (see the no-op trap).
6. `docker compose -f base -f prod up -d --no-build app caddy`. Migrations run
   from the container entrypoint, so bringing the app up applies them.
7. Health check: container health **and** `https://$APP_DOMAIN/api/health`.
8. On failure: log the last 60 lines, roll back to `PREVIOUS_IMAGE`, exit 1
   regardless of whether the rollback succeeded.

Production compose overlay:

```yaml
services:
  app:
    image: ${APP_IMAGE:?APP_IMAGE is required in production}
    build: !reset null     # never build on the instance
    ports: !reset []       # only Caddy is published
```

## IAM for the deploy role

Scope it to one repo and one branch via the `sub` condition (check the
immutable-claim format first). Permissions needed:

- `ecr:GetAuthorizationToken` on `*` (it is account-wide by design)
- push/pull actions on the one repository ARN
- `ec2:DescribeInstances` to find the instance by tag
- `ssm:SendCommand` on the instance ARN **and** the
  `arn:aws:ssm:REGION::document/AWS-RunShellScript` ARN — both, or the call is
  denied
- `ssm:GetCommandInvocation`, `ssm:ListCommandInvocations`

The instance role needs `AmazonSSMManagedInstanceCore` plus
`AmazonEC2ContainerRegistryReadOnly`.

## Image lifecycle

Tag with the commit SHA so a rollback is a redeploy of an older tag:

```bash
./.github/scripts/ssm-deploy.sh <registry>/<project>:<older-sha>
```

An ECR lifecycle policy keeping ~15 images stops the registry growing without
removing the history rollback depends on.
