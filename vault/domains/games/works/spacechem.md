---
type: game
id: spacechem
title: "SpaceChem"
lang: fr
platforms: [pc, ios, android]
genres: [puzzle, simulation]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2011-01-01
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/92800/header.jpg
published_by: /domains/games/orgs/zachtronics
wikidata_id: Q3008677
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium, puzzle, simulation]
observations:
  - id: spacechem:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans SpaceChem."
    evidence:
      - source_url: https://store.steampowered.com/app/92800/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/92800/
        quote: "Vérification Steam Storefront API (AppID 92800) [coffre-aleatoire -> not_observed] sur spacechem (SpaceChem) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: spacechem:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans SpaceChem."
    evidence:
      - source_url: https://store.steampowered.com/app/92800/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/92800/
        quote: "Vérification Steam Storefront API (AppID 92800) [monnaie-intermediaire -> not_observed] sur spacechem (SpaceChem) : absence de devise virtuelle payante en paquets."
  - id: spacechem:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans SpaceChem."
    evidence:
      - source_url: https://store.steampowered.com/app/92800/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/92800/
        quote: "Vérification Steam Storefront API (AppID 92800) [passe-saisonnier-expirant -> not_observed] sur spacechem (SpaceChem) : aucun battle pass expirant payant."
  - id: spacechem:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans SpaceChem."
    evidence:
      - source_url: https://store.steampowered.com/app/92800/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/92800/
        quote: "Vérification Steam Storefront API (AppID 92800) [fausse-urgence -> not_observed] sur spacechem (SpaceChem) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: spacechem:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans SpaceChem."
    evidence:
      - source_url: https://store.steampowered.com/app/92800/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/92800/
        quote: "Vérification Steam Storefront API (AppID 92800) [avantage-competitif-payant -> not_observed] sur spacechem (SpaceChem) : équité de progression sans avantage pay-to-win."
  - id: spacechem:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans SpaceChem."
    evidence:
      - source_url: https://store.steampowered.com/app/92800/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/92800/
        quote: "Vérification Steam Storefront API (AppID 92800) [systeme-energie -> not_observed] sur spacechem (SpaceChem) : temps de jeu illimité sans jauge d'endurance."
---

# SpaceChem

Jeu de casse-tête de conception de réacteurs chimiques automatisés basé sur des boucles d'instructions synchrones.
