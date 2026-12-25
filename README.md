# Data Act | Synchronisation de données entre S3 et Strapi

**AWS Lambda · Amazon S3 · Node.js · Strapi**

Le projet transforme des fichiers CSV déposés dans S3 en fiches consultables dans Strapi. Les équipes peuvent retrouver les lignes écartées dans une collection dédiée et corriger le fichier d’origine.

[Lire la fonction Lambda](lambda/index.mjs) · [Consulter le schéma métier](src/api/data-act/content-types/data-act/schema.json)

## Cycle d’import

| Étape | Décision |
| --- | --- |
| Lecture | Le SDK AWS liste et télécharge les fichiers du bucket. |
| Validation | Chaque ligne passe par `validateDataRow`. Les erreurs sont associées au fichier source dans `import-errors`. |
| Synchronisation | La Lambda compare les lignes valides aux fiches existantes pour créer ou actualiser les enregistrements. |
| Réconciliation | La fonction supprime les fiches dont le titre est absent de la liste des titres valides. |

> **Avant un import**, vérifier que les fichiers forment un export complet. Une ligne rejetée peut retirer son titre de l’ensemble utilisé pour la réconciliation.

## Accès aux services

Le client S3 utilise les identifiants fournis au SDK par son environnement. La Lambda lit `StrapiUrl` et `StrapiToken` et joint le jeton aux requêtes HTTP dans l’en-tête `Authorization: Bearer …`. Le secret JWT de l’administration et le sel des jetons API sont configurés séparément dans [config/admin.ts](config/admin.ts).

## Développement Strapi

Strapi comes with a full featured [Command Line Interface](https://docs.strapi.io/dev-docs/cli) (CLI) which lets you scaffold and manage your project in seconds.

```bash
npm install
npm run develop
```

Cette commande lance le CMS localement. La fonction Lambda s’exécute dans son propre environnement AWS.
