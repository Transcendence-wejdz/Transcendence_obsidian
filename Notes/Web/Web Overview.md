---
graph-size: 300
---
#Main #web

Site du jeu : comptes, amis, chat, classements, et page `/game` qui charge le build WebGL.

## Modules

- [[Server]] — SvelteKit + Prisma/PostgreSQL : [[Database]], [[Auth]], [[Realtime]], [[Game API]]
- [[Frontend]] — pages, design system, i18n
- [[Infra]] — Docker Compose + nginx/TLS, [[CI-CD]]

## Fonctionnalités

- [[Chat]], [[Web Friends]], [[Leaderboards]], [[Game Drawer]]

## Connexions

- [[Game Overview]] : le jeu parle au site via [[Game API]] et la page `/game`
