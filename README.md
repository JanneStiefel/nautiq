# Nautiq

<img src="assets/logo/nautiq-logo-navy.png" alt="Nautiq" width="96">

Community app for sailors and liveaboards to ask and share technical boat repair knowledge. iOS app (App Store, v1.0.4), web app and marketing site on one Supabase backend.

Solo build: product, mobile and web frontend, backend, AI pipeline, release.

This repository documents the architecture. Source code, schema SQL, keys and deployment config are private.

| Feed | Ask and share | Repair knowledge | Community |
|---|---|---|---|
| ![](assets/screenshots/01-nautiq-overview.png) | ![](assets/screenshots/02-ask-and-share.png) | ![](assets/screenshots/03-repair-knowledge.png) | ![](assets/screenshots/04-community-context.png) |

## System

```
 iOS / Android app (Expo)      app.nautiq.world (Next.js)      nautiq.world (Vite)
            │                           │                             │
            └──────────── supabase-js / @supabase/ssr ────────────────┘
                                        │
                 ┌──────────────────────┴───────────────────────┐
                 │ Supabase                                      │
                 │  Postgres + RLS · Auth · Storage · pgvector   │
                 │  pg_net triggers ──▶ Edge Functions (Deno)    │
                 └──────────────────────┬───────────────────────┘
                                        │
              OpenAI (embeddings, gpt-4o-mini) · DeepL · Expo Push
```

| Component | Stack |
|---|---|
| Mobile app | Expo SDK, React Native, TypeScript, Expo Router (typed routes), Zustand, expo-secure-store, expo-notifications, expo-updates |
| Web app | Next.js App Router, TypeScript, Tailwind, `@supabase/ssr`, zod; deployed to Cloudflare Workers via OpenNext |
| Marketing site | Vite, React, shadcn/ui (Radix), TanStack Query |
| Backend | Supabase: Postgres, Auth, Storage, Row Level Security, pgvector, pg_net, Edge Functions |
| Testing | Vitest (app, web), Playwright (web e2e) |
| Release | EAS Build + EAS Submit (iOS), EAS Update channels `preview` / `production` with pinned runtime version |

## Data model

Core tables in `public`, built up through incremental Supabase migrations.

| Domain | Tables |
|---|---|
| Users | `users` (roles: user / admin / superadmin, boat type, model, year), `follows`, `user_blocks` |
| Content | `posts` (status: draft / pending / published / rejected, multi-category, language, `embedding vector(1536)`), `post_drafts`, `post_translations`, `comments` (replies, mentions), `post_reactions`, `bookmarks` |
| Taxonomy | `categories` (per-category `approval_required`), `category_subcategories` |
| Chat | `chat_threads`, `chat_members` (read markers), `chat_messages` |
| Moderation | `moderation_actions`, `content_reports`, `admin_audit_log`, `support_requests` |
| Notifications | `notifications`, `user_notification_preferences`, `user_push_tokens` |

Access control:
- RLS on every table; public profiles exposed only through a restricted view (`user_public_profiles`).
- Storage: path-scoped insert policies, chat media readable only by thread members, sanitized object keys.
- Account deletion via Edge Function (App Store requirement), removes user data and storage objects.

## AI pipeline

```
post insert/update ─trigger─▶ embed-post ─▶ posts.embedding ─trigger─▶ categorize-post
                               (skips if title/body unchanged)          ├─ tier 1: kNN vote over categorized posts (SQL)
                                                                        └─ tier 2: gpt-4o-mini fallback
search query ─▶ semantic-search ─▶ embed query ─▶ match_posts (cosine, HNSW)
```

| Function | Implementation |
|---|---|
| Embeddings | OpenAI `text-embedding-3-small`, 1536-d, stored in `pgvector`, HNSW index with cosine ops. Backfill function for existing posts |
| Categorization tier 1 | `classify_post_by_embedding`: nearest published, categorized neighbors with similarity > 0.55, category weights summed by similarity. Accepted at confidence ≥ 0.6; second category added if its weight > 50 % of the top one |
| Categorization tier 2 | `gpt-4o-mini` when tier 1 has no confident match. Posts that stay uncategorized go to the moderation queue |
| Semantic search | Query embedding → `match_posts` RPC, similarity threshold 0.3, top 20 |
| Translation | DeepL API, results cached in `post_translations` |

Triggers call Edge Functions asynchronously through `pg_net`, so posting never waits for the AI calls.

## Moderation

- Approval gate per category (`approval_required`), always on for uncategorized posts.
- Admin queue: approve, reject with feedback to the author, re-categorize.
- User reports, user blocks, audit log for admin actions; superadmin manages roles.
- Community rules, EULA, privacy policy and disclaimer served from nautiq.world (App Store review requirement for UGC apps).

## Notifications

`send-notifications` Edge Function: in-app notification center plus Expo Push for new comments, replies, mentions, published posts and chat messages. Per-type user preferences; tokens Expo reports as `DeviceNotRegistered` are removed.

## Web app

- Mirrors the app except chat and push.
- Public read-only access for SEO: slug-based post URLs (`/posts/[slug]`, collision suffix), profiles at `/u/[username]`.
- Same Supabase Auth: one account across app and web.

## Release flow

- `release:ios`: bump version → sync runtime version → verify EAS Update config → EAS build → auto-submit to App Store Connect.
- JS/asset fixes ship over the air through EAS Update (`preview` first, then `production`); native changes require a new build.

## Status

Live on the iOS App Store.

## License

All rights reserved. See [LICENSE.md](LICENSE.md).
