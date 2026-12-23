<div align="center">

# Visualize

**Imprimerie en ligne multi-ateliers — Ultranet Print SUARL, Cameroun**

Le client configure un article, voit le prix exact, le personnalise dans son navigateur et commande auprès d’une ou de plusieurs imprimeries dans un seul panier.<br>
Chaque imprimerie pilote son catalogue et ses commandes depuis un back-office ; la plateforme valide les ateliers, prélève une commission et les reverse.

[English](README.md) · **Français** · [Deutsch](README.de.md)

![Next.js 16](https://img.shields.io/badge/Next.js-16-000?logo=nextdotjs)
![React 19](https://img.shields.io/badge/React-19-149eca?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178c6?logo=typescript&logoColor=white)
![PostgreSQL 17](https://img.shields.io/badge/PostgreSQL-17-336791?logo=postgresql&logoColor=white)
![Prisma 7](https://img.shields.io/badge/Prisma-7-2d3748?logo=prisma&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ed?logo=docker&logoColor=white)
![CI](https://img.shields.io/badge/CI-lint%20%C2%B7%20types%20%C2%B7%20tests%20%C2%B7%20e2e-2ea44f?logo=githubactions&logoColor=white)

</div>

---

> **Ce dépôt contient uniquement la documentation du projet.** Le code source est dans un dépôt privé ; les chemins de fichiers cités ci-dessous y renvoient.

> **État — décembre 2026.** Vitrine, éditeur, back-office et place de marché (ateliers, commandes scindées, grand livre, reversements, litiges, statistiques) sont livrés et couverts par les tests. **Pas encore en service :** le paiement Mobile Money en ligne (Notch Pay, en attente des clés marchand) et la mise en production (lot 8 : proxy, HTTPS, en-têtes de sécurité). Voir [État et feuille de route](#état-et-feuille-de-route).

## En bref

| | |
|---|---|
| **Utilisateurs** | Clients (vitrine, FR · EN · DE), équipes des imprimeries (back-office, FR), opérateur de la plateforme |
| **Modèle** | Place de marché : la plateforme encaisse, garde une commission figée à la commande et reverse chaque atelier à partir d’un grand livre non modifiable |
| **Technique** | Next.js 16 (App Router) · React 19 · TypeScript 6 strict · Tailwind 4 · Prisma 7 · PostgreSQL 17 · SeaweedFS (S3) · NextAuth 4 · zod 4 |
| **Exécution** | Docker Compose, un seul `.env` à la racine, aucun service sur son port par défaut |
| **Contrôles** | ESLint, `tsc` sur chaque espace de travail, 421 tests unitaires (Vitest), 23 parcours de bout en bout (Playwright), tous en CI |
| **Montants** | Francs CFA entiers (XAF), prix hors taxes, taux en points de base |

## Sommaire

- [Périmètre](#périmètre)
- [Captures d’écran](#captures-décran)
- [Architecture](#architecture)
- [Modèle de données](#modèle-de-données)
- [Sécurité](#sécurité)
- [Démarrer](#démarrer)
- [Configuration](#configuration)
- [Accès au back-office](#accès-au-back-office)
- [Développer](#développer)
- [Tests et CI](#tests-et-ci)
- [Exploitation](#exploitation)
- [État et feuille de route](#état-et-feuille-de-route)
- [Dépannage](#dépannage)
- [Organisation du code](#organisation-du-code)

## Périmètre

- **Vitrine** — catalogue filtrable par catégorie, imprimerie, ville et prix ; simulateur de prix en direct ; éditeur gratuit dans le navigateur avec PDF prêt à imprimer (fond perdu de 3 mm) ; un panier pour toutes les imprimeries ; compte client avec Google ou Facebook ; rien de ce qu’un visiteur a créé ne se perd à la connexion.
- **Back-office** — files de commandes aux seules étapes permises, factures numérotées, remboursements ; gestion du catalogue (actions et prix en masse, programmation, simulateur de marge, historique avec rétablissement, relecture, médiathèque) ; CMS de la vitrine (diapositives, pages, réglages, e-mails) ; équipe à cinq rôles, double authentification obligatoire pour les administrateurs.
- **Place de marché** — inscription des ateliers avec pièces légales et échéances fiscales, cloisonnement des données par atelier, commande scindée, commission, grand livre et lots de reversement, litiges avec fonds retenus, badge de confiance, statistiques.

<details>
<summary><strong>Catalogue complet des fonctionnalités</strong></summary>

**Vitrine (`apps/vitrine`)**

| | |
|---|---|
| **Catalogue** | Catégories et types, formats standard internationaux, galeries photo, livres sous toutes leurs formes ; filtre vertical de tous les articles (catégorie, imprimerie, ville, prix, promotion, express), filtres actifs retirables, tri, « Charger plus », aperçu rapide, recherche des articles, catégories et imprimeries, vus récemment, « Souvent commandés ensemble », avis clients vérifiés, questions fréquentes, données structurées pour les moteurs de recherche, partenaires, animations au défilement |
| **Imprimeries** | Page « Nos imprimeries » filtrable par ville, page de chaque imprimerie (couverture, logo, présentation, spécialités, articles), « Imprimé par » sur chaque article, filtre et tri par imprimerie dans les catégories, inscription en ligne d'un atelier, « Mon atelier » au back-office, rappels et suspension aux échéances fiscales |
| **Prix en direct** | Chaque option, palier de quantité ou nombre de pages met le prix à jour aussitôt ; frais de calage et production express ; prix hors taxes, en francs CFA |
| **Promotions** | Prix barrés datés, codes promo à la commande |
| **Éditeur de design** | Gratuit et sans compte : textes, images, formes, QR code, modèles ; italique, souligné, espacement, interligne, contour, ombre, opacité, rotation, alignement sur la page, miroir et retouche des images ; aperçu en direct de la pièce imprimée ; PDF d’impression RVB avec 3 mm de fond perdu |
| **Commande** | Un panier pour toutes les imprimeries, une commande par imprimerie ; livraison par zone propre à chaque imprimerie (offerte au-delà d’un montant) ou retrait chez elle ; espèces ou Mobile Money hors site enregistrés par l’imprimerie (Mobile Money en ligne via Notch Pay : en attente des clés marchand) |
| **Compte client** | E-mail et mot de passe, Google ou Facebook (inscription en un clic, boutons affichés seulement si les clés sont posées) ; réinitialisation par e-mail ; commandes et factures PDF, designs, profil, adresses, appareils connectés ; supprimer son compte le désactive seulement : se réinscrire avec la même adresse le rend, données comprises |
| **Rien ne se perd** | Le design et le panier d’un visiteur le suivent à la connexion, même si le compte est activé sur un autre appareil |
| **Langues** | Français, anglais et allemand, articles et e-mails compris |

**Back-office (`apps/back-office`)**

| | |
|---|---|
| **Tableau de bord** | Chiffre d’affaires, commandes à traiter, meilleures ventes ; barre latérale avec badge « à traiter », recherche de commande |
| **Commandes** | Files de travail, seules les étapes permises, fichiers à télécharger, badge EXPRESS, encaissement au comptoir, factures PDF numérotées sans trou, remboursements, notes internes |
| **Catalogue** | Articles, options, suppléments, remises par quantité, quantités min/max/pas, délai de fabrication, frais de calage, production express, galerie, prix barré, questions fréquentes en trois langues ; liste des articles avec recherche, filtres (catégorie, statut, sans photo, traduction ou délai manquant) et tri (ventes et vues sur 30 jours, complétude), actions groupées (mettre en vente ou hors ligne, changer de catégorie, appliquer ou retirer une promotion), jauge « fiche à compléter » avec sa liste sur chaque article, duplication en un clic (options, remises et photos comprises, hors ligne), prix en masse en pourcentage avec arrondi ou par fichier CSV (export, modification, renvoi), suppléments des options compris, toujours avec un aperçu avant application et inscrits au journal ; aperçu d'un article hors ligne sur la vitrine par lien signé, mise en vente programmée, coûts de revient et simulateur de prix et de marge (commission comprise), historique de chaque article avec rétablissement d'une version ; relecture par la plateforme des nouveaux articles des ateliers, pause temporaire avec message sur la vitrine, médiathèque (dossiers, texte alternatif, « utilisée dans… », remplacement partout) et ordre des articles et catégories par glisser-déposer |
| **Avis clients** | Relecture des avis (publier, écarter, réponse publique), propre à chaque imprimerie |
| **Vitesse** | Vitesse ressentie par les vrais visiteurs (Core Web Vitals, 75e centile, téléphone et ordinateur, pages les plus lentes) |
| **Promotions** | Codes promo (% ou montant, dates, minimum, limites d’usage, catégories) avec utilisations et chiffre d’affaires par code |
| **Accueil** | Diapositives du haut de page : ordre, visibilité, catégories, offres libres avec photo et traductions, durée de défilement |
| **Réglages de la vitrine** | Coordonnées, horaires, textes en trois langues, zones de livraison, identité légale et TVA, réseaux sociaux, e-mails clients avec envoi d’essai |
| **Équipe** | Cinq rôles (administrateur, opérateur, graphiste, caissier, gestionnaire du catalogue), double authentification obligatoire pour les administrateurs, invitations par e-mail, alertes personnelles (nouvelle commande, paiement, annulation) |
| **Ateliers** | Place de marché : création, validation, refus motivé, suspension et réactivation des imprimeries partenaires (e-mail à chaque décision), dossier légal obligatoire dès la création (RCCM, carte de contribuable, attestation de conformité fiscale, quittance d’impôts, pièce d’identité du gérant) examiné pièce par pièce avec date de validité des pièces fiscales — pas d’activation sans dossier complet —, commission, compte de reversement, membres et propriétaire ; chaque atelier ne voit que ses articles, commandes, paiements et promotions, avec un sélecteur pour qui en gère plusieurs |
| **Reversements** | Grand livre par atelier, sans retouche possible (vente, commission, remboursement, reversement, correction motivée) ; une vente devient reversable 7 jours après la livraison, à partir de 5 000 F ; la plateforme prépare un lot (fichier CSV pour l’envoi groupé Mobile Money ou bancaire), saisit la référence de chaque transaction ou son échec (le montant revient au solde), l’atelier est prévenu par e-mail ; relevé mensuel PDF ; rapprochement du mois entre l’encaissé et le grand livre ; un compte de reversement changé depuis moins de 7 jours est signalé avant l’envoi |
| **Confiance** | Chaque commande garde sa date promise (jours ouvrés du lundi au samedi, express compris) et sa date de mise à disposition ; le client signale un problème sur une commande payée jusqu’à 14 jours après la livraison, échange avec l’imprimerie et la plateforme sur la page de sa commande (e-mail à chaque réponse), et la plateforme tranche (remboursement consigné au grand livre, accord à l’amiable, rejet) — la vente n’est pas reversée tant que la réclamation est ouverte ; note de l’imprimerie tirée des avis publiés, délais tenus, badge « Recommandée » et classement sur « Nos imprimeries » ; carte « Confiance » dans « Mon atelier » qui dit ce qui manque pour le badge |
| **Statistiques** | Page « Statistiques » de chaque imprimerie sur 30 jours, 3 mois ou 12 mois, comparés à la période précédente : revenu, net après commission, commandes payées, panier moyen, courbe du revenu par jour, semaine ou mois, ventes par catégorie, clients nouveaux et fidèles, livraison ou retrait, délais tenus, fabrication moyenne et commandes en retard maintenant, note, remboursements et litiges ; tableau par article avec les vues de la fiche (un compteur anonyme par jour) et la conversion, export CSV. Vue d’ensemble pour la plateforme : volume, commission, imprimeries actives, nouvelles et en attente, volume par ville et tableau comparatif de toutes les imprimeries, chacune ouvrant ses propres statistiques |
| **Journal** | Qui a changé quoi, et quand, avec l’avant et l’après |

</details>

## Captures d’écran

<table>
<tr><td width="50%" valign="top"><img src="docs/captures/vitrine-accueil.png" alt="Vitrine — accueil"><br><sub>Vitrine — accueil</sub></td><td width="50%" valign="top"><img src="docs/captures/vitrine-produit.png" alt="Fiche article avec prix en direct"><br><sub>Fiche article avec prix en direct</sub></td></tr>
<tr><td width="50%" valign="top"><img src="docs/captures/vitrine-editeur.png" alt="Éditeur avec aperçu après impression"><br><sub>Éditeur avec aperçu après impression</sub></td><td width="50%" valign="top" align="center"><img src="docs/captures/vitrine-mobile.png" alt="Fiche article sur mobile" width="230"><br><sub>Fiche article sur mobile</sub></td></tr>
<tr><td width="50%" valign="top"><img src="docs/captures/bo-tableau-de-bord.png" alt="Back-office — tableau de bord"><br><sub>Back-office — tableau de bord</sub></td><td width="50%" valign="top"><img src="docs/captures/bo-commandes.png" alt="Files de commandes"><br><sub>Files de commandes</sub></td></tr>
<tr><td width="50%" valign="top"><img src="docs/captures/bo-statistiques.png" alt="Statistiques de l’atelier"><br><sub>Statistiques de l’atelier</sub></td><td width="50%" valign="top"><img src="docs/captures/bo-prix-en-masse.png" alt="Prix en masse : aperçu avec suppléments d’options"><br><sub>Prix en masse : aperçu avec suppléments d’options</sub></td></tr>
</table>

<sub>Captures de la pile locale avec les données de démonstration.</sub>

## Architecture

```mermaid
flowchart LR
  C[Navigateur du client] -->|HTTPS| V[Vitrine<br>Next.js]
  S[Équipe de l'atelier] -->|HTTPS| B[Back-office<br>Next.js]
  V --> K[packages/backend<br>règles métier]
  B --> K
  B -. tâches planifiées<br>chaque minute .-> B
  K --> P[(PostgreSQL 17)]
  K --> F[(SeaweedFS<br>fichiers S3)]
  K --> M[SMTP<br>e-mails]
  X[service backup] -. chaque jour .-> P
  X -. chaque jour .-> F
```

### Décisions clés

| Décision | Pourquoi |
|---|---|
| **Les règles métier vivent seulement dans `packages/backend`** (`server/` côté serveur, `shared/` pur et utilisable dans le navigateur) | Vitrine et back-office ne peuvent pas diverger ; les deux applications ne s’importent jamais |
| **Le serveur recalcule chaque montant** sous verrou de ligne (`SELECT … FOR UPDATE`) avant d’enregistrer une commande ou un panier | Le navigateur ne fait qu’afficher ; une requête trafiquée ne change pas ce qui est facturé |
| **Montants entiers, taux en points de base** | Aucun arrondi flottant dans les prix, commissions ou TVA |
| **Grand livre non modifiable, imposé par un déclencheur en base** | Reversements vérifiables ; une correction est une nouvelle écriture motivée, jamais une retouche |
| **Commission figée sur la commande** | Changer le taux d’un atelier ne réécrit jamais les ventes passées |
| **Cache de contenu indexé sur une version incrémentée par des déclencheurs** | Pages de la vitrine servies depuis le cache et rafraîchies dès qu’un article ou un réglage change, sans purge manuelle |
| **Tâches planifiées dans le back-office** (`instrumentation.ts` appelle des routes protégées par HMAC) | Pas de conteneur cron en plus ; mises en vente programmées chaque minute, échéances fiscales toutes les six heures |
| **Un seul `.env`, ports non standard** | Un seul endroit pour tout régler ; aucun conflit avec d’autres piles locales |
| **Les comptes sont désactivés, jamais supprimés** | Commandes, factures et grand livre gardent leur historique ; une nouvelle inscription réactive le compte |

## Modèle de données

| Domaine | Entités principales |
|---|---|
| Identité | `User`, `Account`, `Session`, `PasswordToken`, `LoginFailure` |
| Place de marché | `Workshop`, `WorkshopMember`, `WorkshopDocument` |
| Catalogue | `Category`, `Subcategory`, `Product`, `ProductOption`, `PriceTier`, `File` (médias), `Review`, `ProductView` |
| Personnalisation | `Design` (document de l’éditeur, conservé à la connexion) |
| Ventes | `Cart`, `CartItem`, `Checkout` (un paiement) → une `Order` par atelier → `OrderItem`, `OrderStatusHistory`, `Payment`, `PromoCode` |
| Argent | `LedgerEntry` (non modifiable), `PayoutBatch`, `Payout` |
| Confiance | `Dispute`, `DisputeMessage` |
| Plateforme | `SiteSettings`, `Page`, `ContentVersion`, `AuditLog`, `OutboundMessage`, `WebhookEvent`, `WebVital` |

Le schéma est dans `packages/backend/prisma/schema.prisma` ; chaque changement part en migration SQL relue.

## Sécurité

- **Mots de passe** dérivés par scrypt (N = 2¹⁵), comparés en temps constant ; 5 échecs de connexion en 15 minutes bloquent l’adresse.
- **Double authentification** (TOTP) obligatoire pour les administrateurs, avec dix codes de secours à usage unique.
- **Droits vérifiés côté serveur** : chaque page et action du back-office passe par une garde de permission ; chaque requête est limitée à l’atelier courant ; les droits de plateforme ne valent que depuis l’atelier opérateur.
- **Liens signés et appels de tâches** en HMAC-SHA-256 avec comparaison en temps constant (aperçus d’articles, tâches planifiées).
- **Secrets** (base, stockage, authentification, clés de paiement) seulement dans `.env`, jamais en base ni dans le dépôt ; les journaux masquent les champs sensibles.
- **Fichiers envoyés** limités en taille et rangés dans un stockage compatible S3 ; les fichiers des clients sont privés, les images publiques servies en variantes redimensionnées.
- **Reste pour la production (lot 8) :** proxy avec HTTPS, en-têtes de sécurité, limitation du débit des requêtes, revue OWASP ASVS L2.

## Démarrer

Prérequis : Docker avec Compose ; Node.js ≥ 22.12 pour les tests et l’outillage.

```bash
cp .env.example .env     # renseigner POSTGRES_PASSWORD, STORAGE_SECRET_KEY, NEXTAUTH_SECRET (32 caractères ou plus)
docker compose up --build --watch
```

| Service | Adresse | Variable |
|---|---|---|
| Vitrine | http://localhost:4310 | `VITRINE_PORT` |
| Back-office | http://localhost:4318 | `BACKOFFICE_PORT` |
| Boîte e-mail de test (Mailpit) | http://localhost:4314 | `MAILPIT_UI_PORT` |
| PostgreSQL | 127.0.0.1:4311 | `POSTGRES_PORT` |
| Stockage S3 | http://localhost:4312 | `STORAGE_PORT` |

`compose.override.yml` (chargé automatiquement) lance les deux applications en mode développement avec synchronisation des fichiers, ports ouverts sur `127.0.0.1` seulement. Un catalogue de départ avec les articles d’Ultranet Print se charge au premier démarrage. `docker compose -f compose.yml up --build` lance les images de production.

## Configuration

Tout tient dans un seul `.env` à la racine (modèle : `.env.example`). Les réglages de la boutique modifiés au back-office (nom, téléphone, horaires, livraison, TVA, textes) remplacent le `.env` sans redéploiement ; un champ vide reprend la valeur du `.env`.

| Groupe | Variables |
|---|---|
| Adresses, ports, exécution | `VITRINE_URL`, `BACKOFFICE_URL`, `*_PORT`, `BUSINESS_TIMEZONE`, `LOG_LEVEL` |
| Base et stockage | `POSTGRES_*`, `STORAGE_*`, `UPLOAD_MAX_MB`, `EXPORT_MAX_MB`, `DOCUMENT_MAX_MB` |
| Valeurs de vente | `CURRENCY`, `TAX_RATE_BPS`, `DELIVERY_FEE`, `PICKUP_ADDRESS`, `CONTACT_PHONE`, `OPENING_HOURS` |
| Connexion et messages | `NEXTAUTH_SECRET`, `GOOGLE_CLIENT_*`, `FACEBOOK_CLIENT_*`, `SMTP_*`, `EMAIL_FROM`, `MESSAGING_PROVIDER` |
| Paiement | `NOTCHPAY_*`, `STRIPE_*` |
| Sauvegardes | `BACKUP_HOUR`, `BACKUP_KEEP_DAYS` |

Les boutons Google et Facebook n’apparaissent que si leurs clés sont renseignées.

## Accès au back-office

1. Copier `config/equipe.example.json` en `config/equipe.json` (ignoré par git) et y inscrire l’équipe avec `ADMIN`, `OPERATOR`, `DESIGNER`, `CASHIER` ou `CATALOG_MANAGER`.
2. Lancer `docker compose run --rm migrate npm run staff -- --fichier`.
3. Chaque nouveau membre reçoit une invitation par e-mail pour choisir son mot de passe.

| Rôle | Périmètre |
|---|---|
| Opérateur | Tableau de bord ; commandes : fichiers, production et encaissements |
| Graphiste | Commandes : fichiers et production, sans encaisser |
| Caissier | Commandes : encaissements et chiffre d’affaires, sans changer la production |
| Gestionnaire du catalogue | Articles, prix et promotions, sans les commandes |
| Administrateur | Tout l’atelier, équipe et journal compris |

Téléphone perdu sans code de secours : `docker compose run --rm migrate npm run staff -- --sans-2fa adresse@exemple.com`.

## Développer

| Commande | Rôle |
|---|---|
| `npm run lint` · `npm run typecheck` · `npm test` | Contrôles statiques et tests unitaires (depuis la racine du dépôt) |
| `npm run e2e` | Parcours Playwright sur la pile démarrée |
| `npm run db:migrate` | Créer une migration après un changement de schéma (développement) |
| `npm run db:deploy` · `npm run db:generate` | Appliquer les migrations · régénérer le client Prisma |
| `docker compose exec back-office npm run db:demo` | Commandes fictives pour le tableau de bord |

Conventions :

- Une règle métier va dans `packages/backend`, avec son test unitaire ; les applications l’affichent et l’appellent.
- Les textes de la vitrine ont leur version française pour clé ; une traduction manquante est une erreur de type, une traduction inutilisée fait échouer les tests.
- Les formulaires du back-office renvoient un état typé ; une action qui fait disparaître sa propre ligne redirige avec un code court affiché en bandeau.
- Changement de schéma : écrire la migration, puis vérifier l’absence d’écart avec `npx prisma migrate diff --from-config-datasource --to-schema prisma/schema.prisma --script` (migration vide attendue).
- Détails : [guide de développement](docs/DEVELOPPEMENT.md).

## Tests et CI

| Niveau | Outil | Couvre |
|---|---|---|
| Unitaire | Vitest — 26 fichiers, 421 tests | Prix, promotions, livraison, grand livre, droits, mots de passe, import CSV, règles du catalogue, traductions |
| Bout en bout | Playwright — 23 scénarios | Vrais parcours : inscription, personnalisation, commande multi-ateliers, traitement des commandes, reversements, litiges, relecture du catalogue, rôles, vitesse de la vitrine |
| CI | GitHub Actions (`ci.yml`) | `check` (lint, types, unitaires), `production-images` (construit et démarre les images de production), `e2e` (pile complète) |

Lancer les tests de bout en bout avec un seul worker (`npx playwright test --workers=1`) : ils partagent une même base.

## Exploitation

| Tâche | Commande |
|---|---|
| Sauvegarder maintenant | `docker compose run --rm --no-deps backup maintenant` |
| Restaurer (écrase tout, demande confirmation) | `./scripts/backup/restore.sh backups/<date>` |
| Santé | `GET /api/health` sur chaque application (vérifie la base ; sert au contrôle de santé des conteneurs) |
| Journaux | `docker compose logs -f vitrine back-office` (structurés, champs sensibles masqués) |

Le service `backup` sauvegarde chaque jour la base et les fichiers dans `./backups/<date>/` avec leurs empreintes SHA-256 et garde 14 jours — copier ce dossier hors du serveur. Les tâches planifiées tournent dans le back-office : mises en vente programmées et fins de pause chaque minute, échéances des pièces fiscales des ateliers toutes les six heures.

## État et feuille de route

| Domaine | État |
|---|---|
| Vitrine, éditeur, panier, compte client | Livré |
| Back-office, CMS, équipe, journal | Livré |
| Place de marché : ateliers, commandes scindées, grand livre, reversements, litiges, statistiques | Livré (reversements envoyés à la main à partir d’un lot CSV) |
| Outils du catalogue : prix en masse avec suppléments d’options, programmation, historique, relecture, médiathèque | Livré |
| Paiement en ligne — Mobile Money Notch Pay (lot 6) | En attente des clés marchand ; d’ici là chaque atelier enregistre les paiements en espèces ou hors site |
| Production (lot 8) : proxy, HTTPS, en-têtes, limitation du débit, déploiement par la CI et retour arrière | À faire |
| Médiathèque : recadrage manuel, images des pages | À faire |

Plan complet et journal des décisions : [`docs/PLAN.md`](docs/PLAN.md).

## Dépannage

| Symptôme | Cause et solution |
|---|---|
| Pages lentes ou délais dépassés en e2e, en développement | Les applications tournent en mode développement dans la VM Docker ; si la VM manque de mémoire (regarder le swap), lui en donner davantage dans WSL/Docker. Le pool de connexions tolère déjà les courts blocages. |
| `Cannot read properties of undefined (reading 'config')` dans Vitest | Cache de modules sur disque de Vitest, désactivé dans `vitest.config.ts` — récupérer la dernière version |
| Un port est déjà pris | Changer le `*_PORT` correspondant dans `.env` ; aucun service n’utilise son port par défaut |
| Aucun e-mail n’arrive | En développement, tous les messages arrivent dans Mailpit (http://localhost:4314) |

## Organisation du code

| Dossier | Contenu |
|---|---|
| `apps/vitrine` | Vitrine publique |
| `apps/back-office` | Administration des ateliers et de la plateforme |
| `packages/backend` | Schéma et migrations Prisma, règles métier, authentification, e-mails, fichiers, PDF d’impression |
| `packages/ui` | Thème et composants communs |
| `e2e` | Parcours Playwright |
| `scripts/backup` | Sauvegarde et restauration |
| `docs` | [Plan](docs/PLAN.md), [guide de développement](docs/DEVELOPPEMENT.md), [consignes photo](docs/PHOTOS.md) |

---

<sub>Documentation publiée pour consultation ; le code source est privé. © Ultranet Print SUARL — tous droits réservés.</sub>
