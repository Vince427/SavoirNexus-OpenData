---
type: game
id: overwatch
title: Overwatch
lang: fr
platforms: [pc, playstation, xbox, nintendo-switch]
genres: [shooter, action]
game_modes: [multiplayer, co-op, pvp]
monetization_model: free-to-play
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2357570/header.jpg
coverage_status: audited
first_release: 2016-05-24
published_by: /domains/games/orgs/blizzard-entertainment
aliases:
  - Overwatch 1
tags: [correction, coffre-aléatoire]

claims:

  - id: overwatch:c01
    statement: >
      Les objets cosmétiques s'obtenaient principalement par des coffres
      aléatoires, achetables en monnaie réelle. Ce système a été supprimé : les
      coffres ont cessé d'être vendus le 30 août 2022, ceux déjà détenus ont été
      ouverts automatiquement, et l'acquisition est passée à un passe de combat
      et une boutique à prix affichés.
    pattern: /patterns/coffre-aleatoire
    status: corrected
    confidence: proven
    severity: 3
    valid_until: 2022-08-30
    evidence:
      - kind: article
        source_url: https://www.forbes.com/sites/krisholt/2022/06/16/overwatch-2-has-a-battle-pass-and-loot-boxes-are-being-removed-as-it-goes-free-to-play/
        archive_url: http://web.archive.org/web/20251205123219/https://www.forbes.com/sites/krisholt/2022/06/16/overwatch-2-has-a-battle-pass-and-loot-boxes-are-being-removed-as-it-goes-free-to-play/
        captured: 2025-12-05
        rights: Article de presse, cité au titre du droit de citation.
        quote: >
          Annonce en juin 2022 de la suppression complète des coffres
          aléatoires, remplacés par un passe de combat et une boutique.
      - kind: article
        source_url: https://www.nintendolife.com/news/2022/06/overwatch-2-is-getting-rid-of-loot-boxes-in-favour-of-a-battle-pass
        archive_url: http://web.archive.org/web/20250916222641/https://www.nintendolife.com/news/2022/06/overwatch-2-is-getting-rid-of-loot-boxes-in-favour-of-a-battle-pass
        captured: 2025-09-16
        rights: Article de presse, cité au titre du droit de citation.
        quote: >
          Confirmation de l'abandon du modele des coffres aleatoires au profit
          d'un passe de combat et d'une boutique a prix determines.
    notes: >
      Les objets déjà achetés n'ont pas été perdus : les coffres détenus ont été
      ouverts automatiquement avant la bascule. C'est un point de méthode — une
      correction qui aurait effacé des achats aurait créé un préjudice nouveau.
