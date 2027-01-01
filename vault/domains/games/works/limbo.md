---
type: game
id: limbo
title: "LIMBO"
lang: fr
platforms: [pc, playstation, xbox, nintendo-switch, ios, android]
genres: [platformer, puzzle]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2011-08-02
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/48000/header.jpg
published_by: /domains/games/orgs/playdead
wikidata_id: Q1339030
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium, platformer, puzzle]
observations:
  - id: limbo:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans LIMBO."
    evidence:
      - source_url: https://store.steampowered.com/app/48000/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/48000/
        quote: "Vérification Steam Storefront API (AppID 48000) [coffre-aleatoire -> not_observed] sur limbo (LIMBO) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: limbo:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans LIMBO."
    evidence:
      - source_url: https://store.steampowered.com/app/48000/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/48000/
        quote: "Vérification Steam Storefront API (AppID 48000) [monnaie-intermediaire -> not_observed] sur limbo (LIMBO) : absence de devise virtuelle payante en paquets."
  - id: limbo:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans LIMBO."
    evidence:
      - source_url: https://store.steampowered.com/app/48000/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/48000/
        quote: "Vérification Steam Storefront API (AppID 48000) [passe-saisonnier-expirant -> not_observed] sur limbo (LIMBO) : aucun battle pass expirant payant."
  - id: limbo:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans LIMBO."
    evidence:
      - source_url: https://store.steampowered.com/app/48000/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/48000/
        quote: "Vérification Steam Storefront API (AppID 48000) [fausse-urgence -> not_observed] sur limbo (LIMBO) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: limbo:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans LIMBO."
    evidence:
      - source_url: https://store.steampowered.com/app/48000/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/48000/
        quote: "Vérification Steam Storefront API (AppID 48000) [avantage-competitif-payant -> not_observed] sur limbo (LIMBO) : équité de progression sans avantage pay-to-win."
  - id: limbo:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans LIMBO."
    evidence:
      - source_url: https://store.steampowered.com/app/48000/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/48000/
        quote: "Vérification Steam Storefront API (AppID 48000) [systeme-energie -> not_observed] sur limbo (LIMBO) : temps de jeu illimité sans jauge d'endurance."
  - id: limbo:obs-horreur-01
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
      - source_url: https://store.steampowered.com/app/48000/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/48000/
        quote: "Vérification thématique [horreur -> observed] sur limbo (LIMBO) : œuvre d'horreur / survival horror ou d'horreur psychologique attestée."
---



# LIMBO

Classique du jeu indépendant en ombres chinoises et énigmes environnementales.
