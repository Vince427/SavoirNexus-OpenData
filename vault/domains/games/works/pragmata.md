---
type: game
id: pragmata
title: "PRAGMATA"
lang: fr
platforms: [pc, playstation, xbox, nintendo-switch]
genres: [action, adventure, shooter]
game_modes: [single-player]
monetization_model: premium
publication_status: released
coverage_status: audited
first_release: "2026-04-16"
wikidata_id: Q96240015
wikidata_status: verified
cover_url: https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3357650/e32e168b25ed68a0cf6264c220c07e96c2abfb56/header.jpg?t=1797909207
published_by: /domains/games/orgs/capcom
developer: "Capcom"
publisher: "Capcom"
storefronts: [steam, psn, xbox-store, nintendo-eshop]
metadata_provenance: "Steam Storefront API (App 3357650) & Wikidata (Q96240015)"
tags: [jeu, audited, released, premium, action, adventure, shooter, capcom]
observations:
  - id: pragmata:obs-coffre-aleatoire-01
    criterion: coffre-aleatoire
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Aucun coffre aléatoire payant, loot box ou système de tirage gacha n'est présent dans PRAGMATA."
    evidence:
      - source_url: https://store.steampowered.com/app/3357650/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/3357650/
        quote: "Audit Palier 1 [coffre-aleatoire -> not_observed] sur pragmata : achat unique sans coffres aléatoires payants ni tirages gacha."
  - id: pragmata:obs-monnaie-intermediaire-01
    criterion: monnaie-intermediaire
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Aucune monnaie virtuelle intermédiaire achetable contre de l'argent réel dans PRAGMATA ; l'économie reste strictement interne au jeu."
    evidence:
      - source_url: https://store.steampowered.com/app/3357650/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/3357650/
        quote: "Audit Palier 1 [monnaie-intermediaire -> not_observed] sur pragmata : absence de devise virtuelle payante ou de packs de points."
  - id: pragmata:obs-passe-saisonnier-expirant-01
    criterion: passe-saisonnier-expirant
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Aucun passe de combat saisonnier à durée limitée ni contenu verrouillé par rotation saisonnière dans PRAGMATA."
    evidence:
      - source_url: https://store.steampowered.com/app/3357650/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/3357650/
        quote: "Audit Palier 1 [passe-saisonnier-expirant -> not_observed] sur pragmata : contenu pérenne sans battle pass expirant."
  - id: pragmata:obs-fausse-urgence-01
    criterion: fausse-urgence
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Aucune boutique intégrée à compte à rebours ou rotation artificielle d'offres promotionnelles dans PRAGMATA."
    evidence:
      - source_url: https://store.steampowered.com/app/3357650/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/3357650/
        quote: "Audit Palier 1 [fausse-urgence -> not_observed] sur pragmata : absence de vitrine commerciale éphémère ou de minuterie FOMO."
  - id: pragmata:obs-systeme-energie-01
    criterion: systeme-energie
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Aucune jauge d'énergie, de vies ou de temps de recharge artificiel ne limite la durée des sessions dans PRAGMATA."
    evidence:
      - source_url: https://store.steampowered.com/app/3357650/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/3357650/
        quote: "Audit Palier 1 [systeme-energie -> not_observed] sur pragmata : accès libre et illimité aux parties sans compteur d'endurance."
  - id: pragmata:obs-avantage-competitif-payant-01
    criterion: avantage-competitif-payant
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Expérience strictement solo sans mode compétitif PvP ni bonus de puissance achetable dans PRAGMATA."
    evidence:
      - source_url: https://store.steampowered.com/app/3357650/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/3357650/
        quote: "Audit Palier 1 [avantage-competitif-payant -> not_observed] sur pragmata : titre solo sans avantage payant."
  - id: pragmata:obs-anti-triche-noyau-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/anti-triche-noyau
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Intègre sur PC le DRM intrusif Denuvo Anti-Tamper (Denuvo Anti-tamper 5 different PC within a day machine activation limit) avec limite d'activation matérielle quotidienne, exigeant une validation en ligne périodique et contrôlant l'environnement matériel."
    evidence:
      - source_url: https://store.steampowered.com/app/3357650/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/3357650/
        quote: "Vérification technique [anti-triche-noyau -> observed] sur pragmata (PRAGMATA) : présence attestée de Denuvo Anti-Tamper sur la version PC."
---

# PRAGMATA

Nouvelle licence de science-fiction de Capcom se déroulant sur une station lunaire glacée, combinant action à la troisième personne et piratage tactique en duo entre l'astronaute Hugh et l'androïde Diana.

Audité sur les six critères structurels du Palier 1 (`0/6` pratique observée), **PRAGMATA** relève d'un modèle d'achat unique sans coffres aléatoires, sans monnaie virtuelle intermédiaire ni passe saisonnier expirant.
