# Connexions simultanées, sécurité et gestion des flux

[Objectifs du projet](README.md) · [Architecture et données](ARCHITECTURE.md)

**Priorité en cas de saturation** — conserver la consultation des vitrines et la confirmation des paiements déjà engagés. Les rapports, les compteurs de visites et le rafraîchissement des publicités peuvent attendre. Les mesures ci-dessous sont à mettre en œuvre et à tester.

## 1. Dimensionner les connexions

Quatre compteurs doivent être suivis séparément.

| Compteur | Ce qu’il mesure | Mesure de protection |
| --- | --- | --- |
| Personnes actives simultanément | Visiteurs sans compte, clients, vendeurs et annonceurs présents au même moment | Servir les lectures publiques depuis le cache. Compter les sessions actives sur une fenêtre définie, en signalant que ce nombre estime les personnes. |
| Sessions d’un compte | Téléphone, ordinateur et autres appareils connectés au même compte | Montrer les sessions ouvertes, permettre leur révocation et redemander une vérification avant une action sensible. |
| Connexions temps réel | Canaux ouverts pour les messages et les notifications | Mutualiser la connexion entre les écrans, se désabonner des conversations fermées et éviter une connexion permanente par visiteur. |
| Connexions PostgreSQL | Requêtes effectivement exécutées par le backend | Partager un nombre borné de connexions entre les requêtes. Réserver une marge pour les confirmations de paiement et l’exploitation. |

### Simulation de fréquentation

**Hypothèses de test, à remplacer par les mesures terrain.** Une requête applicative par personne toutes les 20 secondes, hors images. Sur 100 requêtes, 80 sont des lectures publiques pouvant être mises en cache. Si le cache en sert 95 %, 76 sont absorbées et 24 atteignent l’API. On suppose également que 5 % des personnes ont un canal temps réel ouvert.

| Personnes simultanées | Requêtes par seconde | API avec cache efficace | API avec cache vide | Connexions temps réel |
| ---: | ---: | ---: | ---: | ---: |
| 10 000 | 500 | 120/s | 500/s | 500 |
| 50 000 | 2 500 | 600/s | 2 500/s | 2 500 |
| 100 000 | 5 000 | 1 200/s | 5 000/s | 5 000 |

