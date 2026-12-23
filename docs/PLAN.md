# Plan de réalisation : vitrine d'imprimerie en ligne

Version 1, 19/12/2026. Ce plan découpe le cahier des charges en tâches et remplace le déploiement Vercel par Docker.

**Avancement :** lots 1 à 5 faits, prototype 0.2 fait, tableau de bord (7.4) commencé. La CI est bloquée par la facturation du compte GitHub ; la connexion Google n'a pas encore été essayée.

Complexité : **S** simple, **M** moyenne, **L** élevée ou incertaine.

## 1. Choix techniques

| Sujet | Choix | Raison |
|---|---|---|
| Framework | Next.js 16.5.x, React 19, TypeScript strict, Tailwind | Version stable actuelle |
| ORM | Prisma **7.10.1**, version figée | Sur npm, `latest` pointe vers une 8.0.0-rc : un `npm install prisma` installerait une version candidate |
| Auth | NextAuth **4.24.x** | Version stable, compatible Next 16. La v5 est encore en bêta |
| Éditeur | `@snowcone-app/canvas` **0.49.0**, version figée | MIT et conforme au besoin, mais en 0.x et très changeant : isolé derrière un composant `DesignEditor` |
| Fichiers | Stockage S3 auto-hébergé (SeaweedFS) via le SDK S3 | Remplace UploadThing. Un S3 managé reste possible par simple configuration |
| Tâches de fond | pg-boss, sur PostgreSQL | E-mails et fichiers d'impression avec reprise sur erreur, sans ajouter Redis |
| Paiement | Mobile Money via **Notch Pay** (MTN MoMo, Orange Money), Stripe en option | Le Cameroun est absent de la liste des pays Stripe (stripe.com/global, vérifiée le 19/12/2026) |
| E-mails | SMTP : Resend en production, Mailpit en local | Le fournisseur d'e-mails de NextAuth impose une version vulnérable de `nodemailer` ; l'envoi est donc géré dans `packages/backend` |
| Back-office | Développé dans l'application | `@vijay_j/next-admin` exige Prisma 5, donc incompatible. `aegis-guard` (0.3.0) n'apporte rien d'utile pour trois rôles |
| Tests | Vitest, Playwright | |

## 2. Architecture Docker

```
Internet ──► caddy (HTTPS, ports publics)
               ├─ www.domaine    ──► vitrine      (VITRINE_PORT)
               └─ admin.domaine  ──► back-office  (BACKOFFICE_PORT)

             vitrine, back-office, worker ──► db (PostgreSQL)
             vitrine, back-office, worker ──► storage
```

| Service | Rôle | Dev | Prod |
|---|---|:-:|:-:|
| `caddy` | Reverse proxy, HTTPS | | ✔ |
| `vitrine` | Site public, Next.js | ✔ | ✔ |
| `back-office` | Administration, Next.js ; accès limitable par adresse IP | ✔ | ✔ |
| `worker` | E-mails, nettoyage des fichiers inutilisés (ajouté au lot 6) | ✔ | ✔ |
| `migrate` | `prisma migrate deploy`, s'exécute puis s'arrête | ✔ | ✔ |
| `db` | PostgreSQL, volume persistant | ✔ | ✔ |
| `storage` | Stockage S3, volume persistant | ✔ | ✔ |
| `backup` | Sauvegarde planifiée de la base et des fichiers, copiée hors du serveur | | ✔ |
| `mailpit` | Boîte e-mail de test | ✔ | |
| `stripe-cli` | Relais des webhooks Stripe en local, si Stripe est activé (lot 6) | ✔ | |

Fichiers : `Dockerfile` multi-étapes, `compose.yml` (commun), `compose.override.yml` (développement, chargé automatiquement), `compose.prod.yml`, `.dockerignore`, `.env.example`.

Règles :

- Aucun service n'utilise son port par défaut, ni dans Docker ni sur la machine.
- Toute la configuration est dans un seul fichier `.env` à la racine ; `.env.example` sert de modèle.
- Exception à confirmer au lot 8 : le site public doit répondre sur 80 et 443, sinon les visiteurs devraient taper un port dans l'adresse.
- Seul `caddy` expose des ports en production ; `db` n'est jamais accessible depuis Internet.
- Les conteneurs d'application s'exécutent sans droits root, et chaque image ne contient que son application.
- Les applications ne démarrent qu'après une base saine et une migration réussie (`healthcheck`, `service_completed_successfully`).
- Aucun secret dans l'image : ils sont injectés à l'exécution. Les variables `NEXT_PUBLIC_*` sont figées au build et ne contiennent donc jamais de secret.
- Les images sont étiquetées par commit, ce qui permet de revenir à la version précédente. Les migrations doivent rester compatibles avec elle.

### Organisation du code

| Composant | Dossier | Rôle |
|---|---|---|
| Vitrine | `apps/vitrine` | Site public |
| Back-office | `apps/back-office` | Administration |
| Backend | `packages/backend` | Base, prix, droits, authentification, e-mails |
| Interface commune | `packages/ui` | Thème, logo, formulaire de connexion |

Le backend est un module partagé et non un troisième serveur : les règles métier sont écrites une seule fois, sans API interne à sécuriser. Les tâches du lot 7.1 vont dans la vitrine, celles de 7.2 à 7.4 dans le back-office.

Accès : adresse e-mail et mot de passe, sur la vitrine comme au back-office (Google et Facebook en plus sur la vitrine). Mots de passe en empreinte scrypt, 10 caractères au moins ; cinq échecs en 15 minutes bloquent l'adresse 15 minutes. Mot de passe oublié : lien par e-mail, valable 30 minutes, à usage unique, qui ferme les autres sessions. Inscription d'un client : le compte n'est créé qu'à la confirmation de l'adresse (lien de 24 heures). Membre de l'équipe : invitation de 48 heures pour choisir son mot de passe. Les liens ne sont gardés qu'en empreinte. Sessions en base, de 30 jours pour les clients et 8 heures pour l'équipe. L'opérateur traite les commandes ; l'administrateur voit aussi les revenus et gère l'équipe.

## 3. Découpage par tâche

### Lot 0 : lever les risques

| # | Tâche | Dépend de | Taille | Terminé quand |
|---|---|---|:-:|---|
| 0.1 | Valider les décisions de la section 5 | | S | Les réponses sont consignées ici |
| 0.2 | Prototype Snowcone : recto/verso, sauvegarde et rechargement, export A5, A3 et affiche, mobile, appels réseau externes | | L | On connaît la taille maximale exportable sur ordinateur et mobile, et on sait si l'éditeur marche sans les serveurs Snowcone |

