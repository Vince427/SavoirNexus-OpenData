---
type: game
id: metaphor-refantazio
title: "Metaphor: ReFantazio"
lang: fr
platforms: [pc, playstation, xbox]
genres: [rpg]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2024-10-11
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2679460/header.jpg
published_by: /domains/games/orgs/sega
wikidata_id: Q119362054
developer: "Atlus, Studio Zero"
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium, rpg]
observations:
  - id: metaphor-refantazio:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Metaphor: ReFantazio."
    evidence:
      - source_url: https://store.steampowered.com/app/2679460/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2679460/
        quote: "Vérification Steam Storefront API (AppID 2679460) [coffre-aleatoire -> not_observed] sur metaphor-refantazio (Metaphor: ReFantazio) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: metaphor-refantazio:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Metaphor: ReFantazio."
    evidence:
      - source_url: https://store.steampowered.com/app/2679460/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2679460/
        quote: "Vérification Steam Storefront API (AppID 2679460) [monnaie-intermediaire -> not_observed] sur metaphor-refantazio (Metaphor: ReFantazio) : absence de devise virtuelle payante en paquets."
  - id: metaphor-refantazio:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Metaphor: ReFantazio."
    evidence:
      - source_url: https://store.steampowered.com/app/2679460/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2679460/
        quote: "Vérification Steam Storefront API (AppID 2679460) [passe-saisonnier-expirant -> not_observed] sur metaphor-refantazio (Metaphor: ReFantazio) : aucun battle pass expirant payant."
  - id: metaphor-refantazio:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Metaphor: ReFantazio."
    evidence:
      - source_url: https://store.steampowered.com/app/2679460/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2679460/
        quote: "Vérification Steam Storefront API (AppID 2679460) [fausse-urgence -> not_observed] sur metaphor-refantazio (Metaphor: ReFantazio) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: metaphor-refantazio:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Metaphor: ReFantazio."
    evidence:
      - source_url: https://store.steampowered.com/app/2679460/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2679460/
        quote: "Vérification Steam Storefront API (AppID 2679460) [avantage-competitif-payant -> not_observed] sur metaphor-refantazio (Metaphor: ReFantazio) : équité de progression sans avantage pay-to-win."
  - id: metaphor-refantazio:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Metaphor: ReFantazio."
    evidence:
      - source_url: https://store.steampowered.com/app/2679460/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2679460/
        quote: "Vérification Steam Storefront API (AppID 2679460) [systeme-energie -> not_observed] sur metaphor-refantazio (Metaphor: ReFantazio) : temps de jeu illimité sans jauge d'endurance."
  - id: metaphor-refantazio:obs-discrimination-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/discrimination
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Bâtit toute sa trame narrative sur le racisme tribal systémique, l'apartheid social et les persécutions de castes en Euchronie."
    evidence:
      - source_url: https://store.steampowered.com/app/2679460/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2679460/
        quote: "Vérification thématique [discrimination -> observed] sur metaphor-refantazio (Metaphor: ReFantazio) : Bâtit toute sa trame narrative sur le racisme tribal systémique, l'apartheid social et les persécutions de castes en Euchronie."
  - id: metaphor-refantazio:obs-politique-centrale-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/politique-centrale
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Place littéralement une campagne électorale royale, les débats populistes et la refondation politique au centre du jeu."
    evidence:
      - source_url: https://store.steampowered.com/app/2679460/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2679460/
        quote: "Vérification thématique [politique-centrale -> observed] sur metaphor-refantazio (Metaphor: ReFantazio) : Place littéralement une campagne électorale royale, les débats populistes et la refondation politique au centre du jeu."
---

# Metaphor: ReFantazio

RPG fantastique d'Atlus o le protagoniste voyage dans un royaume divis pour le trne.
