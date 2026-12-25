---
type: game
id: omori
title: "OMORI"
lang: fr
platforms: [pc, playstation, xbox, nintendo-switch]
genres: [rpg, horror]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2020-12-25
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1150690/header.jpg
published_by: /domains/games/orgs/omocat
wikidata_id: Q104522032
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium, rpg, horror]
observations:
  - id: omori:obs-coffre-aleatoire-01
    author: audit-solo-unique-batch3
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-solo-unique-batch3-gameplay-audit.md
    statement: "Les melons et coffres du Headspace s'ouvrent gratuitement pour obtenir des bonbons et objets de combat. Zéro loot box payante."
    evidence:
      - source_url: https://store.steampowered.com/app/1150690/OMORI/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1150690/OMORI/
        quote: "Audit structurel [coffre-aleatoire] sur omori : achat unique premium sans caisses de butin aléatoires ni tirages payants."
  - id: omori:obs-monnaie-intermediaire-01
    author: audit-solo-unique-batch3
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-solo-unique-batch3-gameplay-audit.md
    statement: "Les clams (devises de l'espace onirique) et les dollars de la vie réelle s'acquièrent uniquement via des combats ou petits boulots diégétiques ; aucun achat intégré de monnaie."
    evidence:
      - source_url: https://store.steampowered.com/app/1150690/OMORI/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1150690/OMORI/
        quote: "Audit structurel [monnaie-intermediaire] sur omori : économie strictement interne au gameplay sans vente de devises virtuelles."
  - id: omori:obs-passe-saisonnier-expirant-01
    author: audit-solo-unique-batch3
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-solo-unique-batch3-gameplay-audit.md
    statement: "RPG psychologique d'auteur fermé et complet à l'achat, aucun abonnement ou calendrier d'événements."
    evidence:
      - source_url: https://store.steampowered.com/app/1150690/OMORI/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1150690/OMORI/
        quote: "Audit structurel [passe-saisonnier-expirant] sur omori : contenu intégralement pérenne sans passe saisonnier expirant."
  - id: omori:obs-fausse-urgence-01
    author: audit-solo-unique-batch3
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-solo-unique-batch3-gameplay-audit.md
    statement: "Système de combat au tour par tour centré sur les émotions sans chronomètre commercial ni offres éphémères."
    evidence:
      - source_url: https://store.steampowered.com/app/1150690/OMORI/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1150690/OMORI/
        quote: "Audit structurel [fausse-urgence] sur omori : absence de boutique éphémère ou de compte à rebours promotionnel."
  - id: omori:obs-avantage-competitif-payant-01
    author: audit-solo-unique-batch3
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-solo-unique-batch3-gameplay-audit.md
    statement: "Jeu narratif solo pur sans objets pay-to-win."
    evidence:
      - source_url: https://store.steampowered.com/app/1150690/OMORI/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1150690/OMORI/
        quote: "Audit structurel [avantage-competitif-payant] sur omori : progression fondée uniquement sur le jeu sans avantage achetable."
  - id: omori:obs-systeme-energie-01
    author: audit-solo-unique-batch3
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-solo-unique-batch3-gameplay-audit.md
    statement: "Progression libre entre le monde des rêves et la réalité sans limitation de session de jeu."
    evidence:
      - source_url: https://store.steampowered.com/app/1150690/OMORI/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1150690/OMORI/
        quote: "Audit structurel [systeme-energie] sur omori : accès continu aux parties sans système de vies ou d'énergie payant."

  - id: omori:obs-horreur-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/horreur
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Repose sur un climat de terreur soutenu, d'épouvante ou d'horreur psychologique intense destiné à provoquer l'effroi chez le joueur."
    evidence:
      - source_url: https://store.steampowered.com/app/1150690/OMORI/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1150690/OMORI/
        quote: "Vérification thématique [horreur -> observed] sur omori (OMORI) : œuvre d'horreur / survival horror ou d'horreur psychologique attestée."
  - id: omori:obs-suicide-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/suicide
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Le récit central aborde explicitement le suicide, l'automutilation et la dépression sévère avec avertissement de contenu officiel."
    evidence:
      - source_url: https://store.steampowered.com/app/1150690/OMORI/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1150690/OMORI/
        quote: "Vérification thématique [suicide -> observed] sur omori (OMORI) : Le récit central aborde explicitement le suicide, l'automutilation et la dépression sévère avec avertissement de contenu officiel."
---

# OMORI

RPG d'horreur psychologique bouleversant explorant l'amitié, le deuil et les traumatismes intérieurs.
