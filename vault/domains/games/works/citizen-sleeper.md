---
type: game
id: citizen-sleeper
title: "Citizen Sleeper"
lang: fr
platforms: [pc, playstation, xbox, nintendo-switch]
genres: [rpg, adventure]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2022-05-05
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1578650/header.jpg
published_by: /domains/games/orgs/fellow-traveller
wikidata_id: Q111973413
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium, rpg, adventure]
observations:
  - id: citizen-sleeper:obs-coffre-aleatoire-01
    author: audit-solo-unique-batch3
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-solo-unique-batch3-gameplay-audit.md
    statement: "Les tirages de dés au début de chaque cycle diégétique dépendent de l'état du corps artificiel (Sleeper) et constituent le cœur mécanique du jeu. Zéro tirage payant ou loot box en argent réel."
    evidence:
      - source_url: https://store.steampowered.com/app/1578650/Citizen_Sleeper/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1578650/Citizen_Sleeper/
        quote: "Audit structurel [coffre-aleatoire] sur citizen-sleeper : achat unique premium sans caisses de butin aléatoires ni tirages payants."
  - id: citizen-sleeper:obs-monnaie-intermediaire-01
    author: audit-solo-unique-batch3
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-solo-unique-batch3-gameplay-audit.md
    statement: "Les cryos (monnaie de la station) servent à acheter nourriture, stabilisateur et composants auprès des PNJ de l'Œil d'Erlin. Aucune microtransaction de recharge monétaire."
    evidence:
      - source_url: https://store.steampowered.com/app/1578650/Citizen_Sleeper/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1578650/Citizen_Sleeper/
        quote: "Audit structurel [monnaie-intermediaire] sur citizen-sleeper : économie strictement interne au gameplay sans vente de devises virtuelles."
  - id: citizen-sleeper:obs-passe-saisonnier-expirant-01
    author: audit-solo-unique-batch3
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-solo-unique-batch3-gameplay-audit.md
    statement: "Les 3 extensions narratives du jeu (Épisode 1 : Flux, Épisode 2 : Refuge, Épisode 3 : Purge) ont été intégrées gratuitement au jeu de base sans passe saisonnier."
    evidence:
      - source_url: https://store.steampowered.com/app/1578650/Citizen_Sleeper/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1578650/Citizen_Sleeper/
        quote: "Audit structurel [passe-saisonnier-expirant] sur citizen-sleeper : contenu intégralement pérenne sans passe saisonnier expirant."
  - id: citizen-sleeper:obs-fausse-urgence-01
    author: audit-solo-unique-batch3
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-solo-unique-batch3-gameplay-audit.md
    statement: "Les horloges de quêtes sont des éléments narratifs de jeu de rôle sur table mesurés en cycles d'actions, totalement distincts de minuteries commerciales en temps réel."
    evidence:
      - source_url: https://store.steampowered.com/app/1578650/Citizen_Sleeper/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1578650/Citizen_Sleeper/
        quote: "Audit structurel [fausse-urgence] sur citizen-sleeper : absence de boutique éphémère ou de compte à rebours promotionnel."
  - id: citizen-sleeper:obs-avantage-competitif-payant-01
    author: audit-solo-unique-batch3
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-solo-unique-batch3-gameplay-audit.md
    statement: "Expérience solo narrative complète ; zéro achat d'avantage compétitif."
    evidence:
      - source_url: https://store.steampowered.com/app/1578650/Citizen_Sleeper/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1578650/Citizen_Sleeper/
        quote: "Audit structurel [avantage-competitif-payant] sur citizen-sleeper : progression fondée uniquement sur le jeu sans avantage achetable."
  - id: citizen-sleeper:obs-systeme-energie-01
    author: audit-solo-unique-batch3
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-solo-unique-batch3-gameplay-audit.md
    statement: "L'alternance entre cycles d'action et repos est une règle diégétique sans aucun paiement possible pour contourner le repos."
    evidence:
      - source_url: https://store.steampowered.com/app/1578650/Citizen_Sleeper/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1578650/Citizen_Sleeper/
        quote: "Audit structurel [systeme-energie] sur citizen-sleeper : accès continu aux parties sans système de vies ou d'énergie payant."

  - id: citizen-sleeper:obs-discrimination-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/discrimination
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Explore la servitude corporatiste et la déshumanisation juridique des travailleurs synthétiques (Sleepers)."
    evidence:
      - source_url: https://store.steampowered.com/app/1578650/Citizen_Sleeper/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1578650/Citizen_Sleeper/
        quote: "Vérification thématique [discrimination -> observed] sur citizen-sleeper (Citizen Sleeper) : Explore la servitude corporatiste et la déshumanisation juridique des travailleurs synthétiques (Sleepers)."
  - id: citizen-sleeper:obs-politique-centrale-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/politique-centrale
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Traite de l'exploitation corporatiste, de l'autogestion communautaire et de la précarité politique sur une station spatiale."
    evidence:
      - source_url: https://store.steampowered.com/app/1578650/Citizen_Sleeper/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1578650/Citizen_Sleeper/
        quote: "Vérification thématique [politique-centrale -> observed] sur citizen-sleeper (Citizen Sleeper) : Traite de l'exploitation corporatiste, de l'autogestion communautaire et de la précarité politique sur une station spatiale."
---

# Citizen Sleeper

Jeu de rôle cyberpunk sur table narratif sur une station spatiale en décrépitude.
