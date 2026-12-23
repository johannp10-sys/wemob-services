# Architecture technique de Foire WEMOB

[Objectifs et plan d’action](README.md) · [Sécurité, flux et tests de charge](SECURITE-ET-FLUX.md)

**Statut — proposition pour la production.** La version GitHub Pages est une maquette autonome. Aucun compte ni paiement de démonstration ne doit être transféré en production.

## Où héberger le backend

Le projet peut démarrer avec **un backend modulaire sur Supabase**. Une même base PostgreSQL permet de mettre à jour ensemble la commande, son règlement et les événements à traiter. Les modules catalogue, messagerie, publicité et paiement disposent de droits distincts. Les notifications et les calculs statistiques passent par une file de tâches.

| Composant | Hébergement proposé | Responsabilité |
| --- | --- | --- |
| Site mobile et ordinateur | Cloudflare Pages sur `foirewemob.com` | Application web progressive (PWA), pages publiques et fichiers statiques |
| Entrée de l’API | Cloudflare sur `api.foirewemob.com` | Filtrage, cache public, limitation des requêtes et relais vers le backend |
| Backend | Supabase Edge Functions en TypeScript | Règles métier, contrôle des droits, calcul des prix, commandes et échanges avec Sank Money |
| Données | Supabase PostgreSQL | Comptes métier, boutiques, offres, conversations, ventes et campagnes |
| Services associés | Supabase Auth, Storage, Realtime et Queues | Identités, fichiers, notifications en temps réel et tâches différées |
| Administration | Application distincte sur `admin.foirewemob.com` | Accès réservé à l’équipe habilitée, avec authentification multifacteur et journal d’audit |

**Localisation à valider.** Tester [Francfort, en Allemagne](https://supabase.com/docs/guides/platform/regions) pour les données principales. Comparer depuis le Burkina Faso les appels automatiques et [l’exécution des fonctions à Francfort](https://supabase.com/docs/guides/functions/regional-invocation) pour les opérations qui interrogent souvent la base. Une région imposée nécessite de prévoir la reprise en cas d’indisponibilité. Vérifier aussi les lieux de traitement des journaux, des fichiers et des sauvegardes avant validation par WEMOB.

## Circulation des données

```mermaid
flowchart TD
    U["Téléphone ou ordinateur"] --> C["Cloudflare · filtrage et cache public"]
    C --> P["Site et catalogue en cache"]
    C --> A["API · Supabase Edge Functions"]
    U --> I["Supabase Auth"]
    A --> I
    A --> D[("PostgreSQL")]
    A --> S["Storage · photos et fichiers"]
    D --> Q["File de tâches"]
    Q --> T["Traitements différés"]
    T --> R["Realtime · canaux privés"]
    R --> U
    A --> M["Sank Money"]
    M -->|"Confirmation serveur"| C
    U -->|"Paiement chez l’opérateur"| M
```

Le téléphone ne reçoit aucun identifiant de connexion PostgreSQL. Les fonctions qui utilisent SQL directement partagent un [pool de connexions en mode transaction](https://supabase.com/docs/guides/database/connecting-to-postgres). Les tâches en attente sont enregistrées dans une [file durable](https://supabase.com/docs/guides/queues) et traitées par petits lots. Chaque tâche peut être rejouée sans dupliquer son effet.

## Modèle de données proposé

| Domaine | Tables principales | Règles de gestion |
| --- | --- | --- |
| Identité | `profiles`, `roles`, `shop_members` | Un profil référence une identité Auth. L’appartenance à une boutique détermine les droits de gestion. |
| Territoire | `provinces`, `communes`, `sectors` | Chaque commune référence sa province. Les 25 secteurs constituent le catalogue initial des catégories. |
| Vitrines | `shops`, `offers`, `offer_media` | Une boutique appartient à une commune. Chaque offre référence sa boutique, son secteur et son type, produit ou service. Seules les offres publiées sont visibles. |
| Relations | `favorites`, `reviews`, `conversations`, `messages` | Un favori par client et par offre. Une conversation relie un client à une boutique. Un identifiant de message évite les doublons après reconnexion. |
| Commandes | `orders`, `order_items` | Une commande par vendeur. Chaque ligne conserve la désignation, la quantité et le prix convenu au moment de l’achat. |
| Paiements | `payment_intents`, `payment_events`, `contact_grants` | Chaque intention précise le motif, le payeur, le bénéficiaire et le montant en FCFA entiers. Une référence d’opérateur identifie un seul paiement. |
| Publicité | `campaigns`, `placements`, `bookings` | Un annonceur gère ses campagnes. La base empêche le chevauchement des réservations confirmées d’un emplacement exclusif. |
| Suivi | `daily_metrics`, `outbox`, `audit_log` | Statistiques agrégées, événements à transmettre et historique des actions sensibles sont séparés. |

### Intégrité et performances

- Utiliser des clés étrangères et des contraintes d’unicité. Conserver les dates en UTC et afficher les rapports dans le fuseau de Ouagadougou.
- Réserver le stock par une mise à jour conditionnelle dans une transaction courte. Deux acheteurs ne doivent pas pouvoir réserver le dernier sac de riz. Libérer les réservations expirées après contrôle du paiement.
- Isoler les coordonnées privées des fiches publiques dans `shop_contacts` et relier les avis aux commandes concernées.
- Enregistrer les montants et les références nécessaires au rapprochement. Les soldes, codes PIN et mots de passe Sank Money restent chez l’opérateur. Aucune donnée de crédit ou d’épargne ETNA n’est requise pour publier une offre.
- Conserver les images dans [Storage](https://supabase.com/docs/guides/storage/buckets/fundamentals) et leurs références dans PostgreSQL. Séparer les photos approuvées des documents privés.
- Commencer par indexer les vitrines par commune, les offres publiées par secteur et boutique, les commandes par boutique et date, les messages par conversation, date et identifiant. Utiliser une pagination par curseur et mesurer les requêtes lentes avant d’ajouter des index ou une réplique de lecture.

## Exploitation et reprise

Séparer développement, préproduction et production. Versionner les migrations SQL dans Git, les tester sur une copie anonymisée ou fictive et prévoir un retour arrière. Conserver les clés et les sauvegardes hors du dépôt.

Le [plan Pro de Supabase](https://supabase.com/docs/guides/platform/backups) donne accès aux sept derniers jours de sauvegardes quotidiennes de la base. **Ces sauvegardes ne contiennent pas les fichiers de Storage.** Prévoir une copie chiffrée et versionnée des fichiers dans un stockage séparé, avec accès restreint. Évaluer la restauration à un instant précis si l’intervalle quotidien ne convient pas aux commandes.

Avant le pilote, faire valider la perte de données admissible et le délai de reprise. Restaurer base et fichiers dans un environnement isolé, vérifier les médias, les droits et les commandes, puis rapprocher les paiements avec Sank Money avant de rouvrir les écritures. Mesurer le temps réel de restauration et répéter l’exercice chaque trimestre.
