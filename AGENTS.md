# Pièges connus sur ce projet (Architecture Hexagonale) — Lire en priorité

Les LLMs ont tendance à ignorer les frontières architecturales. Voici les erreurs classiques à NE PAS FAIRE :

## 1. La Fuite de l'ORM (Infrastructure -> Domain)
- **Erreur courante** : Décorer les entités du `src/domain` avec des décorateurs TypeORM ou Prisma.
- **Solution imposée** : Le `src/domain` doit contenir des classes ou interfaces PURES. Les schémas de base de données (TypeORM/Prisma) doivent rester dans `src/infrastructure`. Utilise un Mapper dans l'infrastructure pour convertir un modèle DB en Entité métier.

## 2. Le Bypass des Ports (Application -> Infrastructure)
- **Erreur courante** : Importer directement un repository ou un service externe dans un Use Case (`src/application`).
- **Solution imposée** : Le Use Case ne doit dépendre que d'Interfaces (Ports) définies dans le domaine. L'injection de dépendance se fait au niveau de l'infrastructure ou du conteneur d'injection.

## 3. La Validation Redondante ou Mal Placée
- **Erreur courante** : Valider toutes les règles métier dans les contrôleurs HTTP (avec Zod, class-validator) et avoir des entités anémiques (juste des getters/setters).
- **Solution imposée** : La validation de structure (HTTP request) se fait dans l'infrastructure. La validation métier (ex: le prix doit être > 0) se fait obligatoirement dans les Value Objects ou les Entités du `src/domain` au moment de leur instanciation.

## 4. Raccourcis de Test
- **Erreur courante** : Écrire un test unitaire pour un Use Case en utilisant une vraie base de données.
- **Solution imposée** : Utilise toujours des implémentations *In-Memory* des Ports (ex: `InMemoryUserRepository`) pour tester la couche `application`. La vraie DB ne sert que pour les tests d'intégration de `infrastructure`.
