# Security review — 2026-12-03

Scope: `apps/api` (Fastify API and worker) and `apps/web` (SPA), at commit `a1559d8`.
Method: manual code review, then live checks of each finding against a locally running
stack (Postgres, Redis, Meilisearch, an S3 stand-in, API, worker and web, seeded with demo data).

| # | Severity | Finding | Verified |
|---|----------|---------|----------|
| 1 | **High** | A stream token works as a full access token and can mint a permanent API key | Live exploit |
| 2 | **High** | Unreviewed and rejected uploads are still listed and streamable | Code path |
| 3 | Medium | Production starts with the public default JWT secrets | Code path |
| 4 | Medium | API keys keep working after the user is deactivated or loses a role | Code path |
| 5 | Low–Med | Library folders leak another user's private playlist metadata | Live exploit |
| 6 | Low | Refresh-token rotation is not atomic | Live race |
| 7 | Low | `/stream` with a Bearer token skips `stream:audio`, and `stream:lossless` is never enforced | Code path |
| 8 | Low | User-controlled file extension is passed to ffmpeg (hardening) | Not exploitable in test |
| 9 | Info | The SPA serves no CSP, and the demo credentials appear on the login page in every build | Code path |

---

## 1. Stream token accepted as an access token — High

`signStreamToken` and `signAccessToken` use the same secret and issuer (`shared/tokens.ts`),
and `verifyAccessToken` never checks `kind`. A stream token
(`{sub, trackId, kind:'stream'}`) therefore passes `app.authenticate` and the `/ws` handshake.

Stream tokens are designed to appear in URLs (`/stream/:id?token=…`), so they end up in
browser history, proxy and CDN logs, and `Referer` headers. Anyone who obtains one can act
as that user on every `authenticate`-only route: read their email (`/me`), list or revoke
sessions, edit their profile, and read history and notifications. They can also call
`POST /me/api-keys` to turn the 15-minute token into a **non-expiring API key**.

Reproduced:
```
POST /tracks/:id/stream-token          -> token T
GET  /me            Authorization: Bearer T   -> 200, returns the victim's email
POST /me/api-keys   Authorization: Bearer T   -> 201 {"secret":"air_k1_…"}
GET  /me            X-Api-Key: air_k1_…       -> 200 (persistent access)
```

**Fix:** use a separate secret or `audience` for stream tokens, and reject any token with
`kind` set in `verifyAccessToken`. Require a fresh, real access token to create API keys.
`req.auth.perms` is `undefined` for these tokens, so `POST /me/api-keys` with non-empty
`scopes` also returns a 500.

## 2. Moderation bypass: unpublished tracks are public — High

When an artist uploads, the worker creates the `Track` with `publishedAt: null` and waits
for approval (`worker/processors/audio.ts:189`). Rejecting the upload only updates the
`UploadJob` (`admin/routes.ts`), and the track row stays in place. None of the read paths
filter on `publishedAt`:

- `GET /tracks` and `GET /tracks/:id` (`tracks/routes.ts`)
- `GET /albums/:id` (track list)
- `POST /tracks/:id/stream-token` and `GET /stream/:trackId`

Only the search indexer filters on it. As a result, audio a moderator has not approved, or
has rejected (for example for a rights problem), can still be browsed and streamed by any
listener. This undermines the content policy in the README.

**Fix:** add `publishedAt: { not: null }` to every public track and album query and to the
stream-token and stream lookups (owners and admins excepted). Delete or tombstone the track
and its audio variants when an upload is rejected.

## 3. Default JWT secrets accepted in production — Medium

`config.ts` falls back to `dev_access_secret_change_me` and `dev_refresh_secret_change_me`
with no production check. If a deployment forgets to set them, anyone can forge an admin
token (`perms` is read from the token itself). The S3 and Meili defaults have the same
problem.

**Fix:** when `NODE_ENV === 'production'`, refuse to start if a secret is missing, equals a
known default, or is shorter than 32 bytes.

## 4. API keys outlive the account's status and permissions — Medium

`resolveAuth` accepts an API key without checking `user.isActive`, and the key's `scopes`
are a snapshot taken when it was created. A banned user, or one whose admin role was
removed, keeps their access through existing keys.

**Fix:** join the user when resolving a key, reject inactive users, and intersect `scopes`
with the user's current role permissions.

## 5. Private playlist metadata leak via library folders — Low–Medium

`PUT /playlists/folders/:id/items` stores any `playlistIds` without checking that the caller
can view them. `GET /playlists` then serializes those playlists, including their title,
description, owner, track count and `shareId`. Reproduced: a listener received another
user's private playlist this way, while a direct `GET` of the same playlist returned 404.
The attacker needs the playlist ID.

**Fix:** keep only IDs the caller owns, collaborates on, or that are public.

## 6. Non-atomic refresh-token rotation — Low

`refresh()` reads the session and then marks it rotated in a separate step. Five parallel
refreshes with one cookie returned **three 200s**, and the reuse detector then revoked the
whole family. In practice this means concurrent tabs can log the user out, and the window
weakens the guarantee that one refresh token yields one successor.

**Fix:** use a conditional update
(`updateMany({ where: { id, rotatedAt: null, revokedAt: null } })`) and continue only if
`count === 1`.

## 7. Streaming permission gaps — Low

- When `GET /stream/:id` is called with a Bearer token, it never checks `stream:audio`.
  (The stream-token endpoint does.)
- `stream:lossless` is defined and granted but never enforced. `quality=high` serves the
  top variant, including WAV, to every role.

## 8. ffmpeg input hardening — Low

The upload's object key, and so the local temp file name, takes its extension from the
client-supplied filename (`uploads/routes.ts`). A `.m3u8` name makes ffmpeg use the HLS
demuxer on attacker-controlled content. With the ffmpeg build tested here (6.1), the default
protocol whitelist blocked network segments, so no SSRF was demonstrated. This is
defence-in-depth:

- Derive the extension from `declaredMime` instead.
- Pass `-protocol_whitelist file` and an explicit `-f` (format) to ffmpeg.
- Run the worker in a container that has no egress.

## 9. Informational

- `apps/web/nginx.conf` sets no `Content-Security-Policy`. The helmet CSP only applies to
  API responses, so the SPA itself is unprotected. Add a CSP header in nginx.
- `Auth.tsx` shows the demo accounts and password unconditionally. Gate it behind
  `import.meta.env.DEV`.
- `POST /auth/logout` lacks the `X-Air-Client` header check that `/auth/refresh` has, which
  allows a forced logout (CSRF).

## Things that looked good

- Argon2 password hashing, with a dummy-hash verify to keep login timing uniform.
- Refresh tokens are opaque, stored as SHA-256 hashes, HttpOnly + SameSite cookies, and
  rotated with reuse detection.
- Validation with Zod on all inputs. Prisma throughout, with no raw SQL. Meili filters are
  constant strings.
- Upload ownership checks, signed PUT URLs, size limits, and a rights attestation.
- API-key scopes are capped to the creator's permissions when the key is created.
- Rate limiting with tighter limits on auth routes. CORS is pinned to `WEB_ORIGIN`.
- No `dangerouslySetInnerHTML`, and no tokens in `localStorage`. The access token is kept
  in memory only.
