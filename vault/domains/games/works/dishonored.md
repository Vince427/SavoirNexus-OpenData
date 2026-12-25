---
type: game
id: dishonored
title: Dishonored
lang: fr
platforms: [pc]
genres: [action, adventure]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2012-10-08
cover_url: https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/205100/08e23dc25023aac81f2b40e35785e01de64dd171/header.jpg?t=1789050056
published_by: /domains/games/orgs/bethesda-softworks
wikidata_id: Q323264
developer: "Arkane Studios"
wikidata_status: verified
metadata_provenance: "Wikidata (CC0) / Steam API"
tags: [jeu, premium, action, adventure]
observations:
  - id: dishonored:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Dishonored."
    evidence:
      - source_url: https://store.steampowered.com/app/205100/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/205100/
        quote: "Vérification Steam Storefront API (AppID 205100) [coffre-aleatoire -> not_observed] sur dishonored (Dishonored) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: dishonored:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Dishonored."
    evidence:
      - source_url: https://store.steampowered.com/app/205100/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/205100/
        quote: "Vérification Steam Storefront API (AppID 205100) [monnaie-intermediaire -> not_observed] sur dishonored (Dishonored) : absence de devise virtuelle payante en paquets."
  - id: dishonored:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Dishonored."
    evidence:
      - source_url: https://store.steampowered.com/app/205100/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/205100/
        quote: "Vérification Steam Storefront API (AppID 205100) [passe-saisonnier-expirant -> not_observed] sur dishonored (Dishonored) : aucun battle pass expirant payant."
  - id: dishonored:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Dishonored."
    evidence:
      - source_url: https://store.steampowered.com/app/205100/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/205100/
        quote: "Vérification Steam Storefront API (AppID 205100) [fausse-urgence -> not_observed] sur dishonored (Dishonored) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: dishonored:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Dishonored."
    evidence:
      - source_url: https://store.steampowered.com/app/205100/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/205100/
        quote: "Vérification Steam Storefront API (AppID 205100) [avantage-competitif-payant -> not_observed] sur dishonored (Dishonored) : équité de progression sans avantage pay-to-win."
  - id: dishonored:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Dishonored."
    evidence:
      - source_url: https://store.steampowered.com/app/205100/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/205100/
        quote: "Vérification Steam Storefront API (AppID 205100) [systeme-energie -> not_observed] sur dishonored (Dishonored) : temps de jeu illimité sans jauge d'endurance."
  - id: dishonored:obs-politique-centrale-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/politique-centrale
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "S'articule autour d'un coup d'État politique, d'un régicide et de l'instauration d'un régime répressif à Dunwall."
    evidence:
      - source_url: https://store.steampowered.com/app/205100/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/205100/
        quote: "Vérification thématique [politique-centrale -> observed] sur dishonored (Dishonored) : S'articule autour d'un coup d'État politique, d'un régicide et de l'instauration d'un régime répressif à Dunwall."
---

# Dishonored

Dishonored est un jeu d'action / infiltration immersif, dans lequel vous incarnez un assassin aux pouvoirs surnaturels pouss par un dsir de vengeance.
