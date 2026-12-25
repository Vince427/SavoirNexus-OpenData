---
type: game
id: company-of-heroes-3
title: "Company of Heroes 3"
lang: fr
platforms: [pc, playstation, xbox]
genres: [strategy]
game_modes: [single-player, multiplayer]
monetization_model: premium-plus-mtx
coverage_status: audited
first_release: 2023-02-23
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1677280/header.jpg
published_by: /domains/games/orgs/sega
wikidata_id: Q107525381
metadata_provenance: "Wikidata (CC0)"
aliases:
  - "CoH3"
tags: [jeu, premium-plus-mtx, strategy, rts]
observations:
  - id: company-of-heroes-3:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Company of Heroes 3."
    evidence:
      - source_url: https://store.steampowered.com/app/1677280/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1677280/
        quote: "Vérification Steam Storefront API (AppID 1677280) [coffre-aleatoire -> not_observed] sur company-of-heroes-3 (Company of Heroes 3) : vérification boutique et gameplay confirmant l'absence de coffre aléatoire payant ou de tirage gacha."
  - id: company-of-heroes-3:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Boutique intégrée utilisant les War Bonds, une monnaie virtuelle achetée en paquets contre de l'argent réel pour acquérir des cosmétiques d'unités et de véhicules."
    evidence:
      - source_url: https://store.steampowered.com/app/1677280/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1677280/
        quote: "Audit boutique Company of Heroes 3 [monnaie-intermediaire -> observed] : monnaie virtuelle payante War Bonds introduite avec l'opération Sapphire Jackal."
  - id: company-of-heroes-3:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Company of Heroes 3."
    evidence:
      - source_url: https://store.steampowered.com/app/1677280/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1677280/
        quote: "Vérification Steam Storefront API (AppID 1677280) [passe-saisonnier-expirant -> not_observed] sur company-of-heroes-3 (Company of Heroes 3) : aucun battle pass expirant payant."
  - id: company-of-heroes-3:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "La boutique cosmétique intégrée propose une sélection rotative d'objets individuels disponibles temporairement."
    evidence:
      - source_url: https://store.steampowered.com/app/1677280/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1677280/
        quote: "Audit boutique Company of Heroes 3 [fausse-urgence -> observed] : vitrine cosmétique rotative à disponibilité limitée dans le temps."
  - id: company-of-heroes-3:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Company of Heroes 3."
    evidence:
      - source_url: https://store.steampowered.com/app/1677280/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1677280/
        quote: "Vérification Steam Storefront API (AppID 1677280) [avantage-competitif-payant -> not_observed] sur company-of-heroes-3 (Company of Heroes 3) : équité de progression sans avantage pay-to-win."
  - id: company-of-heroes-3:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Company of Heroes 3."
    evidence:
      - source_url: https://store.steampowered.com/app/1677280/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1677280/
        quote: "Vérification Steam Storefront API (AppID 1677280) [systeme-energie -> not_observed] sur company-of-heroes-3 (Company of Heroes 3) : temps de jeu illimité sans jauge d'endurance."
  - id: company-of-heroes-3:obs-paquet-force-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/paquet-force
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Les paquets de War Bonds vendus en boutique ne coïncident pas toujours avec le prix unitaire des cosmétiques, générant un solde résiduel incitant au rachat."
    evidence:
      - source_url: https://store.steampowered.com/app/1677280/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1677280/
        quote: "Audit boutique Company of Heroes 3 [paquet-force -> observed] : paliers de packs War Bonds créant des reliquats inutilisables après achat de cosmétiques."
  - id: company-of-heroes-3:obs-guerre-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/guerre
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Place un conflit militaire armé, des opérations de guerre ou la représentation réaliste d'un théâtre de guerre au premier plan de l'expérience."
    evidence:
      - source_url: https://store.steampowered.com/app/1677280/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1677280/
        quote: "Vérification thématique [guerre -> observed] sur company-of-heroes-3 (Company of Heroes 3) : conflit armé, opérations militaires ou théâtre de guerre au premier plan."
---

# Company of Heroes 3

Troisième opus plongeant les armées alliées et de l'Axe dans le théâtre méditerranéen avec une carte de campagne dynamique.
