---
type: game
id: katana-zero
title: "Katana Zero"
lang: fr
platforms: [pc, xbox, nintendo-switch]
genres: [action, platformer]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2019-04-18
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/460950/header.jpg
published_by: /domains/games/orgs/devolver-digital
wikidata_id: Q33101548
developer: "askiisoft"
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium, action, platformer]
observations:
  - id: katana-zero:obs-coffre-aleatoire-01
    author: audit-solo-unique-batch3
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-solo-unique-batch3-gameplay-audit.md
    statement: "Zéro caisse ou tirage payant. Les clés et épées secrètes se débloquent par des performances d'infiltration et des choix scénaristiques précis en mission."
    evidence:
      - source_url: https://store.steampowered.com/app/460950/Katana_ZERO/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/460950/Katana_ZERO/
        quote: "Audit structurel [coffre-aleatoire] sur katana-zero : achat unique premium sans caisses de butin aléatoires ni tirages payants."
  - id: katana-zero:obs-monnaie-intermediaire-01
    author: audit-solo-unique-batch3
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-solo-unique-batch3-gameplay-audit.md
    statement: "Aucune boutique in-game ni monnaie virtuelle payante. Le chronos n'est qu'un élément diégétique de l'intrigue."
    evidence:
      - source_url: https://store.steampowered.com/app/460950/Katana_ZERO/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/460950/Katana_ZERO/
        quote: "Audit structurel [monnaie-intermediaire] sur katana-zero : économie strictement interne au gameplay sans vente de devises virtuelles."
  - id: katana-zero:obs-passe-saisonnier-expirant-01
    author: audit-solo-unique-batch3
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-solo-unique-batch3-gameplay-audit.md
    statement: "Action-platformer narratif fermé, aucun passe de combat ni saison temporaire."
    evidence:
      - source_url: https://store.steampowered.com/app/460950/Katana_ZERO/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/460950/Katana_ZERO/
        quote: "Audit structurel [passe-saisonnier-expirant] sur katana-zero : contenu intégralement pérenne sans passe saisonnier expirant."
  - id: katana-zero:obs-fausse-urgence-01
    author: audit-solo-unique-batch3
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-solo-unique-batch3-gameplay-audit.md
    statement: "La planification des éliminations en bullet-time et les dialogues à interruption relèvent de la mise en scène stylistique sans sollicitation commerciale."
    evidence:
      - source_url: https://store.steampowered.com/app/460950/Katana_ZERO/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/460950/Katana_ZERO/
        quote: "Audit structurel [fausse-urgence] sur katana-zero : absence de boutique éphémère ou de compte à rebours promotionnel."
  - id: katana-zero:obs-avantage-competitif-payant-01
    author: audit-solo-unique-batch3
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-solo-unique-batch3-gameplay-audit.md
    statement: "Expérience solo pure axée sur le die-and-retry ; zéro équipement pay-to-win."
    evidence:
      - source_url: https://store.steampowered.com/app/460950/Katana_ZERO/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/460950/Katana_ZERO/
        quote: "Audit structurel [avantage-competitif-payant] sur katana-zero : progression fondée uniquement sur le jeu sans avantage achetable."
  - id: katana-zero:obs-systeme-energie-01
    author: audit-solo-unique-batch3
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-solo-unique-batch3-gameplay-audit.md
    statement: "Répétition instantanée des séquences de combat sans aucune restriction d'énergie ou de temps."
    evidence:
      - source_url: https://store.steampowered.com/app/460950/Katana_ZERO/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/460950/Katana_ZERO/
        quote: "Audit structurel [systeme-energie] sur katana-zero : accès continu aux parties sans système de vies ou d'énergie payant."

  - id: katana-zero:obs-violence-graphique-01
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
      - source_url: https://store.steampowered.com/app/460950/Katana_ZERO/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/460950/Katana_ZERO/
        quote: "Vérification Steam content_descriptors [id=2 Frequent Violence or Gore] sur katana-zero (Katana Zero) : violence graphique et gore explicites déclarés."
---

# Katana Zero

Jeu d'action néo-noir ultra-rapide mettant en scène un assassin maniant le katana et le temps.
