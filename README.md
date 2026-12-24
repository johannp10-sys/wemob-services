# Foire WEMOB

**La place de marché des producteurs, artisans et prestataires des communes du Burkina Faso.**

Un produit de **WEMOB Services SARL**.

[Découvrir le marché](https://johannp10-sys.github.io/wemob-services/) · [Essayer la démo](https://johannp10-sys.github.io/wemob-services/#demo) · [Architecture et base de données](ARCHITECTURE.md) · [Sécurité, flux et disponibilité](SECURITE-ET-FLUX.md)

## Objectif général

Foire WEMOB veut permettre aux acteurs économiques des communes rurales de trouver des clients au-delà de leur marché habituel. La plateforme prolonge le travail de terrain de WEMOB Services SARL en donnant à chaque acteur une vitrine qu’il peut gérer depuis son téléphone.

Un client peut par exemple rechercher du riz local à Bagré, consulter le prix d’un sac de 25 kg, puis demander au producteur quelle quantité sera disponible le jour du marché. La même démarche s’applique à une commande de pagnes en Faso Dan Fani ou à une prestation de transport.

## Objectifs du projet

| Objectif | Ce que la plateforme doit permettre |
| --- | --- |
| Donner de la visibilité aux savoir-faire locaux | Présenter les produits et services des 25 secteurs d’activité, avec photos, prix, commune et province. |
| Faciliter la recherche sur téléphone | Consulter les boutiques sans compte, filtrer les offres par activité et localité, économiser les données mobiles. |
| Mettre les clients et les vendeurs en relation | Après connexion, échanger gratuitement par messagerie. Le client qui souhaite obtenir les coordonnées directes du vendeur peut payer ce service séparément. |
| Faciliter les règlements | Permettre au client de régler le vendeur via Sank Money, moyen de paiement de Foire WEMOB, et de retrouver la confirmation de l’opération. |
| Aider les vendeurs à gérer leur activité | Publier depuis leur tableau de bord, suivre les commandes, les visites, les favoris et les avis, puis comparer les ventes par période. |
| Donner de la visibilité aux annonceurs | Réserver une bannière ou une fenêtre publicitaire et suivre les affichages et les clics de chaque campagne. |

## Comment mesurer les résultats

Suivre chaque mois, par secteur et par commune, le nombre de boutiques ayant au moins une offre active, la part des boutiques ayant reçu une demande, le délai médian de réponse et le nombre de commandes réglées. Ces indicateurs permettront aux équipes de terrain de repérer les communes où les vendeurs ont besoin d’accompagnement.

## Plan de mise en service

Le backend proposé utilise **Supabase Edge Functions et PostgreSQL**. L’API sera accessible sur `api.foirewemob.com`. La première région à tester est [Francfort](https://supabase.com/docs/guides/platform/regions). Cloudflare servira les contenus publics et filtrera le trafic. GitHub conservera le code, la documentation et la démo.

1. **Préparer la préproduction.** Créer un environnement isolé avec des données fictives. Mesurer les temps de réponse depuis plusieurs communes et valider le lieu d’hébergement avant toute donnée réelle.
2. **Construire le catalogue et les espaces privés.** Mettre en place les droits par profil, les boutiques, la recherche, le cache mobile et la messagerie. Vérifier qu’une boutique ne peut accéder aux données privées d’une autre.
3. **Intégrer Sank Money en environnement de test.** Valider avec l’opérateur les paiements, les annulations, les notifications et la reprise après une coupure.
4. **Vérifier la tenue en charge.** Tester progressivement 10 000, 50 000 puis 100 000 personnes simultanées, visiteurs sans compte compris. Mesurer les limites et tester la restauration des données.
5. **Ouvrir progressivement.** Commencer par un groupe pilote de communes. Élargir l’accès après validation de chaque palier, avec surveillance et possibilité de revenir à la version précédente.

## Tester la maquette

La démonstration contient **50 boutiques fictives, deux par secteur, et 121 offres**. Choisissez **Client**, **Vendeur / prestataire** ou **Annonceur**, puis **Essayer la démo**. Le profil vendeur permet de choisir une boutique et de consulter son rapport de ventes.

Les données saisies pour les essais restent dans le navigateur. Les comptes et les opérations Sank Money sont simulés. Utilisez uniquement des données fictives. La base de production, les paiements réels et les protections décrites dans la documentation technique restent à mettre en place et à tester.

---

Copyright © 2026 · Conception Bits Genius Sarl
