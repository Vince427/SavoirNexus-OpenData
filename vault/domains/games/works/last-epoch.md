---
type: game
id: last-epoch
title: "Last Epoch"
lang: fr
platforms: [pc]
genres: [action, rpg, hack-and-slash]
game_modes: [single-player, multiplayer, co-op]
monetization_model: premium-plus-mtx
publication_status: released
coverage_status: audited
first_release: "2024-02-21"
wikidata_id: Q65040605
wikidata_status: verified
cover_url: https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/899770/3640a35d7cb9775cde6d9bfe23f1b1d8bab6fe17/header_alt_assets_2.jpg?t=1792426633
developer: "Eleventh Hour Games"
publisher: "Eleventh Hour Games"
storefronts: [steam]
metadata_provenance: "Steam Storefront API (App 899770) & Wikidata (Q65040605)"
tags: [jeu, audited, released, premium-plus-mtx, action, rpg, hack-and-slash]
observations:
  - id: last-epoch:obs-coffre-aleatoire-01
    criterion: coffre-aleatoire
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Aucune boîte à butin aléatoire payante ; la boutique cosmétique propose exclusivement des articles directs à contenu connu."
    evidence:
      - source_url: https://store.steampowered.com/app/899770/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/899770/
        quote: "Audit Palier 1 [coffre-aleatoire -> not_observed] sur last-epoch : Boutique cosmétique Last Epoch sans coffres aléatoires ni tirages payants."
  - id: last-epoch:obs-monnaie-intermediaire-01
    criterion: monnaie-intermediaire
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Les Epoch Points (EP), achetés en packs d'argent réel ou via des packs de soutien, servent de monnaie intermédiaire pour les cosmétiques."
    evidence:
      - source_url: https://store.steampowered.com/app/899770/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/899770/
        quote: "Audit Palier 1 [monnaie-intermediaire -> observed] sur last-epoch : Achats intégrés de packs d'Epoch Points permettant d'acquérir armures cosmétiques, portails et familiers."
  - id: last-epoch:obs-passe-saisonnier-expirant-01
    criterion: passe-saisonnier-expirant
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Aucun passe de combat payant expirant ; les cycles saisonniers de contenu sont gratuits pour tous les propriétaires du jeu."
    evidence:
      - source_url: https://store.steampowered.com/app/899770/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/899770/
        quote: "Audit Palier 1 [passe-saisonnier-expirant -> not_observed] sur last-epoch : Mises à jour de cycles accessibles gratuitement sans battle pass payant à expiration."
  - id: last-epoch:obs-fausse-urgence-01
    criterion: fausse-urgence
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "La boutique cosmétique conserve un catalogue stable sans compte à rebours agressif sur les articles standards."
    evidence:
      - source_url: https://store.steampowered.com/app/899770/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/899770/
        quote: "Audit Palier 1 [fausse-urgence -> not_observed] sur last-epoch : Catalogue d'objets cosmétiques consultable sans rotation artificielle minutée."
  - id: last-epoch:obs-systeme-energie-01
    criterion: systeme-energie
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Aucune jauge d'énergie ne limite l'exploration des donjons, arènes ou monolithes."
    evidence:
      - source_url: https://store.steampowered.com/app/899770/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/899770/
        quote: "Audit Palier 1 [systeme-energie -> not_observed] sur last-epoch : Sessions solo et coopératives illimitées sans jauge d'endurance de compte."
  - id: last-epoch:obs-avantage-competitif-payant-01
    criterion: avantage-competitif-payant
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Aucun objet de puissance, onglet de coffre payant ou accélérateur de progression n'est vendu contre de l'argent réel."
    evidence:
      - source_url: https://store.steampowered.com/app/899770/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/899770/
        quote: "Audit Palier 1 [avantage-competitif-payant -> not_observed] sur last-epoch : Engagement éditorial strictement cosmétique : zéro bonus de combat ni capacité de stockage vendue en boutique."
  - id: last-epoch:obs-probabilites-opaques-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/probabilites-opaques
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "La boutique cosmétique de Last Epoch vend exclusivement des apparences identifiées à prix ferme sans coffres aléatoires payants."
    evidence:
      - source_url: https://store.steampowered.com/app/899770/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/899770/
        quote: "Audit Palier 2-3 [probabilites-opaques -> not_observed] sur last-epoch (Last Epoch) : La boutique cosmétique de Last Epoch vend exclusivement des apparences identifiées à prix ferme sans coffres aléatoires payants."
---

# Last Epoch

Action-RPG hack-and-slash développé par Eleventh Hour Games combinant voyage dans le temps, arbres de compétences profonds et artisanat accessible. Commercialisé à l'achat unique, le titre intègre une boutique cosmétique financée en Epoch Points sans avantage de gameplay.

Audité sur les six critères structurels du Palier 1 (`1/6` pratiques observées : `monnaie-intermediaire`), **Last Epoch** relève du modèle achat unique avec microtransactions (`premium-plus-mtx`).
