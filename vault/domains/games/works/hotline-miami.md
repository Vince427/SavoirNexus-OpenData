---
type: game
id: hotline-miami
title: "Hotline Miami"
lang: fr
platforms: [pc, playstation, nintendo-switch]
genres: [action]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2012-10-23
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/219150/header.jpg
published_by: /domains/games/orgs/devolver-digital
wikidata_id: Q1442080
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium, action]
observations:
  - id: hotline-miami:obs-coffre-aleatoire-01
    author: audit-indies-batch1
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-indies-batch1-gameplay-audit.md
    statement: "Les masques d'animaux (Richard, Rasmus, Tony...) et les armes se débloquent en réussissant les chapitres avec des scores élevés. Zéro boîte à butin."
    evidence:
      - source_url: https://store.steampowered.com/app/219150/Hotline_Miami/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/219150/Hotline_Miami/
        quote: "Audit structurel [coffre-aleatoire] sur hotline-miami : achat unique premium sans caisses de butin aléatoires ni tirages payants."
  - id: hotline-miami:obs-monnaie-intermediaire-01
    author: audit-indies-batch1
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-indies-batch1-gameplay-audit.md
    statement: "Aucune monnaie en jeu ; le score par chapitre est le seul critère de déverrouillage. Zéro microtransaction."
    evidence:
      - source_url: https://store.steampowered.com/app/219150/Hotline_Miami/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/219150/Hotline_Miami/
        quote: "Audit structurel [monnaie-intermediaire] sur hotline-miami : économie strictement interne au gameplay sans vente de devises virtuelles."
  - id: hotline-miami:obs-passe-saisonnier-expirant-01
    author: audit-indies-batch1
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-indies-batch1-gameplay-audit.md
    statement: "Titre solo complet et immuable dès sa sortie sans abonnement ni passe de combat."
    evidence:
      - source_url: https://store.steampowered.com/app/219150/Hotline_Miami/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/219150/Hotline_Miami/
        quote: "Audit structurel [passe-saisonnier-expirant] sur hotline-miami : contenu intégralement pérenne sans passe saisonnier expirant."
  - id: hotline-miami:obs-fausse-urgence-01
    author: audit-indies-batch1
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-indies-batch1-gameplay-audit.md
    statement: "Aucune minuterie commerciale ni événement à durée limitée."
    evidence:
      - source_url: https://store.steampowered.com/app/219150/Hotline_Miami/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/219150/Hotline_Miami/
        quote: "Audit structurel [fausse-urgence] sur hotline-miami : absence de boutique éphémère ou de compte à rebours promotionnel."
  - id: hotline-miami:obs-avantage-competitif-payant-01
    author: audit-indies-batch1
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-indies-batch1-gameplay-audit.md
    statement: "Défi de réflexes et de brutalité au sommet ; aucune aide payante proposée."
    evidence:
      - source_url: https://store.steampowered.com/app/219150/Hotline_Miami/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/219150/Hotline_Miami/
        quote: "Audit structurel [avantage-competitif-payant] sur hotline-miami : progression fondée uniquement sur le jeu sans avantage achetable."
  - id: hotline-miami:obs-systeme-energie-01
    author: audit-indies-batch1
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-indies-batch1-gameplay-audit.md
    statement: "Réapparition instantanée en cas de mort (touche R) sans limitation du nombre de tentatives."
    evidence:
      - source_url: https://store.steampowered.com/app/219150/Hotline_Miami/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/219150/Hotline_Miami/
        quote: "Audit structurel [systeme-energie] sur hotline-miami : accès continu aux parties sans système de vies ou d'énergie payant."

  - id: hotline-miami:obs-violence-graphique-01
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
      - source_url: https://store.steampowered.com/app/219150/Hotline_Miami/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/219150/Hotline_Miami/
        quote: "Vérification Steam content_descriptors [id=2 Frequent Violence or Gore] sur hotline-miami (Hotline Miami) : violence graphique et gore explicites déclarés."
---

# Hotline Miami

Jeu d'action en vue du dessus culte baigné dans une esthétique néon rétro et brutale.
