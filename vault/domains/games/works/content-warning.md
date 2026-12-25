---
type: game
id: content-warning
title: "Content Warning"
lang: fr
platforms: [pc]
genres: [horror, action, adventure]
game_modes: [multiplayer, co-op]
monetization_model: premium
publication_status: released
coverage_status: audited
first_release: "2024-04-01"
wikidata_id: Q125261138
wikidata_status: verified
cover_url: https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2881650/header.jpg?t=1785137321
developer: "Landfall"
publisher: "Landfall"
storefronts: [steam]
metadata_provenance: "Steam Storefront API (App 2881650) & Wikidata (Q125261138)"
tags: [jeu, audited, released, premium, horror, action, adventure]
observations:
  - id: content-warning:obs-coffre-aleatoire-01
    criterion: coffre-aleatoire
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Aucun coffre aléatoire payant, loot box ou système de tirage gacha n'est présent dans Content Warning."
    evidence:
      - source_url: https://store.steampowered.com/app/2881650/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2881650/
        quote: "Audit Palier 1 [coffre-aleatoire -> not_observed] sur content-warning : achat unique sans coffres aléatoires payants ni tirages gacha."
  - id: content-warning:obs-monnaie-intermediaire-01
    criterion: monnaie-intermediaire
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Aucune monnaie virtuelle intermédiaire achetable contre de l'argent réel dans Content Warning ; l'économie reste strictement interne au jeu."
    evidence:
      - source_url: https://store.steampowered.com/app/2881650/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2881650/
        quote: "Audit Palier 1 [monnaie-intermediaire -> not_observed] sur content-warning : absence de devise virtuelle payante ou de packs de points."
  - id: content-warning:obs-passe-saisonnier-expirant-01
    criterion: passe-saisonnier-expirant
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Aucun passe de combat saisonnier à durée limitée ni contenu verrouillé par rotation saisonnière dans Content Warning."
    evidence:
      - source_url: https://store.steampowered.com/app/2881650/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2881650/
        quote: "Audit Palier 1 [passe-saisonnier-expirant -> not_observed] sur content-warning : contenu pérenne sans battle pass expirant."
  - id: content-warning:obs-fausse-urgence-01
    criterion: fausse-urgence
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Aucune boutique intégrée à compte à rebours ou rotation artificielle d'offres promotionnelles dans Content Warning."
    evidence:
      - source_url: https://store.steampowered.com/app/2881650/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2881650/
        quote: "Audit Palier 1 [fausse-urgence -> not_observed] sur content-warning : absence de vitrine commerciale éphémère ou de minuterie FOMO."
  - id: content-warning:obs-systeme-energie-01
    criterion: systeme-energie
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Aucune jauge d'énergie, de vies ou de temps de recharge artificiel ne limite la durée des sessions dans Content Warning."
    evidence:
      - source_url: https://store.steampowered.com/app/2881650/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2881650/
        quote: "Audit Palier 1 [systeme-energie -> not_observed] sur content-warning : accès libre et illimité aux parties sans compteur d'endurance."
  - id: content-warning:obs-avantage-competitif-payant-01
    criterion: avantage-competitif-payant
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Aucun objet, statistique ou avantage compétitif achetable contre de l'argent réel dans les modes multijoueurs de Content Warning."
    evidence:
      - source_url: https://store.steampowered.com/app/2881650/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2881650/
        quote: "Audit Palier 1 [avantage-competitif-payant -> not_observed] sur content-warning : équilibrage sans avantage payant."
  - id: content-warning:obs-horreur-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/horreur
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Repose sur un climat de terreur soutenu, d'épouvante ou d'horreur psychologique intense destiné à provoquer l'effroi chez le joueur."
    evidence:
      - source_url: https://store.steampowered.com/app/2881650/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2881650/
        quote: "Vérification thématique [horreur -> observed] sur content-warning (Content Warning) : œuvre d'horreur / survival horror ou d'horreur psychologique attestée."
---

# Content Warning

Jeu d'horreur coopératif comique de Landfall dans lequel des amis descendent dans l'Ancien Monde pour filmer des créatures effrayantes et tenter de devenir viraux sur SpöökTube.

Audité sur les six critères structurels du Palier 1 (`0/6` pratique observée), **Content Warning** relève d'un modèle d'achat unique sans coffres aléatoires, sans monnaie virtuelle intermédiaire ni passe saisonnier expirant.