### Lot 1 : socle et Docker

| # | Tâche | Dépend de | Taille | Terminé quand |
|---|---|---|:-:|---|
| 1.1 | Dépôt Git, Next.js, TypeScript, Tailwind, lint, tests | | S | Lint, types et tests passent |
| 1.2 | `Dockerfile` et environnement Compose de développement | 1.1 | M | `docker compose up` lance tout sur un poste vierge |
| 1.3 | Schéma Prisma, première migration, données de démonstration | 1.2, 0.1 | M | La base se recrée de zéro en une commande |
| 1.4 | Validation des variables d'environnement, `/api/health`, logs sans données sensibles | 1.2 | S | Une variable manquante bloque le démarrage avec un message clair |
| 1.5 | CI : lint, types, tests, build de l'image | 1.2 | S | Une erreur bloque la fusion |

### Lot 2 : authentification

| # | Tâche | Dépend de | Taille | Terminé quand |
|---|---|---|:-:|---|
| 2.1 | Connexion par e-mail et OAuth | 1.3 | M | Les deux parcours fonctionnent en local |
| 2.2 | Rôles CLIENT, OPERATOR, ADMIN, contrôlés côté serveur | 2.1 | M | Un test vérifie que chaque route et action admin refuse un CLIENT |
| 2.3 | Création du premier administrateur en ligne de commande | 2.2 | S | Aucun compte par défaut en production |

### Lot 3 : catalogue et prix

| # | Tâche | Dépend de | Taille | Terminé quand |
|---|---|---|:-:|---|
| 3.1 | Moteur de prix : fonction pure, montants entiers, paliers de quantité | 1.3 | M | Tests unitaires complets, arrondis compris |
| 3.2 | Catalogue par catégorie et page produit | 1.3 | M | Utilisable sur mobile, pages référençables |
| 3.3 | Simulateur utilisant le moteur 3.1 | 3.1, 3.2 | M | Mise à jour en moins de 100 ms, même résultat côté serveur |

### Lot 4 : fichiers et personnalisation

| # | Tâche | Dépend de | Taille | Terminé quand |
|---|---|---|:-:|---|
| 4.1 | Envoi de fichiers, accès privés | 2.1 | M | Un client ne peut pas lire les fichiers d'un autre |
| 4.2 | Contrôle serveur : type réel, taille, dimensions ; AI, EPS et SVG jamais affichés dans le navigateur | 4.1 | M | Un fichier renommé est refusé |
| 4.3 | Composant `DesignEditor`, chargé côté client uniquement | 0.2, 3.2 | L | Texte, image, recto/verso et badge rond fonctionnent |
| 4.4 | Sauvegarde du `designState` avec version du format, puis rechargement | 4.3 | M | Un design rouvert est identique et modifiable |
| 4.5 | Export d'impression et aperçu sur l'article | 4.1, 4.4 | L | La résolution requise est atteinte pour chaque format vendu |
| 4.6 | Alertes : image trop peu définie, contenu hors zone de sécurité | 4.3 | M | Le client est prévenu avant l'ajout au panier |

Choix faits pendant ce lot :

- **Fichiers :** ils passent par la vitrine, qui vérifie leur propriétaire à chaque lecture. Le stockage n'est donc jamais exposé sur Internet, et les URL signées ne sont plus utiles.
- **Formats acceptés :** PNG, JPEG et WebP, 25 Mo au plus. Les PDF, AI et EPS fournis par le client arrivent en 5.4.
- **Fichier d'impression :** le navigateur exporte les faces à 300 dpi ; le serveur contrôle leurs dimensions et crée le PDF pendant la validation. Toute modification ultérieure annule la validation.
- **Édition sans compte :** un visiteur crée son design librement ; la connexion n'est demandée qu'en validant. D'ici là, le brouillon et ses images restent dans son navigateur (7 jours) et rien n'arrive sur le serveur. Le lien d'activation d'un nouveau compte doit donc être ouvert dans le même navigateur. Sur un appareil partagé, un brouillon trouvé n'est jamais affiché sans demander.
- **Polices :** sept familles libres, hébergées par la vitrine. Elles couvrent le français et l'anglais, mais pas toutes les lettres des langues camerounaises (ɛ, ɔ, ŋ).
- **À faire plus tard :** supprimer du stockage les images envoyées puis inutilisées (avec le worker), et essayer l'éditeur sur un vrai téléphone, Safari et Firefox (8.5).

### Lot 5 : panier et commande

| # | Tâche | Dépend de | Taille | Terminé quand |
|---|---|---|:-:|---|
| 5.1 | Panier local, fusionné en base à la connexion | 3.3, 4.4 | M | Rien n'est perdu à la connexion |
| 5.2 | Adresses, livraison, taxes | 0.1, 5.1 | M | Le total détaillé est correct |
| 5.3 | Création de commande avec recalcul serveur et copie figée des prix | 5.2 | M | Un prix falsifié est sans effet ; un changement de tarif ne modifie pas les commandes passées |
| 5.4 | Fichiers complémentaires (PDF, AI, EPS, images) | 4.2, 5.3 | S | Fichiers rattachés à la bonne ligne |

Choix faits pendant ce lot :

- **Panier d'un visiteur :** gardé dans un cookie (12 articles au plus), puis ajouté au compte à la connexion, sans doublon.
- **Ce qui est imprimé :** chaque article a besoin d'un design validé ou d'au moins un fichier joint (PDF, AI, EPS, PNG, JPEG, WebP). Le type est vérifié sur le contenu ; ces fichiers se téléchargent mais ne s'affichent jamais dans le navigateur.
- **Commande figée :** prix, options, design et fichiers sont copiés. Le total vu par le client sert seulement à refuser une commande dont le prix a changé.
- **TVA :** calculée sur les articles et la livraison réunis. Frais de livraison fixes, réglés par `DELIVERY_FEE` (2 000 FCFA, provisoire).
- **En attente du lot 6 :** une commande reste « à payer », sans e-mail de confirmation ni annulation par le client.

- **Catalogue :** 22 articles et prix publiés par Ultranet Print, plus 4 livres à prix provisoires. Les droits sur les photos restent à vérifier avant la mise en ligne, voir [PHOTOS.md](PHOTOS.md).
- **Grands formats :** au-delà de l'A2 (roll-up, banderole, oriflamme, vinyle), le client joint son fichier ; l'éditeur n'est pas proposé.

- **Dimensions :** A4, A5, A6 (ISO 216), badge au format carte ID-1 (ISO 7810), vêtements du S au XXL. Roll-up, oriflammes, banderoles et objets n'ont pas de norme : tailles courantes du métier.

