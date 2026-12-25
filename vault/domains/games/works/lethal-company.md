---
type: game
id: lethal-company
title: Lethal Company
lang: fr
platforms: [pc]
genres: [action, adventure]
game_modes: [single-player, multiplayer, co-op]
monetization_model: premium
publication_status: early-access
coverage_status: audited
first_release: 2023-10-23
cover_url: https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1966720/header.jpg?t=1775380053
published_by: /domains/games/orgs/zeekerss
wikidata_id: Q123534898
wikidata_status: verified
metadata_provenance: "Wikidata (CC0) / Steam API"
tags: [jeu, premium, action, adventure]
observations:
  - id: lethal-company:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Lethal Company."
    evidence:
      - source_url: https://store.steampowered.com/app/1966720/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1966720/
        quote: "Vérification Steam Storefront API (AppID 1966720) [coffre-aleatoire -> not_observed] sur lethal-company (Lethal Company) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: lethal-company:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Lethal Company."
    evidence:
      - source_url: https://store.steampowered.com/app/1966720/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1966720/
        quote: "Vérification Steam Storefront API (AppID 1966720) [monnaie-intermediaire -> not_observed] sur lethal-company (Lethal Company) : absence de devise virtuelle payante en paquets."
  - id: lethal-company:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Lethal Company."
    evidence:
      - source_url: https://store.steampowered.com/app/1966720/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1966720/
        quote: "Vérification Steam Storefront API (AppID 1966720) [passe-saisonnier-expirant -> not_observed] sur lethal-company (Lethal Company) : aucun battle pass expirant payant."
  - id: lethal-company:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Lethal Company."
    evidence:
      - source_url: https://store.steampowered.com/app/1966720/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1966720/
        quote: "Vérification Steam Storefront API (AppID 1966720) [fausse-urgence -> not_observed] sur lethal-company (Lethal Company) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: lethal-company:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Lethal Company."
    evidence:
      - source_url: https://store.steampowered.com/app/1966720/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1966720/
        quote: "Vérification Steam Storefront API (AppID 1966720) [avantage-competitif-payant -> not_observed] sur lethal-company (Lethal Company) : équité de progression sans avantage pay-to-win."
  - id: lethal-company:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Lethal Company."
    evidence:
      - source_url: https://store.steampowered.com/app/1966720/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1966720/
        quote: "Vérification Steam Storefront API (AppID 1966720) [systeme-energie -> not_observed] sur lethal-company (Lethal Company) : temps de jeu illimité sans jauge d'endurance."
  - id: lethal-company:obs-horreur-01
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
      - source_url: https://store.steampowered.com/app/1966720/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1966720/
        quote: "Vérification thématique [horreur -> observed] sur lethal-company (Lethal Company) : œuvre d'horreur / survival horror ou d'horreur psychologique attestée."
---

# Lethal Company

A co-op horror about scavenging at abandoned moons to sell scrap to the Company.
