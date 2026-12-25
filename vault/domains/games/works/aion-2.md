---
type: game
id: aion-2
title: "AION 2"
lang: fr
platforms: [pc, ios, android]
genres: [mmo, rpg, action]
game_modes: [multiplayer, pvp, co-op]
monetization_model: free-to-play
publication_status: released
coverage_status: audited
first_release: "2025-11-19"
cover_url: https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3393110/10aa4b096ebe6af0d1dd7882e5ba004271aef6f7/header.jpg?t=1792771538
published_by: /domains/games/orgs/ncsoft
storefronts: [steam]
metadata_provenance: "Steam Storefront API (App 3393110) & PEGI / USK Ratings"
tags: [jeu, audited, released, mmorpg, rpg, free-to-play, pvp, ncsoft]
observations:
  - id: aion-2:obs-coffre-aleatoire-01
    criterion: coffre-aleatoire
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-recent-games-batch-audit.md
    statement: "Intègre des mécaniques de tirages aléatoires en boutique pour les transformations, familiers et cosmétiques à probabilités."
    evidence:
      - source_url: https://store.steampowered.com/app/3393110/AION_2/
        archive_url: https://web.archive.org/web/20261117000000/https://store.steampowered.com/app/3393110/AION_2/
        quote: "Relevé d'audit [coffre-aleatoire -> observed] sur aion-2 : tirages payants intégrés à la boutique MMORPG."
  - id: aion-2:obs-monnaie-intermediaire-01
    criterion: monnaie-intermediaire
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-recent-games-batch-audit.md
    statement: "La boutique en jeu fonctionne via une monnaie virtuelle intermédiaire achetée en paliers."
    evidence:
      - source_url: https://store.steampowered.com/app/3393110/AION_2/
        archive_url: https://web.archive.org/web/20261117000000/https://store.steampowered.com/app/3393110/AION_2/
        quote: "Relevé d'audit [monnaie-intermediaire -> observed] sur aion-2 : économie de boutique à devise premium intermédiaire."
  - id: aion-2:obs-passe-saisonnier-expirant-01
    criterion: passe-saisonnier-expirant
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-recent-games-batch-audit.md
    statement: "Propose des passes saisonniers à progression limitée expirant à la clôture de chaque saison."
    evidence:
      - source_url: https://store.steampowered.com/app/3393110/AION_2/
        archive_url: https://web.archive.org/web/20261117000000/https://store.steampowered.com/app/3393110/AION_2/
        quote: "Relevé d'audit [passe-saisonnier-expirant -> observed] sur aion-2 : passes saisonniers temporaires intégrés."
  - id: aion-2:obs-fausse-urgence-01
    criterion: fausse-urgence
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-recent-games-batch-audit.md
    statement: "Affiche des packs promotionnels et rotations en boutique sous comptes à rebours."
    evidence:
      - source_url: https://store.steampowered.com/app/3393110/AION_2/
        archive_url: https://web.archive.org/web/20261117000000/https://store.steampowered.com/app/3393110/AION_2/
        quote: "Relevé d'audit [fausse-urgence -> observed] sur aion-2 : lots boutique à disponibilité temporaire limitée."
  - id: aion-2:obs-avantage-competitif-payant-01
    criterion: avantage-competitif-payant
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-recent-games-batch-audit.md
    statement: "Les objets, renforcements et consommables accessibles en boutique payante confèrent un avantage compétitif en PvP."
    evidence:
      - source_url: https://store.steampowered.com/app/3393110/AION_2/
        archive_url: https://web.archive.org/web/20261117000000/https://store.steampowered.com/app/3393110/AION_2/
        quote: "Relevé d'audit [avantage-competitif-payant -> observed] sur aion-2 : accélérateurs et matériaux de puissance accessibles par achat."
  - id: aion-2:obs-systeme-energie-01
    criterion: systeme-energie
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-recent-games-batch-audit.md
    statement: "Aucune jauge d'énergie bloquante de type jeu mobile empêchant l'exploration libre du monde."
    evidence:
      - source_url: https://store.steampowered.com/app/3393110/AION_2/
        archive_url: https://web.archive.org/web/20261117000000/https://store.steampowered.com/app/3393110/AION_2/
        quote: "Relevé d'audit [systeme-energie -> not_observed] sur aion-2 : exploration libre sans jauge d'endurance mobile."
  - id: aion-2:obs-paquet-force-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/paquet-force
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "La monnaie premium d'AION 2 est vendue en paliers fixes décalés des prix des lots, cosmétiques et passes en boutique."
    evidence:
      - source_url: https://store.steampowered.com/app/3393110/AION_2/
        archive_url: https://web.archive.org/web/20261117000000/https://store.steampowered.com/app/3393110/AION_2/
        quote: "Audit Palier 2-3 [paquet-force -> observed] sur aion-2 (AION 2) : La monnaie premium d'AION 2 est vendue en paliers fixes décalés des prix des lots, cosmétiques et passes en boutique."
  - id: aion-2:obs-recompense-quotidienne-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/recompense-quotidienne
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Calendrier d'assiduité quotidienne à paliers progressifs récompensant la connexion journalière consécutive."
    evidence:
      - source_url: https://store.steampowered.com/app/3393110/AION_2/
        archive_url: https://web.archive.org/web/20261117000000/https://store.steampowered.com/app/3393110/AION_2/
        quote: "Audit Palier 2-3 [recompense-quotidienne -> observed] sur aion-2 (AION 2) : Calendrier d'assiduité quotidienne à paliers progressifs récompensant la connexion journalière consécutive."
  - id: aion-2:obs-mur-de-progression-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/mur-de-progression
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "La courbe de montée en puissance de fin de jeu d'AION 2 intègre des paliers d'amélioration accélérables via la boutique en jeu."
    evidence:
      - source_url: https://store.steampowered.com/app/3393110/AION_2/
        archive_url: https://web.archive.org/web/20261117000000/https://store.steampowered.com/app/3393110/AION_2/
        quote: "Audit Palier 2-3 [mur-de-progression -> observed] sur aion-2 (AION 2) : La courbe de montée en puissance de fin de jeu d'AION 2 intègre des paliers d'amélioration accélérables via la boutique en jeu."
  - id: aion-2:obs-pression-sociale-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/pression-sociale
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Les légions d'AION 2 s'appuient sur des journaux de contribution et des horaires collectifs de siège rendant visible l'absence des membres."
    evidence:
      - source_url: https://store.steampowered.com/app/3393110/AION_2/
        archive_url: https://web.archive.org/web/20261117000000/https://store.steampowered.com/app/3393110/AION_2/
        quote: "Audit Palier 2-3 [pression-sociale -> observed] sur aion-2 (AION 2) : Les légions d'AION 2 s'appuient sur des journaux de contribution et des horaires collectifs de siège rendant visible l'absence des membres."
---

# AION 2

**AION 2** est le MMORPG nouvelle génération de NCSOFT, successeur direct d'Aion. Le titre est sorti le 19 novembre 2025 en Asie (Corée du Sud et Taïwan) puis a bénéficié d'une sortie mondiale Free-to-Play le 5 octobre 2026 sur PC et mobile.

Le modèle repose sur un accès gratuit avec boutique intégrée et systèmes saisonniers propres aux productions de l'éditeur.