### Lot 5 bis : langues (fait)

- Vitrine, e-mail de connexion et messages d'erreur en français, anglais et allemand. Le drapeau change la langue sans quitter la page.
- Une commande garde le nom français des articles pour l'atelier, et ses traductions pour le client.
- **Reste à faire :** relecture des traductions par des personnes de langue maternelle. Les traductions d'articles, de catégories et d'options se saisissent dans le back-office.

### Lot 5 ter : navigation (fait)

- Barre fixe, sous-catégories en photo sans prix, recherche, aperçu du panier, menu du compte, bandeau d'informations.
- Les sous-catégories sont en base (`Subcategory`) et se gèrent dans le back-office, page Catalogue.

**Modèles dans l'éditeur (ajout) :**
- 34 modèles originaux, faits de textes et de formes : affiches, cartes, dépliants, faire-part, textile, tasses, stylos, macarons, porte-clés, badges, agendas. Pas de photo, donc aucun droit à acquérir.
- Positions en fractions de la feuille : un modèle s'adapte au format choisi. Les textes rétrécissent pour tenir dans la zone de sécurité, dans les trois langues (contrôlé par `tests/templates.test.ts`).
- Proposés d'office sur une feuille vide. Choisir un modèle remplace toutes les faces en une seule action, que « Annuler » défait.
- Définis dans `packages/backend/src/shared/templates.ts`. Le back-office choisit, article par article, ceux qui sont proposés (`Product.hiddenTemplates`).

**Livres (ajout) :**
- Quatre articles : broché, relié, brochure agrafée, spirale. Neuf formats, du A6 au A4, portrait, paysage et carré.
- Le prix dépend du nombre de pages : modificateur `PER_PAGE`, et `pagesMin`, `pagesMax`, `pagesStep` sur l'article. Les pages suivent dans le panier et la commande figée.
- Pas d'éditeur pour un livre : le client joint le PDF de l'intérieur et celui de la couverture.
- **Prix provisoires, à confirmer avant la mise en ligne :** Ultranet Print n'en publie pas. Ils se modifient dans `packages/backend/prisma/demo-catalog.ts`, fonction `book`, avant le premier chargement.
- **À fournir :** `CONTACT_PHONE` et `OPENING_HOURS` dans `.env`, pour les afficher dans le bandeau.

### Lot 6 : paiement

| # | Tâche | Dépend de | Taille | Terminé quand |
|---|---|---|:-:|---|
| 6.0 | Ouvrir le compte marchand Notch Pay ; vérifier frais, plafonds et signature des webhooks en mode test | | S | Un paiement test MTN et un Orange aboutissent |
| 6.1 | Interface commune aux prestataires, puis paiement Mobile Money | 5.3, 6.0 | L | Le montant vient uniquement de la base ; le client choisit MTN ou Orange |
| 6.2 | Webhook : signature, rejet en 400, montant et devise contrôlés, événement enregistré et commande mise à jour dans la même transaction | 6.1 | L | Tests : signature fausse, événement en double, montant différent |
| 6.2b | Carte bancaire via Stripe Checkout, 3DS selon le risque (option, voir D6) | 6.2 | M | Activable par `STRIPE_ENABLED` |
| 6.3 | Paiement non validé sur le téléphone, expiration, échecs, remboursements | 6.2 | M | Aucune commande ne reste bloquée |
| 6.4 | E-mails transactionnels via le worker | 6.2 | S | Une panne de Resend ne perd aucun e-mail |

### Lot 7 : espace client et back-office

| # | Tâche | Dépend de | Taille | Terminé quand |
|---|---|---|:-:|---|
| 7.1 | Historique, suivi, réutilisation d'un design | 5.3 | M | Un client ne voit que ses commandes |
| 7.2 | Produits, catégories, options, tarifs | 2.2, 3.1 | L | L'imprimeur crée un article sans développeur |
| 7.3 | Commandes : filtres, statuts, fichiers d'impression | 6.2, 4.5 | M | Seules les transitions de statut autorisées passent ; elles sont tracées |
| 7.4 | Clients et tableau de bord | 7.3 | M | Le revenu ne compte que les commandes payées |

