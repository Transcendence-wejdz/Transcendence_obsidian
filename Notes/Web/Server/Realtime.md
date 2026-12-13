---
graph-size: 200
---
#module #web

Lien retour : [[Server]]

WebSocket `/ws` ouvert par chaque onglet. Les routes API poussent via `sendToUser` (`lib/server/realtime.ts`).

Events : `chat-message`, `game-invite`, `friends-changed`, `friend-presence`. Types dans `lib/realtime/protocol.ts`.
