---
graph-size: 200
---
#module #web

Lien retour : [[Server]]

Routes `/api/game/*` appelées par le jeu.

- `run/start` → `run/checkpoint` → `reward` : le serveur juge l'or gagné, une seule run payée à la fois
- `profile`, `upgrade`, `history`, `leaderboard`
- `unity-id` : lie le compte au joueur Unity (token vérifié)
- `session` : heartbeat de la page `/game`

## Connexions

- [[Networking]], [[Progression]]
