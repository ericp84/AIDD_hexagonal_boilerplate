# Instructions Système & Règles de l'Architecture Hexagonale

Tu dois respecter scrupuleusement ces règles pour maintenir un code propre et découplé.

## 1. La Règle de Dépendance (La plus importante)

Les dépendances ne peuvent pointer que vers l'intérieur (vers le domaine métier).

- **`src/domain`** : C'est le cœur. Il ne dépend de RIEN. Pas d'ORM, pas de framework HTTP, pas de librairie externe (sauf utilitaires natifs purs).
- **`src/application`** : Contient les Use Cases (l'orchestration). Dépend de `src/domain`. Ne dépend pas de `src/infrastructure`.
- **`src/infrastructure`** : Contient tout ce qui touche à l'extérieur (Base de données, API, UI, Frameworks). Dépend de `src/application` et `src/domain`.

## 2. Inversion de Contrôle (Ports & Adapters)

- Le `domain` ou l'`application` définit des **Ports** (interfaces TypeScript). Exemple : `IUserRepository`.
- L'`infrastructure` définit des **Adapteurs** qui implémentent ces Ports. Exemple : `PostgresUserRepository implements IUserRepository`.

## 3. Entités vs Modèles DB

- Les Entités du `domain` encapsulent les règles de gestion (elles lancent des exceptions si les données sont invalides).
- Ne retourne JAMAIS un objet de l'ORM directement depuis un Repository vers un Use Case.
- Utilise toujours un "Mapper" dans l'infrastructure : `Mapper.toDomain(dbEntity)` et `Mapper.toPersistence(domainEntity)`.

## 4. Value Objects

Utilise des Value Objects pour les attributs qui ont une signification métier spécifique (ex: Email, Montant, Identifiant). Un Value Object est immuable et s'auto-valide lors de sa création.