observations:
  - id: overwatch:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-10-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Aucune jauge d'énergie ni restriction du nombre de parties."
    evidence:
      - source_url: https://overwatch.blizzard.com/fr-fr/
        archive_url: https://web.archive.org/web/20241015000000/https://overwatch.blizzard.com/fr-fr/
        quote: "Relevé d'audit Lot 4 [systeme-energie -> not_observed] sur overwatch : Aucune jauge d'énergie ni restriction du nombre de parties."
  - id: overwatch:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: observed
    checked_at: "2026-10-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Les Pièces Overwatch et les Prismes mythiques sont vendus par paliers en argent réel."
    evidence:
      - source_url: https://overwatch.blizzard.com/fr-fr/
        archive_url: https://web.archive.org/web/20241015000000/https://overwatch.blizzard.com/fr-fr/
        quote: "Relevé d'audit Lot 4 [monnaie-intermediaire -> observed] sur overwatch : Les Pièces Overwatch et les Prismes mythiques sont vendus par paliers en argent réel."
  - id: overwatch:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-10-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Depuis la Saison 10 (avril 2024), tous les héros sont débloqués gratuitement dès leur sortie ; la boutique est exclusivement cosmétique."
    evidence:
      - source_url: https://overwatch.blizzard.com/fr-fr/
        archive_url: https://web.archive.org/web/20241015000000/https://overwatch.blizzard.com/fr-fr/
        quote: "Relevé d'audit Lot 4 [avantage-competitif-payant -> not_observed] sur overwatch : Depuis la Saison 10 (avril 2024), tous les héros sont débloqués gratuitement dès leur sortie ; la boutique est exclusivement cosmétique."
  - id: overwatch:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: observed
    checked_at: "2026-10-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Rotation hebdomadaire de la boutique cosmétique avec offres à durée limitée."
    evidence:
      - source_url: https://overwatch.blizzard.com/fr-fr/
        archive_url: https://web.archive.org/web/20241015000000/https://overwatch.blizzard.com/fr-fr/
        quote: "Relevé d'audit Lot 4 [fausse-urgence -> observed] sur overwatch : Rotation hebdomadaire de la boutique cosmétique avec offres à durée limitée."
  - id: overwatch:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: observed
    checked_at: "2026-10-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Passe de combat saisonnier de 80 paliers dont la progression expire à la fin de chaque saison de 9 semaines."
    evidence:
      - source_url: https://overwatch.blizzard.com/fr-fr/
        archive_url: https://web.archive.org/web/20241015000000/https://overwatch.blizzard.com/fr-fr/
        quote: "Relevé d'audit Lot 4 [passe-saisonnier-expirant -> observed] sur overwatch : Passe de combat saisonnier de 80 paliers dont la progression expire à la fin de chaque saison de 9 semaines."
  - id: overwatch:obs-paquet-force-01
    author: savoirnexus-audit
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/paquet-force
    result: observed
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-global-laws-palier2-audit.md
    statement: "Les Pièces Overwatch sont vendues par paliers fixes (500, 1 000, 2 200, 5 700, 11 600 Pièces) incommensurables avec les skins légendaires à 1 900 Pièces ou les lots cosmétiques à 2 600–2 800 Pièces, obligeant à acheter un surplus et laissant un solde résiduel captif."
    evidence:
      - source_url: https://overwatch.blizzard.com/en-us/
        archive_url: https://web.archive.org/web/20261222235005/https://overwatch.blizzard.com/en-us/
        quote: "Audit Palier 2 [paquet-force -> observed] sur overwatch : paliers de Pièces Overwatch (500 à 11 600) décalés des tarifs de skins (1 900) et lots (2 600–2 800) créant un reliquat captif."
  - id: overwatch:obs-prix-barre-fictif-01
    author: savoirnexus-audit
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/prix-barre-fictif
    result: observed
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-global-laws-palier2-audit.md
    statement: "La boutique d'Overwatch 2 a commercialisé dès leur lancement des lots cosmétiques inédits (notamment le lot Sorcière Kiriko à 2 600 Pièces) affichant un prix barré théorique supérieur et un pourcentage de réduction sans que le lot n'ait jamais été vendu au tarif barré."
    evidence:
      - source_url: https://overwatch.blizzard.com/en-us/
        archive_url: https://web.archive.org/web/20261222235005/https://overwatch.blizzard.com/en-us/
        quote: "Audit Palier 2 [prix-barre-fictif -> observed] sur overwatch : lots cosmétiques inédits lancés directement avec un prix de référence barré théorique jamais pratiqué."
  - id: overwatch:obs-probabilites-opaques-01
    author: savoirnexus-audit
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/probabilites-opaques
    result: not_observed
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-global-laws-palier2-audit.md
    statement: "Depuis la suppression des coffres aléatoires payants le 30 août 2022, les achats en argent réel dans la boutique Overwatch portent sur des articles et passes cosmétiques au contenu intégralement connu avant paiement."
    evidence:
      - source_url: https://overwatch.blizzard.com/en-us/
        archive_url: https://web.archive.org/web/20261222235005/https://overwatch.blizzard.com/en-us/
        quote: "Audit Palier 2 [probabilites-opaques -> not_observed] sur overwatch : boutique cosmétique à contenu affiché sans coffres aléatoires payants depuis août 2022."
  - id: overwatch:obs-achat-accidentel-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/achat-accidentel
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "La Galerie des héros et la boutique d'Overwatch 2 ont été largement documentées pour leurs achats instantanés en Pièces Overwatch en un seul clic sans maintien ni annulation."
    evidence:
      - source_url: https://store.steampowered.com/app/2357570/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2357570/
        quote: "Audit Palier 2-3 [achat-accidentel -> observed] sur overwatch (Overwatch) : La Galerie des héros et la boutique d'Overwatch 2 ont été largement documentées pour leurs achats instantanés en Pièces Overwatch en un seul clic sans maintien ni annulation."
  - id: overwatch:obs-pression-sociale-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/pression-sociale
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Les files compétitives en groupe et l'exposition des skins mythiques en salon nourrissent des attentes sociales d'assiduité et de statut entre coéquipiers."
    evidence:
      - source_url: https://store.steampowered.com/app/2357570/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2357570/
        quote: "Audit Palier 2-3 [pression-sociale -> observed] sur overwatch (Overwatch) : Les files compétitives en groupe et l'exposition des skins mythiques en salon nourrissent des attentes sociales d'assiduité et de statut entre coéquipiers."
  - id: overwatch:obs-tarification-dynamique-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/tarification-dynamique
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "L'onglet « Pour vous » (Just For You) et le Coffre de Maximilien proposent des offres et remises individualisées variant d'un compte à un autre au même instant."
    evidence:
      - source_url: https://store.steampowered.com/app/2357570/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2357570/
        quote: "Audit Palier 2-3 [tarification-dynamique -> observed] sur overwatch (Overwatch) : L'onglet « Pour vous » (Just For You) et le Coffre de Maximilien proposent des offres et remises individualisées variant d'un compte à un autre au même instant."
