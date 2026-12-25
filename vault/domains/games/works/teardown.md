---
type: game
id: teardown
title: "Teardown"
lang: fr
platforms: [pc, playstation, xbox]
genres: [action, puzzle, simulation]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2022-04-21
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1167630/header.jpg
published_by: /domains/games/orgs/tuxedo-labs
wikidata_id: Q101085025
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium, action, puzzle, simulation]
observations:
  - id: teardown:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Teardown."
    evidence:
      - source_url: https://store.steampowered.com/app/1167630/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1167630/
        quote: "Vérification Steam Storefront API (AppID 1167630) [coffre-aleatoire -> not_observed] sur teardown (Teardown) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: teardown:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Teardown."
    evidence:
      - source_url: https://store.steampowered.com/app/1167630/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1167630/
        quote: "Vérification Steam Storefront API (AppID 1167630) [monnaie-intermediaire -> not_observed] sur teardown (Teardown) : absence de devise virtuelle payante en paquets."
  - id: teardown:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Teardown."
    evidence:
      - source_url: https://store.steampowered.com/app/1167630/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1167630/
        quote: "Vérification Steam Storefront API (AppID 1167630) [passe-saisonnier-expirant -> not_observed] sur teardown (Teardown) : aucun battle pass expirant payant."
  - id: teardown:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Teardown."
    evidence:
      - source_url: https://store.steampowered.com/app/1167630/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1167630/
        quote: "Vérification Steam Storefront API (AppID 1167630) [fausse-urgence -> not_observed] sur teardown (Teardown) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: teardown:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Teardown."
    evidence:
      - source_url: https://store.steampowered.com/app/1167630/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1167630/
        quote: "Vérification Steam Storefront API (AppID 1167630) [avantage-competitif-payant -> not_observed] sur teardown (Teardown) : équité de progression sans avantage pay-to-win."
  - id: teardown:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Teardown."
    evidence:
      - source_url: https://store.steampowered.com/app/1167630/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1167630/
        quote: "Vérification Steam Storefront API (AppID 1167630) [systeme-energie -> not_observed] sur teardown (Teardown) : temps de jeu illimité sans jauge d'endurance."
---

# Teardown

Simulateur de braquage et destruction totale entièrement modélisé en voxels physiques destructibles.
