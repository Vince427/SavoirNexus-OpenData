---
type: game
id: gorn
title: "GORN"
lang: fr
platforms: [pc, playstation, vr]
genres: [action, fighting]
game_modes: [single-player]
monetization_model: premium
publication_status: released
coverage_status: audited
first_release: "2019-07-18"
wikidata_id: Q75679365
wikidata_status: verified
cover_url: https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/578620/header.jpg
published_by: /domains/games/orgs/devolver-digital
developer: "Free Lives"
publisher: "Devolver Digital"
storefronts: [steam, psn]
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, audited, released, premium, vr, action, fighting, devolver-digital]
observations:
  - id: gorn:obs-coffre-aleatoire-01
    criterion: coffre-aleatoire
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-rare-treasures-catalog-expansion.md
    statement: "Aucun coffre aléatoire payant, loot box ou système de tirage gacha n'est présent dans GORN."
    evidence:
      - source_url: https://store.steampowered.com/app/578620/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/578620/
        quote: "Audit Palier 1 [coffre-aleatoire -> not_observed] sur gorn : achat unique sans coffres aléatoires payants ni tirages gacha."
  - id: gorn:obs-monnaie-intermediaire-01
    criterion: monnaie-intermediaire
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-rare-treasures-catalog-expansion.md
    statement: "Aucune monnaie virtuelle intermédiaire achetable contre de l'argent réel dans GORN ; l'économie reste strictement interne au jeu."
    evidence:
      - source_url: https://store.steampowered.com/app/578620/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/578620/
        quote: "Audit Palier 1 [monnaie-intermediaire -> not_observed] sur gorn : absence de devise virtuelle payante ou de packs de points."
  - id: gorn:obs-passe-saisonnier-expirant-01
    criterion: passe-saisonnier-expirant
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-rare-treasures-catalog-expansion.md
    statement: "Aucun passe de combat saisonnier payant à durée limitée ni contenu verrouillé par expiration saisonnière dans GORN."
    evidence:
      - source_url: https://store.steampowered.com/app/578620/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/578620/
        quote: "Audit Palier 1 [passe-saisonnier-expirant -> not_observed] sur gorn : absence de battle pass payant expirant."
  - id: gorn:obs-fausse-urgence-01
    criterion: fausse-urgence
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-rare-treasures-catalog-expansion.md
    statement: "Aucune boutique intégrée à compte à rebours ni rotation artificielle d'offres promotionnelles éphémères dans GORN."
    evidence:
      - source_url: https://store.steampowered.com/app/578620/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/578620/
        quote: "Audit Palier 1 [fausse-urgence -> not_observed] sur gorn : absence de vitrine éphémère ou de minuterie FOMO."
  - id: gorn:obs-systeme-energie-01
    criterion: systeme-energie
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-rare-treasures-catalog-expansion.md
    statement: "Aucune jauge d'énergie, de vies ou de temps de recharge artificiel ne limite la durée des sessions dans GORN."
    evidence:
      - source_url: https://store.steampowered.com/app/578620/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/578620/
        quote: "Audit Palier 1 [systeme-energie -> not_observed] sur gorn : accès libre aux parties sans jauge d'endurance."
  - id: gorn:obs-avantage-competitif-payant-01
    criterion: avantage-competitif-payant
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-rare-treasures-catalog-expansion.md
    statement: "Expérience strictement solo sans mode compétitif PvP ni bonus de puissance achetable dans GORN."
    evidence:
      - source_url: https://store.steampowered.com/app/578620/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/578620/
        quote: "Audit Palier 1 [avantage-competitif-payant -> not_observed] sur gorn : titre solo sans avantage compétitif payant."
  - id: gorn:obs-violence-graphique-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/violence-graphique
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Dépeint des scènes explicites de violence sanglante, blessures graves ou démembrements (descripteur de contenu Steam n° 2 : Violence fréquente ou gore)."
    evidence:
      - source_url: https://store.steampowered.com/app/578620/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/578620/
        quote: "Vérification Steam content_descriptors [id=2 Frequent Violence or Gore] sur gorn (GORN) : violence graphique et gore explicites déclarés."
---

# GORN

Simulateur de gladiateurs volontairement outrancier et burlesque en réalité virtuelle développé par Free Lives et édité par Devolver Digital, reposant sur un moteur physique élastique et des armes médiévales improbables.

Audité sur les six critères structurels du Palier 1 (`0/6` pratique observée), **GORN** relève d'un modèle d'achat unique sans coffres aléatoires, sans monnaie virtuelle intermédiaire ni passe saisonnier expirant.
