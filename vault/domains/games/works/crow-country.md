---
type: game
id: crow-country
title: "Crow Country"
lang: fr
platforms: [pc, playstation, xbox, nintendo-switch]
genres: [horror, survival]
game_modes: [single-player]
monetization_model: premium
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1996010/header.jpg
coverage_status: audited
first_release: 2024-05-09
published_by: /domains/games/orgs/sfb-games
tags: [jeu, premium, horror, survival]
observations:
  - id: crow-country:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Crow Country."
    evidence:
      - source_url: https://store.steampowered.com/app/1996010/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1996010/
        quote: "Vérification Steam Storefront API (AppID 1996010) [coffre-aleatoire -> not_observed] sur crow-country (Crow Country) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: crow-country:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Crow Country."
    evidence:
      - source_url: https://store.steampowered.com/app/1996010/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1996010/
        quote: "Vérification Steam Storefront API (AppID 1996010) [monnaie-intermediaire -> not_observed] sur crow-country (Crow Country) : absence de devise virtuelle payante en paquets."
  - id: crow-country:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Crow Country."
    evidence:
      - source_url: https://store.steampowered.com/app/1996010/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1996010/
        quote: "Vérification Steam Storefront API (AppID 1996010) [passe-saisonnier-expirant -> not_observed] sur crow-country (Crow Country) : aucun battle pass expirant payant."
  - id: crow-country:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Crow Country."
    evidence:
      - source_url: https://store.steampowered.com/app/1996010/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1996010/
        quote: "Vérification Steam Storefront API (AppID 1996010) [fausse-urgence -> not_observed] sur crow-country (Crow Country) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: crow-country:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Crow Country."
    evidence:
      - source_url: https://store.steampowered.com/app/1996010/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1996010/
        quote: "Vérification Steam Storefront API (AppID 1996010) [avantage-competitif-payant -> not_observed] sur crow-country (Crow Country) : équité de progression sans avantage pay-to-win."
  - id: crow-country:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Crow Country."
    evidence:
      - source_url: https://store.steampowered.com/app/1996010/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1996010/
        quote: "Vérification Steam Storefront API (AppID 1996010) [systeme-energie -> not_observed] sur crow-country (Crow Country) : temps de jeu illimité sans jauge d'endurance."
  - id: crow-country:obs-violence-graphique-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/violence-graphique
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Dépeint des scènes explicites de violence sanglante, blessures graves ou démembrements (descripteur de contenu Steam n° 2 : Violence fréquente ou gore)."
    evidence:
      - source_url: https://store.steampowered.com/app/1996010/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1996010/
        quote: "Vérification Steam content_descriptors [id=2 Frequent Violence or Gore] sur crow-country (Crow Country) : violence graphique et gore explicites déclarés."
  - id: crow-country:obs-horreur-01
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
      - source_url: https://store.steampowered.com/app/1996010/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1996010/
        quote: "Vérification thématique [horreur -> observed] sur crow-country (Crow Country) : œuvre d'horreur / survival horror ou d'horreur psychologique attestée."
---

# Crow Country

Survival horror hommage à l'ère PlayStation 1 situé dans un parc d'attractions désaffecté en 1990.
