# Workflow de Développement (TDD & Inside-Out)

Toute nouvelle fonctionnalité DOIT être développée en suivant ce cycle précis de l'intérieur (Domaine) vers l'extérieur (Infrastructure).

## Étape 1 : Le Domaine (Cœur métier)
1. Créer le fichier de test unitaire pour l'Entité ou le Value Object.
2. Écrire le test décrivant une règle métier spécifique.
3. Implémenter le code de l'Entité dans `src/domain` pour faire passer le test.
4. *Commit*.

## Étape 2 : L'Application (Les Use Cases)
1. Définir le Port (Interface) requis dans `src/domain/ports/` (ex: `IUserRepository`).
2. Créer une implémentation "In-Memory" (Fausse base de données en mémoire) de ce Port pour les tests.
3. Créer le fichier de test pour le Use Case dans `src/application`.
4. Écrire le test en injectant le repository In-Memory.
5. Implémenter le Use Case dans `src/application/usecases/` jusqu'à ce que le test passe.
6. *Commit*.

## Étape 3 : L'Infrastructure (Base de données, API, UI)
1. Implémenter l'Adapteur réel (ex: `PostgresUserRepository`) dans `src/infrastructure/adapters/`.
2. Mapper les Entités DB vers les Entités Domaine.
3. Créer les points d'entrée (Contrôleurs REST, Resolvers GraphQL, ou UI React).
4. Écrire un test d'intégration liant le contrôleur, le use case et la DB (ou un mock).
5. *Commit*.

**Rappel IA : Ne commence JAMAIS par le schéma de base de données ou l'API.**
