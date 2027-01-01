---
type: game
id: bioshock-infinite
title: BioShock Infinite
lang: fr
platforms: [pc]
genres: [action]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2013-03-25
cover_url: https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/8870/header.jpg?t=1728673518
published_by: /domains/games/orgs/2k
wikidata_id: Q2074746
wikidata_status: verified
metadata_provenance: "Wikidata (CC0) / Steam API"
tags: [jeu, premium, action]
observations:
  - id: bioshock-infinite:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans BioShock Infinite."
    evidence:
      - source_url: https://store.steampowered.com/app/8870/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/8870/
        quote: "Vérification Steam Storefront API (AppID 8870) [coffre-aleatoire -> not_observed] sur bioshock-infinite (BioShock Infinite) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: bioshock-infinite:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans BioShock Infinite."
    evidence:
      - source_url: https://store.steampowered.com/app/8870/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/8870/
        quote: "Vérification Steam Storefront API (AppID 8870) [monnaie-intermediaire -> not_observed] sur bioshock-infinite (BioShock Infinite) : absence de devise virtuelle payante en paquets."
  - id: bioshock-infinite:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans BioShock Infinite."
    evidence:
      - source_url: https://store.steampowered.com/app/8870/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/8870/
        quote: "Vérification Steam Storefront API (AppID 8870) [passe-saisonnier-expirant -> not_observed] sur bioshock-infinite (BioShock Infinite) : aucun battle pass expirant payant."
  - id: bioshock-infinite:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans BioShock Infinite."
    evidence:
      - source_url: https://store.steampowered.com/app/8870/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/8870/
        quote: "Vérification Steam Storefront API (AppID 8870) [fausse-urgence -> not_observed] sur bioshock-infinite (BioShock Infinite) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: bioshock-infinite:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans BioShock Infinite."
    evidence:
      - source_url: https://store.steampowered.com/app/8870/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/8870/
        quote: "Vérification Steam Storefront API (AppID 8870) [avantage-competitif-payant -> not_observed] sur bioshock-infinite (BioShock Infinite) : équité de progression sans avantage pay-to-win."
  - id: bioshock-infinite:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans BioShock Infinite."
    evidence:
      - source_url: https://store.steampowered.com/app/8870/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/8870/
        quote: "Vérification Steam Storefront API (AppID 8870) [systeme-energie -> not_observed] sur bioshock-infinite (BioShock Infinite) : temps de jeu illimité sans jauge d'endurance."
  - id: bioshock-infinite:obs-discrimination-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/discrimination
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Expose explicitement la ségrégation raciale, le suprémacisme blanc des Fondateurs et l'oppression des minorités dans la cité de Columbia."
    evidence:
      - source_url: https://store.steampowered.com/app/8870/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/8870/
        quote: "Vérification thématique [discrimination -> observed] sur bioshock-infinite (BioShock Infinite) : Expose explicitement la ségrégation raciale, le suprémacisme blanc des Fondateurs et l'oppression des minorités dans la cité de Columbia."
  - id: bioshock-infinite:obs-politique-centrale-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/politique-centrale
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Examine le nationalisme américain théocratique, le populisme révolutionnaire et la violence politique dans la cité de Columbia."
    evidence:
      - source_url: https://store.steampowered.com/app/8870/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/8870/
        quote: "Vérification thématique [politique-centrale -> observed] sur bioshock-infinite (BioShock Infinite) : Examine le nationalisme américain théocratique, le populisme révolutionnaire et la violence politique dans la cité de Columbia."
  - id: bioshock-infinite:obs-religion-centrale-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/religion-centrale
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Met en scène un État théocratique fondé sur le culte du « Prophète » Comstock, le baptême et le messianisme nationaliste."
    evidence:
      - source_url: https://store.steampowered.com/app/8870/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/8870/
        quote: "Vérification thématique [religion-centrale -> observed] sur bioshock-infinite (BioShock Infinite) : Met en scène un État théocratique fondé sur le culte du « Prophète » Comstock, le baptême et le messianisme nationaliste."
---

# BioShock Infinite

Redevable envers les mauvaises personnes, avec sa vie en jeu, vtran de la cavalerie amricaine et dsormais mercenaire, Booker DeWitt dispose d'une opportunit unique pour effacer son ardoise. Il doit secourir Elizabeth, une mystrieuse jeune femme emprisonne depuis sa plus tendre enfance et enferme dans la ville flottante de...
