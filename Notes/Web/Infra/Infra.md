---
graph-size: 200
fichiers:
  - "[[compose.yaml]]"
  - "[[nginx.conf]]"
---
#module #web

Orchestration et terminaison TLS.

## Fichiers

- <a href="#vault://../web/compose.yaml" class="LinkRelativeTo">compose.yaml</a> — orchestration : service web + service `certs` (génère un cert self-signed au premier boot) + nginx
- <a href="#vault://../web/nginx/nginx.conf" class="LinkRelativeTo">nginx/nginx.conf</a> — reverse proxy, redirect HTTP→HTTPS, terminaison TLS
- `compose.preview.yaml`, `compose.production.yaml`, `nginx.production.conf` : previews et prod, voir [[CI-CD]]

## Connexions

- Orchestre [[Server]]
