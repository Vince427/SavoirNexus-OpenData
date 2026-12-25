---
type: game
id: little-nightmares
title: "Little Nightmares"
lang: fr
platforms: [pc, playstation, xbox, nintendo-switch, ios, android]
genres: [platformer, horror, puzzle]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2017-04-28
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/424840/header.jpg
published_by: /domains/games/orgs/bandai-namco
wikidata_id: Q28861509
developer: "Tarsier Studios"
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium, platformer, horror, puzzle]
observations:
  - id: little-nightmares:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Little Nightmares."
    evidence:
      - source_url: https://store.steampowered.com/app/424840/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/424840/
        quote: "Vérification Steam Storefront API (AppID 424840) [coffre-aleatoire -> not_observed] sur little-nightmares (Little Nightmares) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: little-nightmares:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Little Nightmares."
    evidence:
      - source_url: https://store.steampowered.com/app/424840/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/424840/
        quote: "Vérification Steam Storefront API (AppID 424840) [monnaie-intermediaire -> not_observed] sur little-nightmares (Little Nightmares) : absence de devise virtuelle payante en paquets."
  - id: little-nightmares:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Little Nightmares."
    evidence:
      - source_url: https://store.steampowered.com/app/424840/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/424840/
        quote: "Vérification Steam Storefront API (AppID 424840) [passe-saisonnier-expirant -> not_observed] sur little-nightmares (Little Nightmares) : aucun battle pass expirant payant."
  - id: little-nightmares:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Little Nightmares."
    evidence:
      - source_url: https://store.steampowered.com/app/424840/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/424840/
        quote: "Vérification Steam Storefront API (AppID 424840) [fausse-urgence -> not_observed] sur little-nightmares (Little Nightmares) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: little-nightmares:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Little Nightmares."
    evidence:
      - source_url: https://store.steampowered.com/app/424840/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/424840/
        quote: "Vérification Steam Storefront API (AppID 424840) [avantage-competitif-payant -> not_observed] sur little-nightmares (Little Nightmares) : équité de progression sans avantage pay-to-win."
  - id: little-nightmares:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Little Nightmares."
    evidence:
      - source_url: https://store.steampowered.com/app/424840/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/424840/
        quote: "Vérification Steam Storefront API (AppID 424840) [systeme-energie -> not_observed] sur little-nightmares (Little Nightmares) : temps de jeu illimité sans jauge d'endurance."
  - id: little-nightmares:obs-horreur-01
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
      - source_url: https://store.steampowered.com/app/424840/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/424840/
        quote: "Vérification thématique [horreur -> observed] sur little-nightmares (Little Nightmares) : œuvre d'horreur / survival horror ou d'horreur psychologique attestée."
---

# Little Nightmares

Conte sombre et poétique confrontant la petite Six aux cauchemars de l'enfance dans l'Antre.