**Fait (7.2 à 7.4, plus l'administration de la vitrine) :**
- **Commandes :** vues de travail (à traiter, en production, à remettre, à payer, terminées), recherche par numéro, nom, téléphone ou e-mail. Fiche avec aperçus, fichiers à télécharger, historique. Seules les étapes permises sont proposées (`nextSteps`) ; la production attend le paiement ; un collègue qui a changé l'étape entre-temps bloque l'action. Le client reçoit un e-mail dans sa langue quand sa commande est prête, expédiée ou annulée.
- **Encaissement au comptoir :** espèces ou Mobile Money hors site (référence obligatoire et unique), tracé avec la personne qui a encaissé. Remboursement consigné par un administrateur. Note interne par commande.
- **Catalogue :** catégories et types (sous-menus) avec traductions ; création d'un article hors ligne, puis photo, options et suppléments (FCFA, %, par page pour un livre), remises par quantité, modèles proposés, mise en vente.
- **Vitrine :** nom, logo, téléphone, WhatsApp, e-mail, horaires, adresse de retrait, prix de livraison, annonce avec lien, textes de l'accueil, du bandeau et du pied de page dans les trois langues ; pages d'information (livraison, conditions…) liées en pied de page. Ce qui reste vide garde la valeur du `.env`.
- **Clients et paiements :** liste et fiche client (commandes, montant dépensé, coordonnées) ; journal des paiements.
- **Droits :** l'opérateur traite les commandes et encaisse ; catalogue, clients, paiements, vitrine et équipe sont réservés à l'administrateur. Les fichiers des commandes passent par `staffRoute`.
- **Reste :** paiement en ligne (lot 6), qui enregistrera ses paiements dans le même journal.

### Lot 7 bis : paramétrage complet (P1, fait)

- **Navigation du back-office :** barre latérale foncée par rubriques (Activité, Boutique, Administration), badge des commandes à traiter, barre du haut avec recherche de commande, lien vers la vitrine et menu du compte ; tiroir sur téléphone.
- **Vitrine en onglets :** Boutique, Livraison (zones avec tarif et délai, tarif unique, livraison offerte dès un montant), Entreprise et TVA (raison sociale, NIU, RCCM, capital, siège, taux de TVA, réseaux sociaux), E-mails (six e-mails clients modifiables par langue, avec variables et envoi d'essai ; boîte de l'atelier). Chaque onglet n'enregistre que sa partie.
- **Article :** quantité maximale, pas de commande, délai de fabrication (« prêt au plus tôt le… »), galerie de 8 photos, prix barré daté (badge « −X % » sur le catalogue et la fiche).
- **Promotions :** codes en % ou en FCFA, dates, minimum d'achat, utilisations totales et par client, catégories visées ; verrou à la commande (pas de dernière utilisation prise deux fois) ; utilisations, remises et chiffre d'affaires par code. La remise se déduit avant la TVA.
- **Notifications :** e-mail au client à la commande, au paiement, en production, prête, expédiée, annulée ; alertes de l'équipe (nouvelle commande, paiement, annulation) choisies par chaque membre.
- **Profils :** client (nom, téléphone, langue des e-mails, adresses, appareils connectés) ; équipe (coordonnées, alertes, sessions).
- **Journal des modifications :** catalogue, promotions, réglages, pages, commandes, paiements, rôles, avec l'avant/après.
- **Mentions légales :** page générée depuis l'identité légale tant qu'aucune page « mentions-legales » n'est publiée ; identité en pied de page.
- **Sauvegardes (8.3 avancé) :** service `backup` quotidien (base + fichiers, 14 jours) ; restauration testée dans une base d'essai.

### Lot 7 ter : atelier et sécurité (P2, en cours)

- **Calage et express :** frais de calage fixes par ligne ; production express en option (supplément en %, délai propre et date « prêt au plus tôt » plus proche) ; montants figés sur la commande, badge EXPRESS dans l'atelier.
- **Factures PDF :** numéro continu (séquence dédiée) attribué au paiement, y compris aux commandes déjà payées ; identité légale, TVA, remise, calage et express ; téléchargement côté client et côté atelier, dans la langue de la commande.
- **Rôles fins :** graphiste (fichiers et production), caissier (encaissements et chiffre d'affaires), gestionnaire du catalogue (articles et promotions) ; production et encaissement deviennent des droits séparés.
- **Double authentification :** TOTP (RFC 6238) avec QR code, secret chiffré (AES-256-GCM, clé dérivée de NEXTAUTH_SECRET), code rejoué refusé, dix codes de secours à usage unique ; obligatoire pour les administrateurs ; exigée aussi après un lien de réinitialisation ; remise à zéro en ligne de commande.
- **Accueil composé :** onglet Vitrine › Accueil : ordre, visibilité, diapositives de catégorie et libres (photo, textes en trois langues, lien), durée de défilement, retour à la composition automatique. Le nombre d'articles n'est plus affiché sur les diapositives.
- **Suppression du compte (21/12/2026) :** le client « supprime » son compte depuis son profil, mais rien n'est effacé : le compte est désactivé (sessions fermées, connexion refusée avec un message qui explique comment revenir), ses ateliers actifs sont suspendus. Se réinscrire avec la même adresse (lien de confirmation, nouveau mot de passe ou Google) le réactive avec ses commandes, designs et adresses ; l'atelier rouvre si son dossier légal est toujours complet. Le back-office signale ces comptes.
- **Inscription Google ou Facebook (21/12/2026) :** sur la vitrine, les boutons Google et Facebook passent en tête de l'inscription et de la connexion ; ils n'apparaissent que si les clés sont dans `.env`. Google n'est accepté qu'avec une adresse vérifiée et se rattache au compte existant de même adresse ; Facebook doit transmettre une adresse et ne se rattache jamais seul à un compte existant (message clair qui invite à se connecter autrement). Une connexion sociale réactive un compte désactivé. Adresses de retour : `<VITRINE_URL>/api/auth/callback/google` et `/facebook`.
- **À faire :** SMS et WhatsApp (choix du fournisseur).

### Lot 7 quater : back-office, suite (P4, retenu le 21/12/2026)

- **Catalogue et vitrine :** dupliquer un article, prix en masse par catégorie (avec aperçu), modèles de l'éditeur gérés au back-office, avis clients modérés.
- **Équipe et sécurité :** affectation des commandes (« à moi », filtre « mes commandes », commentaires datés), journal des connexions avec déconnexion à distance d'un membre.

### Lot 9 : place de marché multi-ateliers (décidé le 21/12/2026)

Chaque atelier ou imprimerie ouvre sa boutique sur la plateforme et y vend ses articles ; la vitrine les présente tous. Décisions : **la plateforme encaisse** et reverse chaque atelier, **commission par vente** (réglable par atelier), **un seul panier, commande scindée par atelier**, **inscription puis validation** par la plateforme (NIU, RCCM, photos). Ultranet Print devient le premier atelier et l'opérateur.

| Étape | Contenu |
|---|---|
| M1 Fondations | **Livré le 21/12/2026** (sauf zones de livraison et réglages par atelier, prévus avec M4). Modèle `Workshop` (statut, identité légale, ville, commission, compte de reversement) ; membres d'atelier avec leurs rôles (propriétaire, administrateur, opérateur, graphiste, caissier, catalogue) ; rôle plateforme à part ; articles, commandes, promotions, zones de livraison et réglages rattachés à un atelier ; migration : tout l'existant passe à Ultranet Print. Back-office cloisonné par atelier, sélecteur d'atelier. |
| M2 Vitrine | **Livré le 21/12/2026** (notes livrées avec M6) : page « Nos imprimeries » filtrable par ville, page de chaque imprimerie (couverture, logo, présentation, spécialités, coordonnées, articles), « Imprimé par » avec lien sur chaque article, filtre et tri par imprimerie dans les catégories, logo et couverture gérés au back-office, plan du site. Prévu à l'origine : Page « Ateliers » (ville, spécialités, note), page de chaque atelier (couverture, logo, présentation, articles), « vendu par » sur chaque article, filtres par atelier et par ville. |
| M3 Inscription | **Livré le 21/12/2026** : page « Ouvrir mon atelier » sur la vitrine (compte client requis, dossier complet exigé, une seule demande en attente), propriétaire créé d'office, e-mails à l'équipe et au demandeur ; « Mon atelier » au back-office (fiche, pièces, renvoi d'une pièce refusée, logo et couverture, commission en lecture seule) ; tâche planifiée toutes les 6 heures : rappel un mois avant l'échéance d'une pièce fiscale, suspension motivée à l'expiration. Prévu à l'origine : Parcours d'inscription d'un atelier (coordonnées, documents, compte de reversement), file de validation au back-office plateforme, refus motivé, suspension. |
| M4 Commande scindée | **Livré le 21/12/2026** : panier et caisse groupés par imprimerie, un seul passage en caisse, un achat (`Checkout`) et une commande par imprimerie avec sa livraison (zones, tarif, franco, retrait réglés dans « Mon atelier », à défaut le tarif unique de la plateforme), sa remise (le code promo ne vaut que chez son atelier), sa TVA, sa commission figée à la commande et sa facture numérotée par l'atelier, à son identité légale ; alertes envoyées à l'atelier. Le paiement unique en ligne viendra avec Notch Pay (lot 6) : d'ici là, chaque atelier encaisse sa commande. Prévu à l'origine : Panier groupé par atelier, livraison et délai par atelier, un paiement unique, une sous-commande par atelier avec son suivi, sa facture (identité et numérotation de l'atelier) et sa commission figée. |
| M5 Reversements | **Livré le 25/12/2026, sans Notch Pay** : grand livre par atelier en écritures non modifiables (déclencheur en base) — vente TTC, commission figée, remboursement, commission rendue, reversement, retour d'un reversement échoué, correction motivée —, reprise des ventes déjà encaissées ; vente reversable 7 jours après la livraison, minimum 5 000 F, solde négatif retenu sur les ventes suivantes ; lots préparés par la plateforme (verrou par atelier, l'écriture de reversement part dès la préparation), fichier CSV du lot, référence ou motif d'échec saisis à la main, e-mail à l'atelier ; page « Reversements » de l'atelier (soldes, reversements, grand livre, relevé PDF du mois) ; page plateforme « Versements aux ateliers » et rapprochement mensuel (encaissé contre grand livre, commandes payées sans écriture, annulées encore payées) ; compte de reversement changé depuis moins de 7 jours signalé et décoché. Reste avec le lot 6 : envoi automatique par l'API de transfert Notch Pay et rapprochement avec ses relevés. Prévu à l'origine : grand livre par atelier (ventes, commission, remboursements), relevés périodiques PDF, lots de reversement Mobile Money ou virement, rapprochement. Dépend du lot 6 (Notch Pay). |
| M6 Confiance | **Livré le 25/12/2026** : délai de fabrication figé à la commande (express compris), date promise fixée à l'encaissement en jours ouvrés (lundi au samedi, heure de Douala), date de mise à disposition ; litiges (un par commande, commande payée, jusqu'à 14 jours après la livraison) avec fil client · atelier · plateforme, alerte « Litige » au choix des membres, e-mail au client dans sa langue à chaque réponse ; décision de la plateforme (remboursement consigné au grand livre, accord à l'amiable, rejet) ; un litige ouvert retient la vente au grand livre ; note des ateliers tirée des avis publiés sur leurs articles (pas de second système d'avis), délais tenus et litiges sur 180 jours, score (note bayésienne 60 %, délais 40 %, litiges perdus déduits), badge « Recommandée » (3 avis, 3 commandes, note 4,2, 85 % de délais tenus, au plus 5 % de litiges perdus) et classement sur « Nos imprimeries » ; carte « Confiance » au back-office (« Mon atelier » et fiche plateforme). Prévu à l'origine : avis et notes par atelier, litiges, délais tenus, mise en avant des meilleurs ateliers. |
| M7 Statistiques | **Livré le 21/12/2026** (ajouté à la demande) : page « Statistiques » de l'atelier (permission chiffre d'affaires) sur 30 jours, 3 mois ou 12 mois, comparés à la période précédente — revenu TTC, net après commission, commandes payées, panier moyen, courbe par jour, semaine ou mois, ventes HT par catégorie, clients fidèles (déjà venus avant la période), livraison ou retrait, délais tenus, fabrication moyenne, retards en cours, note sur 180 jours, remboursements et litiges ; tableau par article : vues de la fiche, commandes, quantités, ventes HT, conversion (signalée sous 30 vues), export CSV. Vues comptées par un compteur anonyme par article et par jour (`ProductView`), une fois par onglet, jamais pour un navigateur piloté. Vue « Place de marché » pour la plateforme : volume, commission et taux moyen, ateliers actifs, nouveaux, en attente, litiges en cours, volume par ville, tableau comparatif des ateliers (export CSV) ouvrant les statistiques de chacun. |

**Gestion des ateliers au back-office (demandée le 21/12/2026, livrée avec M1 et M3).** Espace « Ateliers » réservé à la plateforme : liste filtrable par statut (en attente, actif, suspendu, refusé) et par ville, recherche ; création d'un atelier par la plateforme ; fiche complète (raison sociale, NIU, RCCM, adresse, contacts, logo, couverture, présentation, spécialités, horaires) ; commission propre à l'atelier ; compte de reversement (Mobile Money ou virement) ; pièces justificatives ; membres, invitations par e-mail et transfert de propriété ; articles, commandes et chiffre d'affaires de l'atelier ; validation, refus motivé, suspension et réactivation, chaque décision tracée au journal et notifiée par e-mail. **Dossier légal (demandé le 21/12/2026, livré) :** pièces obligatoires à la création — RCCM, carte de contribuable (NIU), attestation de conformité fiscale, dernière quittance d'impôts, pièce d'identité du gérant ; plan de localisation facultatif —, privées, examinées une à une (validation avec date de fin de validité pour les pièces fiscales, refus motivé, historique des versions) ; un atelier ne devient actif qu'avec un dossier complet et valable. Rappel automatique avant l'échéance des pièces fiscales et suspension à l'expiration : livrés avec M3. **Vitrine (livré) :** « Imprimé par » sur chaque article, filtre par imprimerie et tri (nom, prix, imprimerie) dans les catégories. Côté atelier : page « Mon atelier » pour tenir sa fiche, et sélecteur d'atelier pour qui appartient à plusieurs.

**À vérifier avant M5, hors code :** encaisser pour le compte de tiers peut relever de la réglementation des services de paiement (CEMAC) ; faire valider le schéma (encaissement, commission, factures émises par chaque atelier, facture de commission de la plateforme à l'atelier) par un comptable ou un juriste, et demander à Notch Pay ce qu'il propose pour les places de marché.

### Lot 10 : back-office façon CMS (demandé le 21/12/2026)

Le back-office administre déjà réglages, accueil, pages simples et e-mails. Ce lot en fait un véritable outil de contenu.

| Étape | Contenu |
|---|---|
| C1 Médiathèque | Bibliothèque unique des images (envoi multiple, dossiers, texte alternatif obligatoire, recadrage, « utilisée dans… », remplacement sans casser les liens), utilisée partout : articles, accueil, pages, ateliers. |
| C2 Pages en blocs | Éditeur par blocs (titre, texte mis en forme, image, image et texte, galerie, appel à l'action, FAQ, sélection d'articles, témoignages), glisser-déposer, aperçu, brouillon et publication programmée, duplication, historique des versions avec restauration, référencement (titre, description, image de partage, noindex), suivi des traductions manquantes. |
| C3 Navigation | Menus principal et pied de page éditables (liens, ordre, sous-menus) en trois langues ; bandeau d'annonce daté ; redirections 301 lors d'un changement d'adresse. |
| C4 Actualités et FAQ | Articles d'actualité (catégories, auteur, mise en avant à l'accueil), FAQ ordonnée par thème. |
| C5 Formulaires | Formulaire de contact et de demande de devis, boîte de réception au back-office (statut, réponse, affectation). |
| C6 Tableau de bord éditorial | Brouillons, contenus programmés, à relire, derniers changements ; rôle « rédacteur » avec la seule permission contenu. |

**Ordre proposé :** fin du P2 → M1 avec la gestion des ateliers → C1 et C2 → M2 et M3 → C3 à C6 → M4 et la suite.

### Catalogue au back-office (demandé et livré le 21/12/2026)

- **Liste des articles :** recherche par nom ou référence, filtres (catégorie, statut, fiche à compléter, sans photo, traduction ou délai manquant), tri (nom, ventes et vues sur 30 jours, prix, complétude, date de création), le tout dans l'adresse. Catégories et types déplacés sur leur propre page, réservée à la plateforme.
- **Actions groupées :** mettre en vente (un article sans format actif est nommé et laissé hors ligne), mettre hors ligne, changer de catégorie, appliquer ou retirer une promotion ; chaque article modifié est inscrit au journal.
- **Fiche à compléter :** jauge sur 8 points (photo, galerie, description d'au moins 80 caractères, anglais, allemand, délai, question fréquente, format actif), dans la liste et sur chaque article avec des liens vers les rubriques.
- **Dupliquer :** copie hors ligne de la fiche, des traductions, options, remises, photos (partagées) et questions ; la promotion n'est pas reprise.
- **Prix en masse :** hausse ou baisse en pourcentage (catégorie ou tout l'atelier, arrondi au franc ou à 5, 10, 50, 100 F, frais de calage et suppléments des options au choix), ou fichier CSV exporté, modifié dans un tableur et renvoyé (prix de base, calage, remises « 500:5 | 1000:10 », puis une ligne par option à supplément en francs : négatif pour une option moins chère, « /page » pour un supplément par page ; les options en pourcentage suivent déjà le prix et restent hors du fichier). Toujours un aperçu ; à l'application, chaque article est revérifié (atelier, prix inchangés depuis l'aperçu), tout passe en une transaction et au journal.
- **Aperçu et publication programmée (livrés le 22/12/2026) :** un article hors ligne se voit sur la vitrine, tel qu'il paraîtra, par un lien signé valable 7 jours (`/apercu/<jeton>`, non indexé, sans compteur de vues) ; une date de mise en vente se programme (heure de l'atelier, d'une minute à un an), affichée dans la liste et sur la fiche. Une tâche interne du back-office, chaque minute, met en vente les articles arrivés à échéance ; un article sans format actif reste hors ligne et la programmation est annulée, inscrite au journal.
- **Simulateur et marge (livrés le 22/12/2026) :** coût de revient par exemplaire, coût fixe par ligne et surcoût par option (par page pour un supplément par page). Le simulateur reprend le moteur de prix de la vitrine (remises, promotion en cours, calage, express) et donne le prix client HT, le coût, la commission de la plateforme et la marge nette, avec un tableau par palier de quantité ; une vente à perte est annoncée en texte, pas seulement en couleur.
- **Historique et rétablissement (livrés le 22/12/2026) :** les 30 dernières modifications de l'article (qui, quand, avant → après, montants et dates lisibles). « Rétablir » remet les valeurs d'avant d'une entrée ; un champ changé depuis est laissé tel quel et nommé, les règles de la fiche sont revérifiées, le rétablissement est lui-même inscrit au journal. Statut, catégorie et pages ne se rétablissent pas d'ici.
- **Relecture par la plateforme (livrée le 22/12/2026) :** un atelier de la place de marché qui coche « En vente » sur un nouvel article (ou sur une copie) l'envoie en relecture ; il reste hors ligne, l'équipe est prévenue par e-mail. Page « Relecture des articles » (plateforme) : aperçu sur la vitrine, fiche à compléter, approbation (mise en vente) ou refus motivé, l'atelier prévenu par e-mail et le motif affiché sur sa fiche. Un article approuvé ne repasse pas en relecture à chaque retouche ; la programmation n'est possible qu'après approbation. Ateliers « de confiance » dispensés ; les 85 articles existants sont approuvés d'office.
- **Pause temporaire (livrée le 22/12/2026) :** papier épuisé, machine en maintenance, congés… L'article reste visible (fiche et grilles, badge « En pause »), avec la raison traduite et la date de reprise ; l'ajout au panier est refusé côté serveur, une ligne déjà au panier ne se commande plus. Reprise à la main ou automatique à la date prévue (tâche de chaque minute, inscrite au journal). Pause et reprise aussi en action groupée.
- **Médiathèque (livrée le 22/12/2026, étape C1 du lot 10 pour les images) :** toutes les images publiques de l'atelier (photos d'articles, logo, couverture ; accueil et site pour la plateforme), envoi multiple (12 à la fois), dossiers, texte alternatif (filtre « Sans texte »), « Utilisée dans… », remplacement partout d'un coup (articles, logo, couverture), suppression d'une image inutilisée seulement. Photo principale ou galerie choisie dans la médiathèque depuis la fiche ; les textes alternatifs servent sur la vitrine. Une photo remplacée reste dans la médiathèque au lieu d'être effacée.
- **Ordre par glisser-déposer (livré le 22/12/2026) :** ordre des articles de l'atelier (sa page et les catégories de la vitrine) et des catégories (plateforme) ; souris, doigt ou clavier (flèches sur la poignée), boutons monter et descendre, annonce de chaque déplacement aux lecteurs d'écran.
- **À suivre :** pour la médiathèque, recadrage manuel et images des pages.

### Lot 11 : vitrine, vitesse et conversion (livré le 21/12/2026)

- **Cache du contenu public :** catalogue, imprimeries, réglages, pages et avis gardés en mémoire par la vitrine. Une table `ContentVersion` est incrémentée par des déclencheurs PostgreSQL différés à chaque écriture sur ces tables, quelle qu'en soit l'origine (back-office, script, SQL). La vitrine recalcule dès qu'elle change, et au plus tard au bout de 60 s, pour suivre les promotions datées. Les valeurs partagées sont gelées.
- **Chargement :**
  - silhouettes animées (accueil, catégorie, article, imprimerie, compte) et barre de progression à chaque navigation ;
  - les contrôles (article inconnu → 404, connexion requise) sont faits dans un layout, avant la silhouette, pour garder de vrais codes HTTP ;
  - photos servies par l'optimiseur de Next à la largeur affichée (variantes 64 à 1600 px, chargement différé, priorité au haut de page) ;
  - police de secours calée sur Archivo (rien ne saute) ;
  - code de l'éditeur préchargé au survol de « Personnaliser » ;
  - diaporama et défilé des partenaires à l'arrêt hors de l'écran.
- **Achat :**
  - recherche élargie aux catégories et aux imprimeries ;
  - aperçu rapide depuis une carte ;
  - photo agrandie avec loupe ;
  - barre d'achat fixe sur téléphone (fiche et panier) ;
  - « Souvent commandés ensemble » (commandes des 12 derniers mois, complétées par la catégorie) ;
  - « Vus récemment » (sur l'appareil seulement) ;
  - bloc de réassurance ;
  - bouton WhatsApp flottant (numéro réglé au back-office) ;
  - grille par paquets de 12 avec « Charger plus », tri visible, filtres actifs retirables.
- **Avis clients :** seul un client dont la commande est livrée note l'article (1 à 5 étoiles et un commentaire). L'avis paraît après relecture par l'atelier (Boutique › Avis clients), avec une réponse publique facultative ; la vitrine ne montre que le prénom.
- **Questions fréquentes :** questions générales tirées de l'article (délai, fichier, livraison, HT) et questions propres à l'article, saisies en trois langues au back-office.
- **Référencement :** données structurées Product, Offer, AggregateRating et BreadcrumbList ; image de partage par article (sa photo) et image générale du site.
- **Vitesse réelle :** les navigateurs envoient LCP, INP, CLS, FCP et TTFB (gabarit de page seulement, rien de personnel). Vitrine › Vitesse montre le 75e centile sur 7 ou 30 jours, par appareil, et les pages les plus lentes ; les mesures sont gardées 30 jours.
- **Contrôle :** un test e2e vérifie la réponse du serveur, la taille des images, le chargement différé et la stabilité de la mise en page.
- **Connexions à la base (corrigé le 22/12/2026) :** sous charge, la vitrine tombait parfois en erreur « timeout exceeded when trying to connect » alors que la base allait bien (connexion mesurée à 6 ms au repos). Cause : la pile locale tourne en mode développement dans une VM Docker de 6 Go, déjà dans le swap ; quand la mémoire sature, le serveur se fige quelques secondes, et le pool `pg` qui fermait ses connexions après 10 s d'inactivité devait justement en rouvrir à ce moment, avec 5 s de délai seulement. Le pool garde maintenant ses connexions 5 min (renouvelées toutes les 30 min, maintenues vivantes) et accorde 15 s à l'ouverture. Les à-coups de mémoire restent en développement : la VM manque de marge, pas la base.
- **Expérience d'achat, premier lot (livré le 23/12/2026) :** une adresse de retrait jamais saisie (valeur du modèle `.env`) n'est plus montrée aux clients — pied de page masqué, caisse et e-mail « commande prête » avec un texte de secours traduit, alerte sur le tableau de bord du back-office ; tant que le paiement en ligne n'est pas branché (lot 6), la vitrine dit comment on paie vraiment (l'imprimerie, en Mobile Money ou en espèces), y compris à la caisse ; carte d'imprimerie avec monogramme et commandes récentes au lieu de « Pas encore d'avis » ; quantités toutes prêtes avec leur total HT et la remise ; deux façons de commander annoncées sous la description (éditeur en ligne ou fichier prêt) ; cartes produit au prix d'une vraie commande (« 1 500 FCFA HT les 100 », prix unitaire en dessous). La date « Prêt au plus tôt le… » existait déjà dans le bloc du prix.
- **Expérience d'achat, deuxième lot (livré le 23/12/2026) :** tri « Les plus populaires » sur l'accueil et les catégories (commandes des 90 derniers jours et consultations des 30 derniers, en cache une minute ; l'ordre de l'atelier reste celui par défaut) ; recherche qui comprend les pluriels et les mots collés (« cartes », « tshirt »), classe d'abord les noms, et propose les articles les plus demandés et les catégories quand le champ est vide ; feuille blanche de l'éditeur qui invite à partir d'un modèle ; panier en une carte par imprimerie (ville, sous-total HT, reste à commander pour la livraison offerte) ; total « TTC » rappelé en HT sur les barres mobiles, et simple « Total » sans TVA.
- **Cookies et publicité (livré le 23/12/2026) :** onglet du back-office pour brancher Google Analytics, Google Ads, Meta Pixel et TikTok Pixel ; aucune balise chargée avant un « oui » ; bandeau à trois choix de même poids (tout refuser, personnaliser, tout accepter), affiché seulement si une balise est branchée ; choix gardé 180 jours, redemandé quand une balise est ajoutée ou remplacée ; retrait depuis « Gérer les cookies » en pied de page, cookies concernés effacés ; Google Consent Mode v2 renseigné.
- **Journal des consentements (livré le 23/12/2026) :** chaque choix laisse une preuve anonyme (table `ConsentRecord` : identifiant tiré au hasard sur l'appareil, choix, origine, révision, balises affichées relevées par le serveur, langue ; ni compte, ni adresse IP, ni navigateur), gardée 13 mois puis effacée par la tâche des échéances ; le visiteur voit son identifiant dans « Gérer les cookies » ; au back-office, taux des 30 derniers jours (tout accepté, tout refusé, personnalisé, par catégorie), recherche par identifiant et export CSV.
- **Panier repris sur un autre appareil (livré le 23/12/2026) :** le client connecté retrouvait déjà son panier partout (il est sur son compte) ; le visiteur sans compte obtient « Continuer sur un autre appareil » : lien de reprise valable 7 jours (table `CartTransfer`, jeton de 22 caractères tirés au hasard), à copier, scanner en QR code ou envoyer par WhatsApp ; ouvert ailleurs, il ajoute les articles au panier de l'appareil, ou à celui du compte si l'on y est connecté ; un lien rouvert n'ajoute rien de plus ; liens expirés effacés par la tâche des échéances.
- **Catégories presque vides (livré le 23/12/2026) :** sous une rangée complète (moins de 4 articles affichés, filtres compris), la page catégorie propose « Vous ne trouvez pas votre format ? » (devis par WhatsApp, à défaut e-mail ou téléphone, message prérempli avec la catégorie ; masqué sans contact réglé) et « Pour compléter votre commande » : articles commandés avec ceux-ci, puis les plus demandés des autres catégories, une catégorie par carte.
- **Modèles de l'éditeur créés au back-office (livré le 23/12/2026) :** chaque atelier crée ses modèles (« Modèles », droit catalogue) à partir d'un de ses articles personnalisables, puis les dessine dans l'éditeur de la vitrine, ouvert par un lien signé valable 4 h (pas de compte client nécessaire, retour au back-office). Textes, formes et images : PNG, JPEG, WebP, et fichiers d'autres logiciels convertis en PNG pleine résolution (SVG rendu à 300 dpi, TIFF, AVIF, GIF) ; PDF, AI, EPS et CDR s'exportent d'abord en PNG ou SVG. Le modèle va sur tous les formats de même proportion (2 % d'écart, même sens ; A5 → A4, A3), redimensionné ; les articles qui le proposent se choisissent (aucun coché : tous les compatibles). Proposé en tête de la galerie des clients, nom traduit en anglais et en allemand. Le modèle d'un atelier partenaire passe en relecture (onglet Relecture : approuver, ou refuser avec un motif envoyé par e-mail), comme ses articles ; l'atelier de la plateforme et les ateliers de confiance publient directement.
- **Modèles, à suivre (sur demande) :** imports modifiables (PDF par un convertisseur dans l'image Docker, SVG découpé en éléments, PSD par calques).
- **Expérience d'achat, à suivre :** code de langue à côté du drapeau.
- **Reste au lot 8 :** compression brotli et cache long des fichiers statiques derrière le proxy de production.

### Lot 8 : mise en production

| # | Tâche | Dépend de | Taille | Terminé quand |
|---|---|---|:-:|---|
| 8.1 | `compose.prod.yml`, Caddy, HTTPS, pare-feu | 1.2 | M | Seuls les ports 80, 443 et SSH sont ouverts |
| 8.2 | Déploiement depuis la CI et retour arrière | 8.1, 1.5 | M | Retour à la version précédente testé |
| 8.3 | Sauvegardes et restauration | 8.1 | M | Une restauration complète a été réalisée |
| 8.4 | Sécurité : en-têtes, limitation de débit, revue OWASP ASVS L2 | 7.4 | L | Écarts corrigés ou acceptés par écrit |
| 8.5 | Tests de bout en bout, navigateurs, mobile, surveillance | 7.4 | M | Parcours complet validé en préproduction |
| 8.6 | Mise en ligne : clés de paiement réelles, mentions légales, commande test | 8.2 à 8.5 | S | Une vraie commande est payée puis remboursée |

**Chemin critique :** 1.1 → 1.2 → 1.3 → 3.1 → 3.3 → 5.1 → 5.2 → 5.3 → 6.1 → 6.2 → 7.3 → 7.4 → 8.4 → 8.6. Le prototype 0.2 est à mener dès le départ : son résultat peut remettre en cause le lot 4.

**Jalons :** A, catalogue et simulateur (lots 1 à 3) ; B, personnalisation (lot 4) ; C, commande payée de bout en bout (lots 5 et 6) ; D, production (lots 7 et 8).

## 4. Compléments au cahier des charges

- **Modèle de données.** Ajouter `Address`, `Cart`, `CartItem`, `Design`, `PriceTier`, `OrderStatusHistory`, `Payment`, `WebhookEvent`, et les tables NextAuth.
- **Statut de paiement séparé.** Les statuts prévus ne disent pas si la commande est payée. On distingue `paymentStatus` (en attente, payé, échoué, remboursé) et `status` (production).
- **Design hors de `OrderItem.config`.** Le `designState` va dans `Design`, avec une copie figée à la commande : modifier un design ne doit pas altérer une commande passée.
- **Qualité d'impression.** L'éditeur exporte du PNG ou WebP. Un imprimeur attend souvent un PDF CMJN avec fonds perdus : cette conversion n'est pas prévue au cahier des charges.
- **Grands formats.** Le prototype ci-dessous montre que l'export A1 passe dans Chrome sur ordinateur. Sur téléphone, le découpage par zones est à prévoir.

### Résultats du prototype Snowcone (tâche 0.2)

Mesuré sur la version 0.49.0, dans Chrome sur ordinateur, à 300 dpi avec 3 mm de fonds perdus. Durées pour recto et verso.

| Format | Pixels par face | Durée |
|---|---|---|
| A5 | 1819 × 2551 | 0,3 s |
| A3 | 3579 × 5031 | 1,2 s |
| A1 | 7087 × 10004 | 5,5 s |
| A1, recto en 4 zones | 7087 × 2501 par zone | 1,9 s |

- **Export :** utiliser `exportPrintFiles` (PNG sans perte, découpage par zones) et non `exportConfig`, plafonné à 4 000 px par défaut.
- **Sauvegarde :** après rechargement du JSON, les fichiers d'impression sont identiques à l'octet près.
- **Dépendances externes :** aucun serveur Snowcone, mais Google Fonts et Iconify. Sans Internet, l'export change de police sans signaler d'erreur : héberger nos polices et bloquer l'export si l'une manque (4.3, 4.5).
- **Mobile :** la disposition par défaut réduit le design à une vignette. Il faut une interface adaptée (4.3).
- **Langue :** l'interface fournie est en anglais (4.3).
- **Non testé :** Safari, Firefox et un vrai téléphone.

## 5. Décisions

### Prises le 19/12/2026

| # | Sujet | Décision |
|---|---|---|
| D1 | Pays et devise | Cameroun, franc CFA (XAF), montants entiers |
| D2 | Fichier d'impression | PDF RVB avec 3 mm de fonds perdus, pour le moment |
| D3 | Remise de la commande | Livraison et retrait sur place |
| D4 | Commande sans compte | Panier libre, compte requis pour commander (choix par défaut appliqué) |
| D8 | Langues | Français, anglais et allemand sur la vitrine, une adresse par langue ; back-office en français |
| D9 | Connexion et éditeur | Édition libre ; compte demandé pour valider, joindre un fichier et commander |
| D7 | Configuration | Ports non standards, `.env` unique à la racine |

### Ouvertes

| # | Question | Hypothèse par défaut | Bloque |
|---|---|---|---|
| D3b | Frais de livraison par ville ? Montant ? Adresse de retrait ? TVA de 19,25 % applicable ? | Frais fixes de 2 000 FCFA HT, TVA de 19,25 % | 8.6 |
| D5 | Hébergement cible ? | Un serveur Linux unique | Lot 8 |
| D6 | Existe-t-il une société ou un compte Stripe dans un pays pris en charge ? | Non : Mobile Money seul au lancement | 6.2b |
