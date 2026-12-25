---
type: game
id: breachers
title: "Breachers"
lang: fr
platforms: [pc, playstation, vr]
genres: [shooter, action]
game_modes: [multiplayer, pvp]
monetization_model: premium-plus-mtx
publication_status: released
coverage_status: audited
first_release: "2023-04-13"
wikidata_id: Q117738685
wikidata_status: verified
cover_url: https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1922010/header.jpg
developer: "Triangle Factory"
publisher: "Triangle Factory"
storefronts: [steam, psn]
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, audited, released, premium-plus-mtx, vr, shooter, action]
observations:
  - id: breachers:obs-coffre-aleatoire-01
    criterion: coffre-aleatoire
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-rare-treasures-catalog-expansion.md
    statement: "Aucune loot box payante ni tirage aléatoire contre argent réel n'est intégré dans la boutique de Breachers."
    evidence:
      - source_url: https://store.steampowered.com/app/1922010/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1922010/
        quote: "Audit Palier 1 [coffre-aleatoire -> not_observed] sur breachers : boutique à articles fixes sans coffre aléatoire payant."
  - id: breachers:obs-monnaie-intermediaire-01
    criterion: monnaie-intermediaire
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-rare-treasures-catalog-expansion.md
    statement: "La boutique cosmétique de Breachers repose sur des Breachers Credits vendus par paliers contre argent réel."
    evidence:
      - source_url: https://store.steampowered.com/app/1922010/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1922010/
        quote: "Audit Palier 1 [monnaie-intermediaire -> observed] sur breachers : achat d'apparences d'armes via des packs de Breachers Credits."
  - id: breachers:obs-passe-saisonnier-expirant-01
    criterion: passe-saisonnier-expirant
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-rare-treasures-catalog-expansion.md
    statement: "Aucun passe de combat saisonnier payant à durée limitée ni contenu verrouillé par expiration saisonnière dans Breachers."
    evidence:
      - source_url: https://store.steampowered.com/app/1922010/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1922010/
        quote: "Audit Palier 1 [passe-saisonnier-expirant -> not_observed] sur breachers : absence de battle pass payant expirant."
  - id: breachers:obs-fausse-urgence-01
    criterion: fausse-urgence
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-rare-treasures-catalog-expansion.md
    statement: "La boutique d'apparences cosmétiques met en avant des offres et lots en rotation limitée."
    evidence:
      - source_url: https://store.steampowered.com/app/1922010/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1922010/
        quote: "Audit Palier 1 [fausse-urgence -> observed] sur breachers : mise en scène de lots cosmétiques à disponibilité temporaire."
  - id: breachers:obs-systeme-energie-01
    criterion: systeme-energie
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-rare-treasures-catalog-expansion.md
    statement: "Aucune jauge d'énergie, de vies ou de temps de recharge artificiel ne limite la durée des sessions dans Breachers."
    evidence:
      - source_url: https://store.steampowered.com/app/1922010/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1922010/
        quote: "Audit Palier 1 [systeme-energie -> not_observed] sur breachers : accès libre aux parties sans jauge d'endurance."
  - id: breachers:obs-avantage-competitif-payant-01
    criterion: avantage-competitif-payant
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-rare-treasures-catalog-expansion.md
    statement: "Aucun bonus statistique, arme supérieure ou avantage compétitif direct n'est achetable contre de l'argent réel en PvP dans Breachers."
    evidence:
      - source_url: https://store.steampowered.com/app/1922010/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1922010/
        quote: "Audit Palier 1 [avantage-competitif-payant -> not_observed] sur breachers : équilibre multijoueur sans avantage de puissance payant."
  - id: breachers:obs-paquet-force-01
    criterion: paquet-force
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-rare-treasures-catalog-expansion.md
    statement: "Les paliers de Breachers Credits proposés sur les boutiques (PSN, Meta, Steam) imposent des montants fixes générant fréquemment un reliquat inutilisé."
    evidence:
      - source_url: https://store.steampowered.com/app/1922010/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1922010/
        quote: "Relevé Palier 2 [paquet-force -> observed] sur breachers : paliers de crédits pré-calibrés générant un solde résiduel captif."
  - id: breachers:obs-probabilites-opaques-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/probabilites-opaques
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "La boutique de Breachers propose des skins d'armes déterministes à prix affiché sans coffres aléatoires payants."
    evidence:
      - source_url: https://store.steampowered.com/app/1922010/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1922010/
        quote: "Audit Palier 2-3 [probabilites-opaques -> not_observed] sur breachers (Breachers) : La boutique de Breachers propose des skins d'armes déterministes à prix affiché sans coffres aléatoires payants."
---

# Breachers

Jeu de tir tactique 5 contre 5 en combat rapproché en réalité virtuelle développé par Triangle Factory, inspiré de *Rainbow Six Siege*, vendu à l'achat unique et complété par une boutique cosmétique en *Breachers Credits*.

Audité sur les six critères structurels du Palier 1 (`2/6` pratiques observées : `monnaie-intermediaire`, `fausse-urgence`), **Breachers** relève d'un modèle payant à microtransactions (`premium-plus-mtx`). Les critères complémentaires suivants sont également observés : `paquet-force`.
