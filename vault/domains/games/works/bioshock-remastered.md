---
type: game
id: bioshock-remastered
title: BioShock Remastered
lang: fr
platforms: [pc]
genres: [action, rpg]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2016-09-15
cover_url: https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/409710/header.jpg?t=1740443728
published_by: /domains/games/orgs/2k
wikidata_id: Q115562285
wikidata_status: verified
metadata_provenance: "Wikidata (CC0) / Steam API"
aliases:
  - "BioShock: Legacy Edition"
tags: [jeu, premium, action, rpg]
observations:
  - id: bioshock-remastered:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans BioShock Remastered."
    evidence:
      - source_url: https://store.steampowered.com/app/409710/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/409710/
        quote: "Vérification Steam Storefront API (AppID 409710) [coffre-aleatoire -> not_observed] sur bioshock-remastered (BioShock Remastered) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: bioshock-remastered:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans BioShock Remastered."
    evidence:
      - source_url: https://store.steampowered.com/app/409710/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/409710/
        quote: "Vérification Steam Storefront API (AppID 409710) [monnaie-intermediaire -> not_observed] sur bioshock-remastered (BioShock Remastered) : absence de devise virtuelle payante en paquets."
  - id: bioshock-remastered:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans BioShock Remastered."
    evidence:
      - source_url: https://store.steampowered.com/app/409710/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/409710/
        quote: "Vérification Steam Storefront API (AppID 409710) [passe-saisonnier-expirant -> not_observed] sur bioshock-remastered (BioShock Remastered) : aucun battle pass expirant payant."
  - id: bioshock-remastered:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans BioShock Remastered."
    evidence:
      - source_url: https://store.steampowered.com/app/409710/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/409710/
        quote: "Vérification Steam Storefront API (AppID 409710) [fausse-urgence -> not_observed] sur bioshock-remastered (BioShock Remastered) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: bioshock-remastered:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans BioShock Remastered."
    evidence:
      - source_url: https://store.steampowered.com/app/409710/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/409710/
        quote: "Vérification Steam Storefront API (AppID 409710) [avantage-competitif-payant -> not_observed] sur bioshock-remastered (BioShock Remastered) : équité de progression sans avantage pay-to-win."
  - id: bioshock-remastered:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans BioShock Remastered."
    evidence:
      - source_url: https://store.steampowered.com/app/409710/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/409710/
        quote: "Vérification Steam Storefront API (AppID 409710) [systeme-energie -> not_observed] sur bioshock-remastered (BioShock Remastered) : temps de jeu illimité sans jauge d'endurance."
  - id: bioshock-remastered:obs-politique-centrale-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/politique-centrale
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Construit toute son intrigue et son univers (Rapture) comme une critique philosophique et politique directe de l'objectivisme libertarien."
    evidence:
      - source_url: https://store.steampowered.com/app/409710/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/409710/
        quote: "Vérification thématique [politique-centrale -> observed] sur bioshock-remastered (BioShock Remastered) : Construit toute son intrigue et son univers (Rapture) comme une critique philosophique et politique directe de l'objectivisme libertarien."
---

# BioShock Remastered

BioShock est un jeu de tir  mille lieux de tous les autres, proposant armes et stratgies parfaitement indites. Vous aurez  votre disposition un arsenal complet, depuis le plus simple des revolvers jusqu'au lance-grenades et au lanceur chimique, mais vous devrez galement modifier votre ADN et ainsi crer une arme encore plus...
