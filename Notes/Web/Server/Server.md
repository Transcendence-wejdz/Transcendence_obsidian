---
graph-size: 200
---
#module #web

Lien retour : [[Web Overview]]

App SvelteKit (`adapter-node`) dans `web/backend/sveltekit/`, pages + API `/api/…`.

- `server.mjs` : serveur HTTP + WebSocket `/ws`, un seul process Node
- `src/lib/server/` : logique serveur par domaine
- PostgreSQL via Prisma

## Connexions

- [[Database]], [[Auth]], [[Realtime]], [[Game API]], [[Frontend]]
