---
type: game
id: supreme-commander-forged-alliance
title: "Supreme Commander: Forged Alliance"
lang: fr
platforms: [pc]
genres: [strategy]
game_modes: [single-player, multiplayer]
monetization_model: premium
coverage_status: audited
first_release: 2007-11-06
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/9420/header.jpg
published_by: /domains/games/orgs/square-enix
wikidata_id: Q1197771
metadata_provenance: "Wikidata (CC0)"
aliases:
  - "Forged Alliance"
  - "FA"
tags: [jeu, premium, strategy, rts]
observations:
  - id: supreme-commander-forged-alliance:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Supreme Commander: Forged Alliance."
    evidence:
      - source_url: https://store.steampowered.com/app/9420/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/9420/
        quote: "Vérification Steam Storefront API (AppID 9420) [coffre-aleatoire -> not_observed] sur supreme-commander-forged-alliance (Supreme Commander: Forged Alliance) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: supreme-commander-forged-alliance:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Supreme Commander: Forged Alliance."
    evidence:
      - source_url: https://store.steampowered.com/app/9420/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/9420/
        quote: "Vérification Steam Storefront API (AppID 9420) [monnaie-intermediaire -> not_observed] sur supreme-commander-forged-alliance (Supreme Commander: Forged Alliance) : absence de devise virtuelle payante en paquets."
  - id: supreme-commander-forged-alliance:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Supreme Commander: Forged Alliance."
    evidence:
      - source_url: https://store.steampowered.com/app/9420/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/9420/
        quote: "Vérification Steam Storefront API (AppID 9420) [passe-saisonnier-expirant -> not_observed] sur supreme-commander-forged-alliance (Supreme Commander: Forged Alliance) : aucun battle pass expirant payant."
  - id: supreme-commander-forged-alliance:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Supreme Commander: Forged Alliance."
    evidence:
      - source_url: https://store.steampowered.com/app/9420/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/9420/
        quote: "Vérification Steam Storefront API (AppID 9420) [fausse-urgence -> not_observed] sur supreme-commander-forged-alliance (Supreme Commander: Forged Alliance) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: supreme-commander-forged-alliance:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Supreme Commander: Forged Alliance."
    evidence:
      - source_url: https://store.steampowered.com/app/9420/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/9420/
        quote: "Vérification Steam Storefront API (AppID 9420) [avantage-competitif-payant -> not_observed] sur supreme-commander-forged-alliance (Supreme Commander: Forged Alliance) : équité de progression sans avantage pay-to-win."
  - id: supreme-commander-forged-alliance:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Supreme Commander: Forged Alliance."
    evidence:
      - source_url: https://store.steampowered.com/app/9420/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/9420/
        quote: "Vérification Steam Storefront API (AppID 9420) [systeme-energie -> not_observed] sur supreme-commander-forged-alliance (Supreme Commander: Forged Alliance) : temps de jeu illimité sans jauge d'endurance."
---

# Supreme Commander: Forged Alliance

Extension autonome de Supreme Commander, summum du RTS macroscopique aux armées colossales et au zoom stratégique révolutionnaire.
