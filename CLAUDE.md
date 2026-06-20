@AGENTS.md
@docs/00_regles_hexagonales.md
@docs/02_workflow_tdd.md

# Clean Architecture — Guide Agent

Ce projet suit strictement les principes de la Clean Architecture (Architecture Hexagonale).
Le métier est le centre de l'application et n'a aucune dépendance externe.

## Références obligatoires

| Sujet | Fichier |
|-------|---------|
| Règles architecturales | `docs/00_regles_hexagonales.md` |
| Processus de dev (TDD) | `docs/02_workflow_tdd.md` |
| Langage Ubiquitaire | `docs/01_domain_ubiquitous.md` |
| État d'avancement | `progress.md` |
| Specs des features | `docs/features/` |
| Décisions techniques (ADR) | `docs/adr/` |

## Début de session

1. Lire `progress.md` en premier pour connaître l'état du projet et la tâche en cours.
2. Lire le `docs/01_domain_ubiquitous.md` pour utiliser le bon vocabulaire.

## Règles de travail

- **Max 3 fichiers modifiés** par batch sans autorisation explicite.
- **Règle de Dépendance Absolue** : Le dossier `src/domain` ne doit importer AUCUNE librairie (sauf utilitaires natifs purs).
- **TypeScript strict** : `any` est interdit.
- **Fail Fast** : En cas d'erreur de test ou de compilation, on s'arrête, on analyse et on répare avant d'avancer.
- **Mise à jour du contexte** : Après chaque implémentation validée par des tests, mets à jour `progress.md`.
