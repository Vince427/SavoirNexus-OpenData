---
type: game
id: lies-of-p
title: "Lies of P"
lang: fr
platforms: [pc, playstation, xbox]
genres: [action, rpg]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2023-09-19
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1627720/header.jpg
published_by: /domains/games/orgs/neowiz
wikidata_id: Q109820884
developer: "Round 8 Studio"
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium, action, rpg]
observations:
  - id: lies-of-p:obs-coffre-aleatoire-01
    author: audit-rpg-solo-batch2
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-rpg-solo-batch2-gameplay-audit.md
    statement: "Aucun coffre aléatoire payant, pas de boîtes surprises ni de tirage au sort."
    evidence:
      - source_url: https://store.steampowered.com/app/1627720/Lies_of_P/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1627720/Lies_of_P/
        quote: "Audit structurel [coffre-aleatoire] sur lies-of-p : achat unique premium sans caisses de butin aléatoires ni tirages payants."
  - id: lies-of-p:obs-monnaie-intermediaire-01
    author: audit-rpg-solo-batch2
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-rpg-solo-batch2-gameplay-audit.md
    statement: "L'Ergo est la seule substance d'échange et de montée de niveau, récoltée sur les marionnettes déchaînées et les carcasses de Krat."
    evidence:
      - source_url: https://store.steampowered.com/app/1627720/Lies_of_P/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1627720/Lies_of_P/
        quote: "Audit structurel [monnaie-intermediaire] sur lies-of-p : économie strictement interne au gameplay sans vente de devises virtuelles."
  - id: lies-of-p:obs-passe-saisonnier-expirant-01
    author: audit-rpg-solo-batch2
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-rpg-solo-batch2-gameplay-audit.md
    statement: "Jeu d'action solo sans limitation de temps ni saisonnalité artificielle imposée."
    evidence:
      - source_url: https://store.steampowered.com/app/1627720/Lies_of_P/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1627720/Lies_of_P/
        quote: "Audit structurel [passe-saisonnier-expirant] sur lies-of-p : contenu intégralement pérenne sans passe saisonnier expirant."
  - id: lies-of-p:obs-fausse-urgence-01
    author: audit-rpg-solo-batch2
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-rpg-solo-batch2-gameplay-audit.md
    statement: "Jeu d'action solo sans limitation de temps ni saisonnalité artificielle imposée."
    evidence:
      - source_url: https://store.steampowered.com/app/1627720/Lies_of_P/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1627720/Lies_of_P/
        quote: "Audit structurel [fausse-urgence] sur lies-of-p : absence de boutique éphémère ou de compte à rebours promotionnel."
  - id: lies-of-p:obs-avantage-competitif-payant-01
    author: audit-rpg-solo-batch2
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-rpg-solo-batch2-gameplay-audit.md
    statement: "Lames, poignées et bras de légion (Fulgurant, Fil de marionnette) s'assemblent et s'améliorent via l'établi d'Eugénie à l'Hôtel Krat sans paiement réel."
    evidence:
      - source_url: https://store.steampowered.com/app/1627720/Lies_of_P/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1627720/Lies_of_P/
        quote: "Audit structurel [avantage-competitif-payant] sur lies-of-p : progression fondée uniquement sur le jeu sans avantage achetable."
  - id: lies-of-p:obs-systeme-energie-01
    author: audit-rpg-solo-batch2
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-rpg-solo-batch2-gameplay-audit.md
    statement: "Sessions de jeu illimitées sans jauge d'endurance ni minuterie de rechargement payante."
    evidence:
      - source_url: https://store.steampowered.com/app/1627720/Lies_of_P/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1627720/Lies_of_P/
        quote: "Audit structurel [systeme-energie] sur lies-of-p : accès continu aux parties sans système de vies ou d'énergie payant."

  - id: lies-of-p:obs-violence-graphique-01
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
      - source_url: https://store.steampowered.com/app/1627720/Lies_of_P/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1627720/Lies_of_P/
        quote: "Vérification Steam content_descriptors [id=2 Frequent Violence or Gore] sur lies-of-p (Lies of P) : violence graphique et gore explicites déclarés."
---

# Lies of P

Action-RPG sous tension inspiré de l'histoire de Pinocchio dans une cité Belle Époque en ruines.
