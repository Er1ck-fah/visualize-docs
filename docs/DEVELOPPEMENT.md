# Guide de développement

Détails techniques pour l’équipe de développement (en français). Présentation du projet : [README](../README.md). Plan de réalisation : [PLAN.md](PLAN.md).

## Organisation

| Dossier | Contenu |
|---|---|
| `apps/vitrine` | Site public : catalogue, simulateur, éditeur de personnalisation, panier, commande, compte client |
| `apps/back-office` | Administration : commandes et encaissements, clients, paiements, catalogue, réglages et pages de la vitrine, équipe |
| `packages/backend` | Base de données, prix, authentification, e-mails, fichiers et PDF d'impression. `server/` ne s'exécute que côté serveur ; `shared/` sert aussi au navigateur |
| `packages/ui` | Thème et composants communs |
| `e2e` | Tests de bout en bout |

Une règle métier va dans `packages/backend`, jamais dans une application. Les deux applications ne s'importent pas entre elles.

## Démarrer

1. Copier `.env.example` en `.env` et remplir `POSTGRES_PASSWORD`, `STORAGE_SECRET_KEY` et `NEXTAUTH_SECRET` (32 caractères au minimum).
2. Lancer `docker compose up --build --watch`.
3. Copier `config/equipe.example.json` en `config/equipe.json`, y inscrire les utilisateurs du back-office, puis lancer `docker compose run --rm migrate npm run staff -- --fichier`.
4. Ouvrir dans la boîte e-mail de test l'invitation reçue, et choisir son mot de passe. Ensuite, le back-office s'ouvre avec l'adresse e-mail et ce mot de passe ; « Mot de passe oublié ? » envoie un nouveau lien.

| Service | Adresse par défaut | Variable |
|---|---|---|
| Vitrine | http://localhost:4310 | `VITRINE_PORT` |
| Back-office | http://localhost:4318 | `BACKOFFICE_PORT` |
| Boîte e-mail de test | http://localhost:4314 | `MAILPIT_UI_PORT` |
| PostgreSQL | 127.0.0.1:4311 | `POSTGRES_PORT` |
| Stockage S3 | http://localhost:4312 | `STORAGE_PORT` |

Toute la configuration est dans `.env`. Si un port d'application change, adapter aussi `VITRINE_URL` ou `BACKOFFICE_URL`.

Un catalogue de départ (articles et prix publiés par Ultranet Print, plus des livres à prix provisoires) est chargé au démarrage en développement, jamais en production. Il se modifie dans `packages/backend/prisma/demo-catalog.ts` ; un article déjà en base n'est pas écrasé.

Vente : `TAX_RATE_BPS`, `DELIVERY_FEE` (hors taxes) et `PICKUP_ADDRESS` sont à régler dans `.env`.

Commandes fictives pour le tableau de bord : `docker compose exec back-office npm run db:demo`, et `npm run db:demo -- --clean` pour les supprimer.

Tailles maximales acceptées, en Mo : `UPLOAD_MAX_MB` pour une image, `DOCUMENT_MAX_MB` pour un fichier joint au panier, `EXPORT_MAX_MB` pour l'ensemble des faces d'un design validé. Les très grands formats peuvent demander plus.

## Ajouter une police à l'éditeur

Déposer le fichier `woff2` dans `apps/vitrine/public/polices`, sa licence dans `LICENCES.txt`, puis déclarer la famille dans `packages/backend/src/shared/fonts.ts`. Ne jamais retirer une police utilisée par un design existant.

## Langues de la vitrine

Français (`/…`), anglais (`/en/…`) et allemand (`/de/…`). Le back-office est en français.

- **Interface :** le texte français sert de clé, par exemple `t("Panier")`. Les traductions sont dans `packages/backend/src/shared/messages/en.ts` et `de.ts`. Une traduction manquante empêche la compilation, un texte inutilisé fait échouer un test.
- **Articles :** noms, descriptions et options sont traduits dans la colonne `translations` de la base. Sans traduction, le français s'affiche.
- **Ajouter une langue :** la déclarer dans `shared/i18n.ts`, créer son dictionnaire, puis dessiner son drapeau dans `components/language-menu.tsx`.

## Utilisateurs du back-office

`config/equipe.json` (jamais commité) contient une ligne par personne :

| Champ | Valeur |
|---|---|
| `email` | Adresse de connexion. Un membre sans mot de passe reçoit une invitation pour le choisir (lien valable 48 heures) |
| `nom` | Facultatif |
| `role` | `ADMIN` (tout : catalogue, clients, paiements, vitrine, équipe), `OPERATOR` (commandes et encaissements) ou `CLIENT` (aucun accès) |

Après chaque modification : `docker compose run --rm migrate npm run staff -- --fichier`. Retirer une ligne ne retire pas l'accès : mettre `CLIENT`. La page « Équipe » du back-office modifie les mêmes rôles ; relancer la commande rétablit ceux du fichier.

## Ajouter une page au back-office

Toute page passe par `staffPage(permission, …)`, toute action par `staffAction(permission, …)` et toute route API par `staffRoute(permission, …)`. Un test échoue sinon. Les formulaires utilisent `ActionForm` ; une erreur prévue se lève avec `StaffError` et s'affiche telle quelle.

## Réglages de la vitrine

La page « Vitrine » du back-office remplace les valeurs du `.env` (`APP_NAME`, `CONTACT_PHONE`, `OPENING_HOURS`, `PICKUP_ADDRESS`, `DELIVERY_FEE`, `TAX_RATE_BPS`) dès qu'un champ est rempli. Vider un champ rend la valeur du `.env`. Ses onglets (Boutique, Livraison, Entreprise et TVA, E-mails) passent par `updateSettings(clés, …)`, qui ne touche qu'aux clés de l'onglet et inscrit l'avant/après au journal. Les clés secrètes des prestataires de paiement restent dans le `.env`.

## Sauvegardes

Le service `backup` sauvegarde chaque jour (`BACKUP_HOUR`, en UTC) la base et les fichiers dans `./backups/<date>/`, avec leurs empreintes, et garde `BACKUP_KEEP_DAYS` jours. Sauvegarde immédiate : `docker compose run --rm --no-deps backup maintenant`. Restauration (écrase tout, demande confirmation, sur le serveur Linux) : `./scripts/backup/restore.sh backups/<date>`. Copier `./backups` hors du serveur.

## Contrôles

`npm install`, `npm run db:generate`, puis `npm run lint`, `npm run typecheck`, `npm test`. Avec la pile démarrée : `npm run e2e`.
