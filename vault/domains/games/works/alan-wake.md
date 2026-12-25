---
type: game
id: alan-wake
title: "Alan Wake"
lang: fr
platforms: [pc, xbox]
genres: [action, adventure, horror]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2012-02-16
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/108710/header.jpg
published_by: /domains/games/orgs/remedy-entertainment
wikidata_id: Q575505
developer: "Remedy Entertainment"
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium, action, adventure, horror]
observations:
  - id: alan-wake:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Alan Wake."
    evidence:
      - source_url: https://store.steampowered.com/app/108710/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/108710/
        quote: "Vérification Steam Storefront API (AppID 108710) [coffre-aleatoire -> not_observed] sur alan-wake (Alan Wake) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: alan-wake:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Alan Wake."
    evidence:
      - source_url: https://store.steampowered.com/app/108710/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/108710/
        quote: "Vérification Steam Storefront API (AppID 108710) [monnaie-intermediaire -> not_observed] sur alan-wake (Alan Wake) : absence de devise virtuelle payante en paquets."
  - id: alan-wake:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Alan Wake."
    evidence:
      - source_url: https://store.steampowered.com/app/108710/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/108710/
        quote: "Vérification Steam Storefront API (AppID 108710) [passe-saisonnier-expirant -> not_observed] sur alan-wake (Alan Wake) : aucun battle pass expirant payant."
  - id: alan-wake:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Alan Wake."
    evidence:
      - source_url: https://store.steampowered.com/app/108710/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/108710/
        quote: "Vérification Steam Storefront API (AppID 108710) [fausse-urgence -> not_observed] sur alan-wake (Alan Wake) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: alan-wake:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Alan Wake."
    evidence:
      - source_url: https://store.steampowered.com/app/108710/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/108710/
        quote: "Vérification Steam Storefront API (AppID 108710) [avantage-competitif-payant -> not_observed] sur alan-wake (Alan Wake) : équité de progression sans avantage pay-to-win."
  - id: alan-wake:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Alan Wake."
    evidence:
      - source_url: https://store.steampowered.com/app/108710/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/108710/
        quote: "Vérification Steam Storefront API (AppID 108710) [systeme-energie -> not_observed] sur alan-wake (Alan Wake) : temps de jeu illimité sans jauge d'endurance."
  - id: alan-wake:obs-horreur-01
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
      - source_url: https://store.steampowered.com/app/108710/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/108710/
        quote: "Vérification thématique [horreur -> observed] sur alan-wake (Alan Wake) : œuvre d'horreur / survival horror ou d'horreur psychologique attestée."
---

# Alan Wake

Thriller psychologique épisodique mettant en scène un écrivain traqué par les ténèbres de Bright Falls.
