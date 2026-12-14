# Mettre à jour le pack (pour KaiiGalaxy / Claude)

Le pack est géré avec [packwiz](https://packwiz.infra.link/). Chaque commit sur `main` est reçu par les joueurs au lancement suivant.

- Ajouter un mod Modrinth : `packwiz modrinth add <slug>`  ·  CurseForge : `packwiz curseforge add <slug>`
- Mod maison : remplacer le .jar dans `mods/`
- Configs / datapack : modifier les fichiers dans `config/`, `defaultconfigs/`, `datapacks/`
- Toujours finir par `packwiz refresh`, puis commit + push.
- Ne pas mettre à jour Cobblemon ni Mega Showdown (le mod MultiTypes en dépend).
- `cobblemon-type-table` est côté joueur seulement (`side = "client"`) : il fait planter le serveur.
