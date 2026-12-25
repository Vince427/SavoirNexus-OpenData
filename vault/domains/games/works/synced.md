---
type: game
id: synced
title: "SYNCED"
lang: fr
platforms: [pc]
genres: [shooter, action, roguelike]
game_modes: [single-player, multiplayer, co-op, pvp]
monetization_model: free-to-play
publication_status: released
coverage_status: audited
first_release: "2023-09-08"
wikidata_id: Q108274021
wikidata_status: verified
cover_url: https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1008080/header.jpg
published_by: /domains/games/orgs/tencent
developer: "NExT Studios"
publisher: "Level Infinite"
storefronts: [steam, epic]
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, audited, released, free-to-play, stop-killing-games, serveurs-fermes, shooter, action, roguelike, tencent]
observations:
  - id: synced:obs-coffre-aleatoire-01
    criterion: coffre-aleatoire
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-rare-treasures-catalog-expansion.md
    statement: "Aucune loot box payante ni tirage aléatoire contre argent réel n'est intégré dans la boutique de SYNCED."
    evidence:
      - source_url: https://store.steampowered.com/app/1008080/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1008080/
        quote: "Audit Palier 1 [coffre-aleatoire -> not_observed] sur synced : boutique à articles fixes sans coffre aléatoire payant."
  - id: synced:obs-monnaie-intermediaire-01
    criterion: monnaie-intermediaire
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-rare-treasures-catalog-expansion.md
    statement: "La boutique cosmétique et les passes utilisaient une monnaie premium vendue par paliers contre argent réel."
    evidence:
      - source_url: https://store.steampowered.com/app/1008080/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1008080/
        quote: "Audit Palier 1 [monnaie-intermediaire -> observed] sur synced : monnaie virtuelle intermédiaire payante en boutique."
  - id: synced:obs-passe-saisonnier-expirant-01
    criterion: passe-saisonnier-expirant
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-rare-treasures-catalog-expansion.md
    statement: "Un Runner Pass saisonnier payant débloquait des récompenses limitées à la durée de la saison."
    evidence:
      - source_url: https://store.steampowered.com/app/1008080/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1008080/
        quote: "Audit Palier 1 [passe-saisonnier-expirant -> observed] sur synced : Runner Pass saisonnier à échéance fixe."
  - id: synced:obs-fausse-urgence-01
    criterion: fausse-urgence
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-rare-treasures-catalog-expansion.md
    statement: "La boutique renouvelait ses packs cosmétiques et bannières promotionnelles sur des durées limitées."
    evidence:
      - source_url: https://store.steampowered.com/app/1008080/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1008080/
        quote: "Audit Palier 1 [fausse-urgence -> observed] sur synced : rotation temporaire d'offres cosmétiques."
  - id: synced:obs-systeme-energie-01
    criterion: systeme-energie
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-rare-treasures-catalog-expansion.md
    statement: "Aucune jauge d'énergie, de vies ou de temps de recharge artificiel ne limite la durée des sessions dans SYNCED."
    evidence:
      - source_url: https://store.steampowered.com/app/1008080/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1008080/
        quote: "Audit Palier 1 [systeme-energie -> not_observed] sur synced : accès libre aux parties sans jauge d'endurance."
  - id: synced:obs-avantage-competitif-payant-01
    criterion: avantage-competitif-payant
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-rare-treasures-catalog-expansion.md
    statement: "Aucun bonus statistique, arme supérieure ou avantage compétitif direct n'est achetable contre de l'argent réel en PvP dans SYNCED."
    evidence:
      - source_url: https://store.steampowered.com/app/1008080/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1008080/
        quote: "Audit Palier 1 [avantage-competitif-payant -> not_observed] sur synced : équilibre multijoueur sans avantage de puissance payant."
  - id: synced:obs-connexion-permanente-solo-01
    criterion: connexion-permanente-solo
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-rare-treasures-catalog-expansion.md
    statement: "Shooter PvE/PvP exclusivement connecté dont Level Infinite a définitivement fermé les serveurs le 9 septembre 2024, exactement un an après son lancement, sans aucun mode solo hors-ligne."
    evidence:
      - source_url: https://store.steampowered.com/app/1008080/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1008080/
        quote: "Audit Stop Killing Games [connexion-permanente-solo -> observed] sur synced : fermeture définitive des serveurs le 2024-09-09 sans mode hors-ligne ni solution de préservation."
  - id: synced:obs-anti-triche-noyau-01
    criterion: anti-triche-noyau
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-rare-treasures-catalog-expansion.md
    statement: "Le client PC exigeait le pilote anti-triche au niveau noyau Anti-Cheat Expert (ACE) de Tencent."
    evidence:
      - source_url: https://store.steampowered.com/app/1008080/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1008080/
        quote: "Relevé technique [anti-triche-noyau -> observed] sur synced : pilote noyau Anti-Cheat Expert (ACE) imposé sur PC."
---

# SYNCED

Jeu de tir futuriste coopératif free-to-play développé par NExT Studios et édité par Level Infinite (Tencent), sorti le 8 septembre 2023 et fermé définitivement un an plus tard le 9 septembre 2024.

Audité sur les six critères structurels du Palier 1 (`3/6` pratiques observées : `monnaie-intermediaire`, `passe-saisonnier-expirant`, `fausse-urgence`), **SYNCED** relève du modèle free-to-play. Inscrit au **Mémorial Stop Killing Games**, ce titre porte le constat `connexion-permanente-solo` (`observed`) à la suite de la fermeture définitive de ses serveurs le **2024-09-09**.
