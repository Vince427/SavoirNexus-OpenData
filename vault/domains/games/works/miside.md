---
type: game
id: miside
title: "MiSide"
lang: fr
platforms: [pc]
genres: [horror, adventure]
game_modes: [single-player]
monetization_model: premium
publication_status: released
coverage_status: audited
first_release: "2024-12-10"
wikidata_id: Q131382498
wikidata_status: verified
cover_url: https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2527500/header.jpg?t=1796701425
developer: "AIHASTO"
publisher: "IndieArk"
storefronts: [steam]
metadata_provenance: "Steam Storefront API (App 2527500) & Wikidata (Q131382498)"
tags: [jeu, audited, released, premium, horror, adventure]
observations:
  - id: miside:obs-coffre-aleatoire-01
    criterion: coffre-aleatoire
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Aucun coffre aléatoire payant, loot box ou système de tirage gacha n'est présent dans MiSide."
    evidence:
      - source_url: https://store.steampowered.com/app/2527500/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2527500/
        quote: "Audit Palier 1 [coffre-aleatoire -> not_observed] sur miside : achat unique sans coffres aléatoires payants ni tirages gacha."
  - id: miside:obs-monnaie-intermediaire-01
    criterion: monnaie-intermediaire
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Aucune monnaie virtuelle intermédiaire achetable contre de l'argent réel dans MiSide ; l'économie reste strictement interne au jeu."
    evidence:
      - source_url: https://store.steampowered.com/app/2527500/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2527500/
        quote: "Audit Palier 1 [monnaie-intermediaire -> not_observed] sur miside : absence de devise virtuelle payante ou de packs de points."
  - id: miside:obs-passe-saisonnier-expirant-01
    criterion: passe-saisonnier-expirant
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Aucun passe de combat saisonnier à durée limitée ni contenu verrouillé par rotation saisonnière dans MiSide."
    evidence:
      - source_url: https://store.steampowered.com/app/2527500/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2527500/
        quote: "Audit Palier 1 [passe-saisonnier-expirant -> not_observed] sur miside : contenu pérenne sans battle pass expirant."
  - id: miside:obs-fausse-urgence-01
    criterion: fausse-urgence
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Aucune boutique intégrée à compte à rebours ou rotation artificielle d'offres promotionnelles dans MiSide."
    evidence:
      - source_url: https://store.steampowered.com/app/2527500/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2527500/
        quote: "Audit Palier 1 [fausse-urgence -> not_observed] sur miside : absence de vitrine commerciale éphémère ou de minuterie FOMO."
  - id: miside:obs-systeme-energie-01
    criterion: systeme-energie
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Aucune jauge d'énergie, de vies ou de temps de recharge artificiel ne limite la durée des sessions dans MiSide."
    evidence:
      - source_url: https://store.steampowered.com/app/2527500/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2527500/
        quote: "Audit Palier 1 [systeme-energie -> not_observed] sur miside : accès libre et illimité aux parties sans compteur d'endurance."
  - id: miside:obs-avantage-competitif-payant-01
    criterion: avantage-competitif-payant
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Expérience strictement solo sans mode compétitif PvP ni bonus de puissance achetable dans MiSide."
    evidence:
      - source_url: https://store.steampowered.com/app/2527500/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2527500/
        quote: "Audit Palier 1 [avantage-competitif-payant -> not_observed] sur miside : titre solo sans avantage payant."
  - id: miside:obs-horreur-01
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
      - source_url: https://store.steampowered.com/app/2527500/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2527500/
        quote: "Vérification thématique [horreur -> observed] sur miside (MiSide) : œuvre d'horreur / survival horror ou d'horreur psychologique attestée."
---

# MiSide

Jeu d'horreur psychologique indépendant d'AIHASTO mêlant simulation de vie virtuelle et tension méta-narrative lorsque le protagoniste se retrouve piégé dans le jeu mobile de Mita.

Audité sur les six critères structurels du Palier 1 (`0/6` pratique observée), **MiSide** relève d'un modèle d'achat unique sans coffres aléatoires, sans monnaie virtuelle intermédiaire ni passe saisonnier expirant.
