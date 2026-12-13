# Optional: Better Auth on this stack

Only relevant when the project needs accounts. Skip otherwise — the baseline
stack does not depend on any of this.

Resolve the installed version's docs before writing config; the options below
moved between majors.

## Wiring

The Drizzle adapter is a **separate package** (`@better-auth/drizzle-adapter`),
and the CLI is `auth@latest`, not the old `@better-auth/cli`:

```bash
pnpm dlx auth@latest generate --config src/auth/index.ts --output src/db/schema/auth.ts
pnpm db:generate     # drizzle-kit turns the generated schema into a migration
```

That order matters: Better Auth's own `migrate` command only supports its
built-in Kysely adapter. With Drizzle you generate a schema file and let
drizzle-kit produce the migration, so auth tables land in the same journal as
the app's own and are applied by the same migrate step on container start.

Treat the generated schema file as generated — regenerate, never hand-edit.

## Express mount order

```ts
app.all("/api/auth/*splat", limitBodySize(MAX), toNodeHandler(auth));
app.use(express.json({ limit: MAX }));   // AFTER: a parser would eat the stream
```

Express 5 needs the `*splat` form. Because the JSON parser does not run for
these routes, its size cap does not either — add one explicitly, and note that
a `Content-Length` check is all that is possible without consuming the body
(Caddy's `request_body max_size` covers chunked requests).

Read sessions with `auth.api.getSession({ headers: fromNodeHeaders(req.headers) })`
in middleware, and enforce ownership in the service layer so a forgotten filter
is a type error rather than a data leak.

## Account linking

The defaults are already what a careful brief asks for:

- Linking is **enabled by default** and requires the provider to assert a
  verified email.
- `requireLocalEmailVerified` (default true) means an unverified local
  credential account is never absorbed by an OAuth sign-in.
- **Do not set `trustedProviders`.** It forces linking even when the provider
  does not assert verification — the opposite of "don't link on unverified
  email". Providers that do assert it (Google) already link without it.
- An OAuth-first user gains a password through the reset flow or a server-side
  `auth.api.setPassword` route; a credential account is attached to the
  existing user, so no duplicate appears.
- Uniqueness is enforced by `user.email UNIQUE` in the generated schema, which
  is what makes concurrent sign-ups idempotent.

## Rate limiting behind a proxy

Better Auth counts per client IP from `X-Forwarded-For` by default, which is
client-settable. Have the proxy set a dedicated header it fully replaces and
trust only that:

```ts
advanced: { ipAddress: { ipAddressHeaders: ["x-real-ip"] } }
```

Stricter custom rules belong on `/sign-in/email`, `/sign-up/email` and
`/request-password-reset`. Verify by sending more than the limit and checking
for `429` plus `x-retry-after`, then confirm a different IP is unaffected.

## Things that look like bugs and are not

- **A cookie-bearing POST without an `Origin` header returns 403.** That is
  CSRF protection; curl triggers it, browsers do not. Add
  `-H "Origin: <trusted origin>"` when testing, and confirm an untrusted origin
  is still rejected.
- **Secure cookies are off locally.** They key off production mode; check the
  flag rather than the local cookie jar.

## Verification worth running

- Password column holds a hash, and a plaintext search returns zero rows.
- A second user sees none of the first user's data; fetching by id returns 404.
- Sign-out deletes the session row and the next request is 401.
- Rate limit trips and recovers.
- A browser run through the real forms: sign-up → protected page → sign-out →
  locked again. Driving Chrome over CDP needs no extra dependency — modern Node
  has a global `WebSocket`, so a short script can fill the form and assert on
  `location.pathname` and `Network.getCookies` (checking `httpOnly`).
