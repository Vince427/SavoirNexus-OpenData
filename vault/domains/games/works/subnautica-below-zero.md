---
type: game
id: subnautica-below-zero
title: "Subnautica: Below Zero"
lang: fr
platforms: [pc, playstation, xbox, nintendo-switch]
genres: [adventure, survival]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2021-05-14
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/848450/header.jpg
published_by: /domains/games/orgs/unknown-worlds
wikidata_id: Q56306560
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium, adventure, survival]
observations:
  - id: subnautica-below-zero:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Subnautica: Below Zero."
    evidence:
      - source_url: https://store.steampowered.com/app/848450/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/848450/
        quote: "Vérification Steam Storefront API (AppID 848450) [coffre-aleatoire -> not_observed] sur subnautica-below-zero (Subnautica: Below Zero) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: subnautica-below-zero:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Subnautica: Below Zero."
    evidence:
      - source_url: https://store.steampowered.com/app/848450/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/848450/
        quote: "Vérification Steam Storefront API (AppID 848450) [monnaie-intermediaire -> not_observed] sur subnautica-below-zero (Subnautica: Below Zero) : absence de devise virtuelle payante en paquets."
  - id: subnautica-below-zero:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Subnautica: Below Zero."
    evidence:
      - source_url: https://store.steampowered.com/app/848450/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/848450/
        quote: "Vérification Steam Storefront API (AppID 848450) [passe-saisonnier-expirant -> not_observed] sur subnautica-below-zero (Subnautica: Below Zero) : aucun battle pass expirant payant."
  - id: subnautica-below-zero:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Subnautica: Below Zero."
    evidence:
      - source_url: https://store.steampowered.com/app/848450/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/848450/
        quote: "Vérification Steam Storefront API (AppID 848450) [fausse-urgence -> not_observed] sur subnautica-below-zero (Subnautica: Below Zero) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: subnautica-below-zero:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Subnautica: Below Zero."
    evidence:
      - source_url: https://store.steampowered.com/app/848450/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/848450/
        quote: "Vérification Steam Storefront API (AppID 848450) [avantage-competitif-payant -> not_observed] sur subnautica-below-zero (Subnautica: Below Zero) : équité de progression sans avantage pay-to-win."
  - id: subnautica-below-zero:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Subnautica: Below Zero."
    evidence:
      - source_url: https://store.steampowered.com/app/848450/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/848450/
        quote: "Vérification Steam Storefront API (AppID 848450) [systeme-energie -> not_observed] sur subnautica-below-zero (Subnautica: Below Zero) : temps de jeu illimité sans jauge d'endurance."
---

# Subnautica: Below Zero

Aventure sous-marine glaciaire sur la planète 4546B prolongeant l'univers de Subnautica.
