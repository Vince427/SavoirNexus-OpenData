---
type: game
id: phasmophobia
title: Phasmophobia
lang: fr
platforms: [pc]
genres: [action]
game_modes: [single-player, multiplayer, co-op]
monetization_model: premium
publication_status: early-access
coverage_status: audited
first_release: 2020-09-18
cover_url: https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/739630/c227a2855aba60f3657bc0c3a46515b8c41fb2b6/header.jpg?t=1789487643
published_by: /domains/games/orgs/kinetic-games
wikidata_id: Q100254394
wikidata_status: verified
metadata_provenance: "Wikidata (CC0) / Steam API"
tags: [jeu, premium, action]
observations:
  - id: phasmophobia:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Phasmophobia."
    evidence:
      - source_url: https://store.steampowered.com/app/739630/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/739630/
        quote: "Vérification Steam Storefront API (AppID 739630) [coffre-aleatoire -> not_observed] sur phasmophobia (Phasmophobia) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: phasmophobia:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Phasmophobia."
    evidence:
      - source_url: https://store.steampowered.com/app/739630/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/739630/
        quote: "Vérification Steam Storefront API (AppID 739630) [monnaie-intermediaire -> not_observed] sur phasmophobia (Phasmophobia) : absence de devise virtuelle payante en paquets."
  - id: phasmophobia:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Phasmophobia."
    evidence:
      - source_url: https://store.steampowered.com/app/739630/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/739630/
        quote: "Vérification Steam Storefront API (AppID 739630) [passe-saisonnier-expirant -> not_observed] sur phasmophobia (Phasmophobia) : aucun battle pass expirant payant."
  - id: phasmophobia:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Phasmophobia."
    evidence:
      - source_url: https://store.steampowered.com/app/739630/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/739630/
        quote: "Vérification Steam Storefront API (AppID 739630) [fausse-urgence -> not_observed] sur phasmophobia (Phasmophobia) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: phasmophobia:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Phasmophobia."
    evidence:
      - source_url: https://store.steampowered.com/app/739630/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/739630/
        quote: "Vérification Steam Storefront API (AppID 739630) [avantage-competitif-payant -> not_observed] sur phasmophobia (Phasmophobia) : équité de progression sans avantage pay-to-win."
  - id: phasmophobia:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Phasmophobia."
    evidence:
      - source_url: https://store.steampowered.com/app/739630/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/739630/
        quote: "Vérification Steam Storefront API (AppID 739630) [systeme-energie -> not_observed] sur phasmophobia (Phasmophobia) : temps de jeu illimité sans jauge d'endurance."
  - id: phasmophobia:obs-horreur-01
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
      - source_url: https://store.steampowered.com/app/739630/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/739630/
        quote: "Vérification thématique [horreur -> observed] sur phasmophobia (Phasmophobia) : œuvre d'horreur / survival horror ou d'horreur psychologique attestée."
---

# Phasmophobia

Phasmophobia is a 4 player online co-op psychological horror. Paranormal activity is on the rise and its up to you and your team to use all the ghost-hunting equipment at your disposal in order to gather as much evidence as you can.
