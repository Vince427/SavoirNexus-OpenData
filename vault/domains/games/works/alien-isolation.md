---
type: game
id: alien-isolation
title: "Alien: Isolation"
lang: fr
platforms: [pc, playstation, xbox, nintendo-switch, ios, android]
genres: [horror, survival, action]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2014-10-07
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/214490/header.jpg
published_by: /domains/games/orgs/sega
wikidata_id: Q15613735
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium, horror, survival, action]
observations:
  - id: alien-isolation:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Alien: Isolation."
    evidence:
      - source_url: https://store.steampowered.com/app/214490/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/214490/
        quote: "Vérification Steam Storefront API (AppID 214490) [coffre-aleatoire -> not_observed] sur alien-isolation (Alien: Isolation) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: alien-isolation:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Alien: Isolation."
    evidence:
      - source_url: https://store.steampowered.com/app/214490/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/214490/
        quote: "Vérification Steam Storefront API (AppID 214490) [monnaie-intermediaire -> not_observed] sur alien-isolation (Alien: Isolation) : absence de devise virtuelle payante en paquets."
  - id: alien-isolation:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Alien: Isolation."
    evidence:
      - source_url: https://store.steampowered.com/app/214490/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/214490/
        quote: "Vérification Steam Storefront API (AppID 214490) [passe-saisonnier-expirant -> not_observed] sur alien-isolation (Alien: Isolation) : aucun battle pass expirant payant."
  - id: alien-isolation:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Alien: Isolation."
    evidence:
      - source_url: https://store.steampowered.com/app/214490/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/214490/
        quote: "Vérification Steam Storefront API (AppID 214490) [fausse-urgence -> not_observed] sur alien-isolation (Alien: Isolation) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: alien-isolation:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Alien: Isolation."
    evidence:
      - source_url: https://store.steampowered.com/app/214490/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/214490/
        quote: "Vérification Steam Storefront API (AppID 214490) [avantage-competitif-payant -> not_observed] sur alien-isolation (Alien: Isolation) : équité de progression sans avantage pay-to-win."
  - id: alien-isolation:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Alien: Isolation."
    evidence:
      - source_url: https://store.steampowered.com/app/214490/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/214490/
        quote: "Vérification Steam Storefront API (AppID 214490) [systeme-energie -> not_observed] sur alien-isolation (Alien: Isolation) : temps de jeu illimité sans jauge d'endurance."
  - id: alien-isolation:obs-horreur-01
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
      - source_url: https://store.steampowered.com/app/214490/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/214490/
        quote: "Vérification thématique [horreur -> observed] sur alien-isolation (Alien: Isolation) : œuvre d'horreur / survival horror ou d'horreur psychologique attestée."
---

# Alien: Isolation

Jeu de survie angoissant à bord de la station Sébastopol face à un Xénomorphe implacable.