---

# Overwatch

Jeu de tir en équipe publié par [Blizzard Entertainment](/domains/games/orgs/blizzard-entertainment).

> **Un pattern retiré, remplacé par un autre.** Cette fiche est la plus utile du
> fonds pour comprendre ce que le projet ne fait pas.

## Ce qui a changé

Le système de coffres aléatoires — mécanique d'acquisition principale des objets
cosmétiques depuis 2016 — a été supprimé en 2022. Les coffres ont cessé d'être
vendus le 30 août, ceux déjà détenus ont été ouverts automatiquement, et
l'acquisition est passée à un passe de combat assorti d'une boutique à prix
affichés.

Le claim est en statut **`corrected`**, et il ne pèse plus rien dans le score.

## Le point qui empêche de conclure trop vite

Supprimer un coffre aléatoire supprime le hasard payant. Ça ne rend pas la
monétisation neutre pour autant : un passe de combat relève d'un autre pattern
du fonds, le [passe saisonnier expirant](/patterns/passe-saisonnier-expirant),
et une boutique à prix affichés peut relever de la
[monnaie intermédiaire](/patterns/monnaie-intermediaire).

**Aucun claim n'est ouvert ici sur le système de remplacement**, parce
qu'aucun relevé de première main n'a été versé au fonds. Ni les prix, ni la
cadence de déblocage, ni le sort des récompenses non débloquées n'ont été
documentés avec preuve archivée.

C'est une lacune, et elle est déclarée. La tentation serait d'écrire « le
remplacement est pire » — c'est une opinion largement partagée, et elle n'a rien
à faire dans une fiche sans relevé chiffré.

## Ce que ça dit du calcul de sévérité

Le score actuel de cette œuvre est **nul**, puisque son unique claim est
corrigé. Un lecteur pourrait en conclure que la monétisation ne pose plus aucune
question — et il aurait tort.

Un score bas signifie **« rien de pesant n'est documenté »**, pas « rien de
pesant n'existe ». La différence est capitale, et c'est pourquoi le projet
n'affiche jamais de classement : un jeu peu documenté y apparaîtrait vertueux.

## Ce qui reste à documenter

- Cadence de déblocage du passe et sort des récompenses non réclamées
- Grille de prix de la boutique et existence d'un solde résiduel
- Comparaison du coût d'acquisition avant et après la bascule
