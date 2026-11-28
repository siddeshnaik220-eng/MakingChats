# ChatSphere

A Next.js + Supabase real-time messaging application starter. This repository establishes the app shell, Supabase session handling, a basic live text-message flow, and the initial relational schema/RLS policies.

## Current implementation status

**Implemented in this starter**
- Next.js App Router + TypeScript + Tailwind setup
- Supabase browser/server clients and session-refresh middleware
- Email/password sign-up and sign-in UI
- Auth-triggered profile row creation
- Conversation membership query
- Last-50-message history query
- Supabase Realtime INSERT subscription for messages
- Optimistic text sending with client-generated idempotency key
- Initial normalized PostgreSQL schema and RLS policies
- Private `chat-media` storage bucket creation

**Not yet implemented / not production-ready**
- Phone OTP and Google OAuth UI/provider setup
- Secure conversation creation RPC and user search
- Group administration UI and transactional membership workflows
- Attachments upload/download UI and hardened per-conversation Storage policies
- Delivery/read receipts, reactions, typing presence, edit/delete/reply/forward UI
- Status privacy enforcement and status UI
- WebRTC call UI, signaling, TURN deployment, call history UX
- Push notifications/service worker
- End-to-end encryption (must use an audited protocol/library; this starter does not claim E2EE)
- Rate limiting, abuse prevention, observability, load tests, backups and production hardening

Do not represent the starter as a completed WhatsApp replacement until these items are implemented and tested.

## Requirements

- Node.js 20+
- A Supabase project
- npm

## Run locally

```bash
npm install
cp .env.example .env.local
# Fill NEXT_PUBLIC_SUPABASE_URL and NEXT_PUBLIC_SUPABASE_ANON_KEY
npm run dev
```

Open http://localhost:3000.

## Configure Supabase

1. Create a Supabase project.
2. Open SQL Editor and run `supabase/migrations/0001_initial_schema.sql`.
3. In Authentication > URL Configuration, add your local and deployed redirect URLs.
4. Configure email confirmation as desired.
5. Add the environment variables from `.env.example`.
6. For Google OAuth, configure the Google provider in Supabase and set its callback URL in Google Cloud Console.
7. For phone OTP, configure the Phone provider and an SMS provider in Supabase Auth.
8. Enable the `messages` table in Realtime publication if the migration did not do so automatically.

## Test two-user messaging

1. Register two distinct email accounts in two separate browser profiles/incognito sessions.
2. Create a direct conversation and add both users to `conversation_members` (a secure RPC/UI flow is a next implementation step).
3. Select the conversation in both sessions and send a message from either side.
4. Verify the message arrives in the other session without refreshing.
5. Verify a non-member cannot select the conversation or its messages.

The current UI intentionally does not expose unsafe client-side group/conversation creation. Add that through a transactional database function or a server-validated API route before using it with real users.

## Deployment

Deploy the Next.js app to Vercel or another Node-compatible host. Set all environment variables in the hosting provider. Apply database migrations to the production Supabase project. Configure production Auth redirect URLs, OAuth callback URLs, Storage policies, backups and monitoring.

## Security notes before production

- Never expose `SUPABASE_SERVICE_ROLE_KEY` in browser code.
- The anon/publishable key is expected in the browser; RLS is the security boundary.
- Review every RLS policy with adversarial tests. In particular, replace the broad example Storage read policy with object-path-aware membership checks before uploading private media.
- Add rate limiting for auth, message sending, OTP and upload endpoints.
- Validate message length, MIME type, file size and ownership server-side.
- Use private buckets and short-lived signed URLs where appropriate.
- Do not invent a custom encryption scheme. For E2EE, adopt a reviewed protocol such as Signal Protocol through a maintained implementation and plan key backup/multi-device identity carefully.
- Configure a production TURN service; public STUN alone is insufficient for reliable calling.
- Add retention, deletion, reporting, blocking and abuse-response policies.

## Suggested implementation order

1. Complete secure conversation creation and user discovery.
2. Add receipts, typing/presence, reactions and message actions.
3. Add attachment uploads with strict Storage policies.
4. Add groups and admin workflows.
5. Add statuses and privacy/viewer enforcement.
6. Add WebRTC signaling and TURN-backed calls.
7. Add push notifications and multi-device support.
8. Add E2EE, rate limits, security tests, load tests and production observability.
