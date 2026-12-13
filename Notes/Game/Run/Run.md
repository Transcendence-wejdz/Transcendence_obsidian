---
graph-size: 200
---
#module #game

Lien retour : [[Game Overview]]

Déroulé d'une partie, `Scripts/Run/`. Tout est côté serveur.

- `WaveSpawner` : vagues, élites, scaling selon le groupe
- `XPManager` / `LevelUpManager` : XP partagée, choix de classe au niveau 1, puis bonus
- `RunPortal` : portail à trouver, mène au [[Boss]]
- `ScoreManager` / `GameOverCheck` : score, fin de run, pause si un joueur déco
- `RunOptions` : mode (Coop, Versus, Arena), biome, niveau de map

## Connexions

- [[Versus]], [[Progression]]
