# ChatSphere architecture

```text
Browser / Mobile Web
       |
       v
Next.js App Router (UI + server routes)
       |
       +---- Supabase Auth (JWT/session)
       |
       +---- PostgreSQL (RLS-enforced data)
       |        +-- conversations / members
       |        +-- messages / receipts / reactions
       |        +-- groups / calls / statuses
       |
       +---- Supabase Realtime (message events, presence, typing)
       |
       +---- Supabase Storage (private media objects)
       |
       +---- WebRTC peers <---- signaling ----> Realtime / server
                    |
                    +---- STUN/TURN (connectivity relay)
```

## Trust boundaries
- Browser uses only the publishable/anon key and user session.
- PostgreSQL RLS authorizes row access; UI hiding is not authorization.
- Service-role credentials are server-only and should be avoided where user-scoped RLS is sufficient.
- Storage objects must be scoped to conversation membership.
- WebRTC signaling authenticates both participants and validates conversation membership.
