# Charte de collaboration Git

## Convention de nommage des branches
- main : branche stable, toujours deployable.
- feature/<sujet-court> : une fonctionnalite ou une tache, en minuscules avec des tirets.
- fix/<sujet-court> : une correction de bug.

## Regles de commits
- Un commit = un changement coherent et cible (commit atomique).
- Message au present, imperatif, explicite : "Ajouter...", "Corriger...", "Retirer...".
- Pas de secret, mot de passe, token ou donnee personnelle dans un commit.

## Criteres de revue
- Le code compile / le resultat attendu est obtenu.
- Le diff est lisible et limite au sujet de la branche.
- Les commits sont atomiques et bien nommes.
- Aucune information sensible nest exposee.

## Traitement des conflits
- Mettre a jour la branche avec "git pull --rebase origin main" avant de proposer la fusion.
- Resoudre les conflits localement, retester, puis pousser a nouveau.
- En cas de doute sur une resolution, demander une relecture avant de fusionner.

## Definition of Done
- La branche est poussee sur le depot distant.
- La revue (ou une preuve equivalente) a ete faite.
- La fusion dans main est faite sans conflit residuel.
- Lhistorique et les fichiers sont verifies par un clone de controle.

## Bonnes pratiques complementaires
- Synchroniser frequemment sa branche avec main pour limiter les divergences.
- Utiliser un fichier .gitignore pour exclure build, dependances et fichiers sensibles.
- Taguer les versions majeures livrees (ex: v1.0.0).
