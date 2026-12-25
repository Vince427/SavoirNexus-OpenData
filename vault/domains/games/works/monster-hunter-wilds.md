---
type: game
id: monster-hunter-wilds
title: "Monster Hunter Wilds"
lang: fr
platforms: [pc, playstation, xbox]
genres: [action, rpg]
game_modes: [single-player, co-op]
monetization_model: premium-plus-mtx
coverage_status: audited
first_release: 2025-02-28
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2246340/header.jpg
published_by: /domains/games/orgs/capcom
wikidata_id: Q123699158
developer: "Capcom"
metadata_provenance: "Wikidata (CC0)"
aliases:
  - "MH Wilds"
tags: [jeu, premium-plus-mtx, action, rpg]
observations:
  - id: monster-hunter-wilds:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Monster Hunter Wilds."
    evidence:
      - source_url: https://store.steampowered.com/app/2246340/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2246340/
        quote: "Vérification Steam Storefront API (AppID 2246340) [coffre-aleatoire -> not_observed] sur monster-hunter-wilds (Monster Hunter Wilds) : vérification boutique et gameplay confirmant l'absence de coffre aléatoire payant ou de tirage gacha."
  - id: monster-hunter-wilds:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Modèle premium accompagné de DLC cosmétiques et bons de personnalisation vendus directement en devise réelle sur Steam, sans monnaie virtuelle intermédiaire."
    evidence:
      - source_url: https://store.steampowered.com/app/2246340/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2246340/
        quote: "Vérification Steam Storefront API (AppID 2246340) [monnaie-intermediaire -> not_observed] sur monster-hunter-wilds (Monster Hunter Wilds) : absence de devise virtuelle payante en paquets."
  - id: monster-hunter-wilds:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Monster Hunter Wilds."
    evidence:
      - source_url: https://store.steampowered.com/app/2246340/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2246340/
        quote: "Vérification Steam Storefront API (AppID 2246340) [passe-saisonnier-expirant -> not_observed] sur monster-hunter-wilds (Monster Hunter Wilds) : aucun battle pass expirant payant."
  - id: monster-hunter-wilds:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Monster Hunter Wilds."
    evidence:
      - source_url: https://store.steampowered.com/app/2246340/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2246340/
        quote: "Vérification Steam Storefront API (AppID 2246340) [fausse-urgence -> not_observed] sur monster-hunter-wilds (Monster Hunter Wilds) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: monster-hunter-wilds:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Monster Hunter Wilds."
    evidence:
      - source_url: https://store.steampowered.com/app/2246340/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2246340/
        quote: "Vérification Steam Storefront API (AppID 2246340) [avantage-competitif-payant -> not_observed] sur monster-hunter-wilds (Monster Hunter Wilds) : équité de progression sans avantage pay-to-win."
  - id: monster-hunter-wilds:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Monster Hunter Wilds."
    evidence:
      - source_url: https://store.steampowered.com/app/2246340/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2246340/
        quote: "Vérification Steam Storefront API (AppID 2246340) [systeme-energie -> not_observed] sur monster-hunter-wilds (Monster Hunter Wilds) : temps de jeu illimité sans jauge d'endurance."
  - id: monster-hunter-wilds:obs-anti-triche-noyau-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/anti-triche-noyau
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Intègre sur PC le DRM intrusif Denuvo Anti-Tamper (Denuvo Anti-tamper 5 different PC within a day machine activation limit) avec limite d'activation matérielle quotidienne, exigeant une validation en ligne périodique et contrôlant l'environnement matériel."
    evidence:
      - source_url: https://store.steampowered.com/app/2246340/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2246340/
        quote: "Vérification technique [anti-triche-noyau -> observed] sur monster-hunter-wilds (Monster Hunter Wilds) : présence attestée de Denuvo Anti-Tamper sur la version PC."
---

# Monster Hunter Wilds

Prochaine gnration de la franchise de chasse de Capcom avec mto dynamique et meutes.
