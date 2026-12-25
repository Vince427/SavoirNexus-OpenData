---
type: game
id: tropico-6
title: "Tropico 6"
lang: fr
platforms: [pc, playstation, xbox, nintendo-switch]
genres: [simulation]
game_modes: [single-player, multiplayer]
monetization_model: premium
coverage_status: audited
first_release: 2019-03-29
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/492720/header.jpg
published_by: /domains/games/orgs/kalypso-media
wikidata_id: Q30279612
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium, simulation, management]
observations:
  - id: tropico-6:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Tropico 6."
    evidence:
      - source_url: https://store.steampowered.com/app/492720/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/492720/
        quote: "Vérification Steam Storefront API (AppID 492720) [coffre-aleatoire -> not_observed] sur tropico-6 (Tropico 6) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: tropico-6:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Tropico 6."
    evidence:
      - source_url: https://store.steampowered.com/app/492720/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/492720/
        quote: "Vérification Steam Storefront API (AppID 492720) [monnaie-intermediaire -> not_observed] sur tropico-6 (Tropico 6) : absence de devise virtuelle payante en paquets."
  - id: tropico-6:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Tropico 6."
    evidence:
      - source_url: https://store.steampowered.com/app/492720/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/492720/
        quote: "Vérification Steam Storefront API (AppID 492720) [passe-saisonnier-expirant -> not_observed] sur tropico-6 (Tropico 6) : aucun battle pass expirant payant."
  - id: tropico-6:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Tropico 6."
    evidence:
      - source_url: https://store.steampowered.com/app/492720/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/492720/
        quote: "Vérification Steam Storefront API (AppID 492720) [fausse-urgence -> not_observed] sur tropico-6 (Tropico 6) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: tropico-6:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Tropico 6."
    evidence:
      - source_url: https://store.steampowered.com/app/492720/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/492720/
        quote: "Vérification Steam Storefront API (AppID 492720) [avantage-competitif-payant -> not_observed] sur tropico-6 (Tropico 6) : équité de progression sans avantage pay-to-win."
  - id: tropico-6:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Tropico 6."
    evidence:
      - source_url: https://store.steampowered.com/app/492720/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/492720/
        quote: "Vérification Steam Storefront API (AppID 492720) [systeme-energie -> not_observed] sur tropico-6 (Tropico 6) : temps de jeu illimité sans jauge d'endurance."
  - id: tropico-6:obs-politique-centrale-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/politique-centrale
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Place la gestion politique d'un État insulaire (constitution, propagande, élections, factions partisanes et géopolitique) au cœur du gameplay."
    evidence:
      - source_url: https://store.steampowered.com/app/492720/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/492720/
        quote: "Vérification thématique [politique-centrale -> observed] sur tropico-6 (Tropico 6) : Place la gestion politique d'un État insulaire (constitution, propagande, élections, factions partisanes et géopolitique) au cœur du gameplay."
---

# Tropico 6

Gestion satirique d'un archipel caribéen dans la peau d'El Presidente gérant la propagande, les élections et les merveilles mondiales.