Une requête API peut exécuter plusieurs opérations SQL. Ces calculs décrivent **une charge à reproduire**, sans garantie de capacité. Mesurer également les images, le débit réseau, les messages par seconde et les reconnexions. Vérifier les [quotas Realtime](https://supabase.com/docs/guides/realtime/limits) et les [limites des fonctions](https://supabase.com/docs/guides/functions/limits) avant chaque palier.

## 2. Protéger le service contre la surcharge et le déni de service

| Zone | Protection proposée | Réaction en cas de surcharge |
| --- | --- | --- |
| Entrée du site | [Protection DDoS](https://developers.cloudflare.com/ddos-protection/), pare-feu applicatif et [règles de débit par route](https://developers.cloudflare.com/waf/rate-limiting-rules/best-practices/) | Filtrer le trafic suspect avant le backend. Réserver les contrôles interactifs aux parcours humains suspects. |
| Catalogue et recherche | Pagination bornée, filtres autorisés, durée maximale des requêtes et regroupement des lectures identiques | Renvoyer temporairement une version publique récente lorsque c’est acceptable. Revalider le prix et le stock à la commande. |
| Connexion et récupération de compte | Limites combinées par compte, appareil et réseau, délais progressifs, quota d’envois de codes | Éviter le blocage collectif des clients mobiles partageant une IP. Limiter les nouvelles tentatives et afficher un délai de reprise. |
| Messages, images et rapports | Limites de taille, de fréquence et de traitements simultanés par compte et boutique | Reporter les rapports et les traitements d’images. Reprendre les connexions avec un délai progressif et aléatoire. |
| Paiements | Limite par utilisateur et commande, capacité réservée aux retours opérateur, vérification de leur authenticité | Accepter les confirmations vérifiées en priorité. Suspendre les nouvelles initiations si leur suivi ne peut plus être garanti. |

**Éviter le contournement du filtrage.** Le relais Cloudflare doit remplacer tout en-tête d’origine fourni par le visiteur et authentifier ses appels aux fonctions métier avec un secret serveur renouvelable. Ces fonctions rejettent un appel direct non autorisé avant tout traitement coûteux. Les services Supabase accessibles directement, notamment Auth et Realtime, exigent leurs propres [limites d’accès](https://supabase.com/docs/guides/auth/rate-limits) et règles d’autorisation. Cloudflare ne couvre pas automatiquement ces adresses.

Appliquer des plafonds partagés entre les instances, avec des compteurs centralisés. Répondre avec `429` et `Retry-After` quand une limite individuelle est atteinte, ou `503` pour une indisponibilité temporaire. Borner les files d’attente et les nouvelles tentatives. Si le téléphone perd le réseau, afficher le dernier état connu et vérifier l’opération en cours avant tout nouvel envoi.

## 3. Qui peut accéder aux données

- **Visiteur** — lire uniquement les offres, les vitrines et les annonces publiées. Les coordonnées privées sont absentes de la réponse publique.
- **Client** — gérer ses achats, favoris, avis et conversations. La messagerie gratuite exige une connexion. Seul un droit de contact valide permet d’obtenir les coordonnées de la boutique correspondante.
- **Vendeur ou prestataire** — gérer uniquement les boutiques auxquelles il est habilité. Chaque modification d’offre et chaque rapport sont limités à ces boutiques.
- **Annonceur** — consulter ses campagnes et leurs résultats agrégés. Aucun accès aux conversations ni aux coordonnées des clients.
- **Administration** — comptes attribués en interne, [authentification multifacteur](https://supabase.com/docs/guides/auth/auth-mfa), permissions par fonction et journal des modifications. Le sous-domaine seul ne protège aucun accès.

Contrôler les droits côté serveur à chaque requête. Appliquer des [permissions SQL explicites et des politiques par ligne](https://supabase.com/docs/guides/api/securing-your-api) aux tables exposées. Isoler les coordonnées, événements de paiement et journaux dans un schéma privé. Les clés privilégiées restent côté serveur. Exclure les comptes et raccourcis fictifs de la production.

Autoriser l’usage simultané du téléphone et du PC pour les clients et les vendeurs. Pour l’administration, proposer une seule session active. Vérifier immédiatement la [validité de la session](https://supabase.com/docs/guides/auth/sessions) pour les actions sensibles, car un jeton déjà émis peut subsister après révocation. À la déconnexion, fermer les canaux et vider les données personnelles de l’appareil.

## 4. Flux métier et incidents

### Navigation et messagerie

Le cache du téléphone et le réseau de diffusion de contenu (CDN) conservent uniquement les ressources publiques. Distinguer les résultats par secteur, localité, filtre et page. Invalider les fiches modifiées ou retirées. Les réponses privées portent [`Cache-Control: no-store`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cache-Control) et le service worker les exclut de son cache.

Pour un message, vérifier les participants, enregistrer le texte une seule fois et signaler sa disponibilité sur un [canal privé](https://supabase.com/docs/guides/realtime/authorization). Après une coupure, reprendre depuis le dernier message reçu. Contrôler le format, la taille et le contenu des [fichiers envoyés](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html) avant publication.

### Paiement et confirmation Sank Money

Le parcours suivant reste à valider avec l’opérateur et sa documentation API. Il suit les [recommandations de l’OWASP pour les paiements externes](https://cheatsheetseries.owasp.org/cheatsheets/Third_Party_Payment_Gateway_Integration_Cheat_Sheet.html).

1. Le serveur recalcule le montant et sélectionne le bénéficiaire. Un achat revient au vendeur. Le déblocage de coordonnées ou une réservation publicitaire revient à la plateforme. Chaque motif possède sa propre référence.
2. Le backend enregistre l’intention de paiement avant de demander le lien à Sank Money. Deux appuis sur « Payer » retrouvent la même opération en attente.
3. Le client s’authentifie chez Sank Money. Le retour du navigateur affiche un état provisoire. Foire WEMOB ne collecte aucun code secret de paiement.
4. Le serveur authentifie la confirmation selon le protocole convenu et vérifie auprès de l’opérateur la référence, le montant, la devise, le bénéficiaire et le statut. En cas de doute, l’opération reste en attente de rapprochement.
5. Une transaction SQL enregistre l’événement unique, le statut confirmé et l’effet attendu, puis programme les notifications. Une contrainte d’unicité sur la référence et un contrôle du statut empêchent de déclencher deux fois la même commande, le même droit ou la même notification. Un échec tardif ne doit pas annuler un paiement confirmé sans vérification.
6. Si la confirmation manque, interroger l’opérateur avant toute nouvelle tentative. Rapprocher chaque jour les opérations et isoler les écarts pour examen. Tester avec Sank Money les refus, expirations, doublons, remboursements et notifications au client et au vendeur.

## 5. Conditions d’ouverture du service

En préproduction isolée, utiliser des comptes fictifs et un simulateur de paiement pour les essais de volume. Effectuer les essais d’intégration avec Sank Money uniquement dans le cadre convenu avec l’opérateur.

- **Charge** — monter par paliers, maintenir chaque niveau 30 minutes et reproduire une reprise de réseau avec cache vide. Surveiller les temps de réponse, erreurs, connexions, files, quotas, CPU et entrées-sorties de la base.
- **Critères proposés** — au palier visé, 95 % des lectures de catalogue servies par l’API en moins de 500 ms côté serveur, moins de 1 % de réponses 5xx et aucune double validation de paiement. Mesurer séparément le ressenti sur téléphone en réseau mobile.
- **Confidentialité** — tester le refus d’accès entre boutiques et entre clients, la révocation d’un appareil et l’absence de données privées en cache. Masquer les données sensibles des [journaux](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html).
- **Incident** — alerter l’équipe en cas de saturation ou de confirmations en retard. Réduire les traitements secondaires, vérifier les opérations en attente puis rétablir les services par étapes. Documenter l’incident et les mesures correctives.

En cas d’échec, conserver le dernier palier validé, corriger le facteur limitant et recommencer le test avant d’augmenter la fréquentation.
