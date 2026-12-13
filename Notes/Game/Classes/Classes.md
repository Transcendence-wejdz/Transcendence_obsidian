---
graph-size: 200
---
#module #game

Lien retour : [[Game Overview]]

Classes jouables : Warrior, Archer, Lancer, Pawn, [[Monk]].

- `ClassKit` : stats + un `AbilityKit` par slot (Attack, Special, Ultimate)
- `AbilityKit` + modules : projectile, charge, combo, bouclier, heal, build…
- Assets dans `Data/Classes/<Classe>/`
- `LevelUpBonusCatalog` : bonus de level-up, 3 bonus de classe au niveau 1

## Connexions

- [[Player]], [[Combat]], [[Editor]] (previews des kits)
