---
type: game
id: jusant
title: "Jusant"
lang: fr
platforms: [pc, playstation, xbox]
genres: [adventure]
game_modes: [single-player]
monetization_model: premium
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1977170/header.jpg
coverage_status: audited
first_release: 2023-10-31
published_by: /domains/games/orgs/dontnod-entertainment
tags: [jeu, premium, adventure]
observations:
  - id: jusant:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Jusant."
    evidence:
      - source_url: https://store.steampowered.com/app/1977170/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1977170/
        quote: "Vérification Steam Storefront API (AppID 1977170) [coffre-aleatoire -> not_observed] sur jusant (Jusant) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: jusant:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Jusant."
    evidence:
      - source_url: https://store.steampowered.com/app/1977170/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1977170/
        quote: "Vérification Steam Storefront API (AppID 1977170) [monnaie-intermediaire -> not_observed] sur jusant (Jusant) : absence de devise virtuelle payante en paquets."
  - id: jusant:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Jusant."
    evidence:
      - source_url: https://store.steampowered.com/app/1977170/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1977170/
        quote: "Vérification Steam Storefront API (AppID 1977170) [passe-saisonnier-expirant -> not_observed] sur jusant (Jusant) : aucun battle pass expirant payant."
  - id: jusant:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Jusant."
    evidence:
      - source_url: https://store.steampowered.com/app/1977170/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1977170/
        quote: "Vérification Steam Storefront API (AppID 1977170) [fausse-urgence -> not_observed] sur jusant (Jusant) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: jusant:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Jusant."
    evidence:
      - source_url: https://store.steampowered.com/app/1977170/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1977170/
        quote: "Vérification Steam Storefront API (AppID 1977170) [avantage-competitif-payant -> not_observed] sur jusant (Jusant) : équité de progression sans avantage pay-to-win."
  - id: jusant:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Jusant."
    evidence:
      - source_url: https://store.steampowered.com/app/1977170/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1977170/
        quote: "Vérification Steam Storefront API (AppID 1977170) [systeme-energie -> not_observed] sur jusant (Jusant) : temps de jeu illimité sans jauge d'endurance."
---

# Jusant

Jeu d'escalade méditatif et poétique gravissant une tour colossale dans un monde privé d'eau.
