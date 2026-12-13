---
graph-size: 200
---
#module #web

Lien retour : [[Infra]]

`.github/workflows/`, runners GitHub self-hosted. Choisis par label : `build`, `deploy`, `review`.

## Preview : `build-and-preview.yaml`

Push sur n'importe quelle branche sauf `main`. Runner `build`.

1. `build-web` : `docker compose build`
2. `build-unity` : build WebGL via `game-ci/unity-builder`, profil `webgl-dev`, mis de côté dans `/srv/previews/<slug>.game`
3. `deploy` : copie `web/` + le jeu dans `/srv/previews/<slug>`, `.env` généré (mot de passe DB aléatoire), `docker compose up`
4. Attend que `https://<slug>.<PREVIEW_DOMAIN>` réponde

- `<slug>` : nom de branche en minuscules, max 40 caractères
- Adminer sur `<slug>-adminer.<PREVIEW_DOMAIN>`
- Nouveau push sur la branche : la preview est recréée, base vidée
- `build-preview-cleanup.yaml` : branche supprimée → preview supprimée

## Prod : `deploy-main.yaml`

Push sur `main`. Runner `deploy`.

Mêmes étapes, profil `webgl-release`, dans `/srv/app`, projet compose `tr-prod`. La base est gardée entre deux déploiements, pas d'Adminer.

## Relecture LLM : `llm-pr-check.yaml`

PR ouverte ou mise à jour, hors draft. Runner `review`.

Claude relit la PR, commente, puis met le check en échec si un problème ❗ ou 🚨 reste ouvert. Plus strict sur les PR vers `main`.

## Sur la machine, hors repo

- Traefik : route les sous-domaines, certresolver `le`. Réseaux docker `previews` et `proxy`
- `~/.unity/credentials`, `~/.unity/Unity_lic.ulf` : licence Unity
- `~/.preview/env` : `PREVIEW_DOMAIN`
- `~/.prod/env` : `PROD_HOST`, `POSTGRES_PASSWORD`
- `~/.claude-ci/token` : token de la relecture

Côté repo : `web/compose.preview.yaml` et `web/compose.production.yaml` s'ajoutent à `compose.yaml` (labels Traefik).
