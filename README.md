# MoviDistribution

Application web de démonstration pour piloter la distribution de marchandises. Interface en français, conçue avec React, TypeScript et Vite.

## Démarrer en local

```bash
npm install
npm run dev
```

Créer un build de production avec `npm run build`.

## Fonctionnalités présentes

- Tableau de bord calculé depuis les jeux de données de démonstration : parc de 300 véhicules, 50 clients, 200 références et 500 commandes.
- Graphique de remplissage navigable par groupes de 25 véhicules, recherche et filtre des véhicules mobilisés.
- Modules de consultation des véhicules, chauffeurs, clients, produits, secteurs et commandes, avec recherche.
- Générateur heuristique multi-contraintes (poids utile, volume, palettes, secteur et disponibilité), regroupant les commandes par client et n’affectant chaque véhicule qu’une fois par journée.
- Planning journalier avec charges, taux de remplissage et raisons des échecs d’affectation.
- Export CSV du planning, sélection de date, fiche de véhicule et stockage local persistant via localStorage.

## Limites de cette première version

Il s’agit d’un prototype fonctionnel côté navigateur, et non d’un système de production multi-utilisateur. Les données sont stockées dans le navigateur : elles ne sont pas partagées entre utilisateurs et ne constituent pas une base de données serveur. L’authentification, les rôles et permissions côté serveur, Supabase/PostgreSQL, l’import Excel/CSV, les exports Excel/PDF, l’édition des référentiels, les affectations verrouillées et l’historique immuable restent à intégrer avant un déploiement opérationnel. Les capacités des véhicules de démonstration sont indicatives.

La méthode Best Fit est heuristique : elle ne garantit pas un optimum mathématique. Les capacités nulles sont protégées dans les calculs de taux de remplissage.
