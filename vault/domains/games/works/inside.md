---
type: game
id: inside
title: "INSIDE"
lang: fr
platforms: [pc, playstation, xbox, nintendo-switch, ios]
genres: [platformer, puzzle]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2016-07-07
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/304430/header.jpg
published_by: /domains/games/orgs/playdead
wikidata_id: Q24576834
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium, platformer, puzzle]
observations:
  - id: inside:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans INSIDE."
    evidence:
      - source_url: https://store.steampowered.com/app/304430/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/304430/
        quote: "Vérification Steam Storefront API (AppID 304430) [coffre-aleatoire -> not_observed] sur inside (INSIDE) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: inside:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans INSIDE."
    evidence:
      - source_url: https://store.steampowered.com/app/304430/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/304430/
        quote: "Vérification Steam Storefront API (AppID 304430) [monnaie-intermediaire -> not_observed] sur inside (INSIDE) : absence de devise virtuelle payante en paquets."
  - id: inside:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans INSIDE."
    evidence:
      - source_url: https://store.steampowered.com/app/304430/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/304430/
        quote: "Vérification Steam Storefront API (AppID 304430) [passe-saisonnier-expirant -> not_observed] sur inside (INSIDE) : aucun battle pass expirant payant."
  - id: inside:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans INSIDE."
    evidence:
      - source_url: https://store.steampowered.com/app/304430/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/304430/
        quote: "Vérification Steam Storefront API (AppID 304430) [fausse-urgence -> not_observed] sur inside (INSIDE) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: inside:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans INSIDE."
    evidence:
      - source_url: https://store.steampowered.com/app/304430/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/304430/
        quote: "Vérification Steam Storefront API (AppID 304430) [avantage-competitif-payant -> not_observed] sur inside (INSIDE) : équité de progression sans avantage pay-to-win."
  - id: inside:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans INSIDE."
    evidence:
      - source_url: https://store.steampowered.com/app/304430/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/304430/
        quote: "Vérification Steam Storefront API (AppID 304430) [systeme-energie -> not_observed] sur inside (INSIDE) : temps de jeu illimité sans jauge d'endurance."
  - id: inside:obs-horreur-01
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
      - source_url: https://store.steampowered.com/app/304430/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/304430/
        quote: "Vérification thématique [horreur -> observed] sur inside (INSIDE) : œuvre d'horreur / survival horror ou d'horreur psychologique attestée."
---



# INSIDE

Chef-d'œuvre narratif et sombre d'ambiance et d'énigmes signé Playdead.
