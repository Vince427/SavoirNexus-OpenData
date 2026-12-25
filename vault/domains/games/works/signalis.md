---
type: game
id: signalis
title: "SIGNALIS"
lang: fr
platforms: [pc, playstation, xbox, nintendo-switch]
genres: [horror, survival]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2022-10-27
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1262350/header.jpg
published_by: /domains/games/orgs/humble-games
wikidata_id: Q109828410
developer: "rose-engine"
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium, horror, survival]
observations:
  - id: signalis:obs-coffre-aleatoire-01
    author: audit-solo-unique-batch3
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-solo-unique-batch3-gameplay-audit.md
    statement: "Zéro caisse de butin ou tirage aléatoire payant. Les coffres-forts et boîtes verrouillées en jeu nécessitent le déchiffrement de documents et fréquences radio diégétiques."
    evidence:
      - source_url: https://store.steampowered.com/app/1262350/SIGNALIS/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1262350/SIGNALIS/
        quote: "Audit structurel [coffre-aleatoire] sur signalis : achat unique premium sans caisses de butin aléatoires ni tirages payants."
  - id: signalis:obs-monnaie-intermediaire-01
    author: audit-solo-unique-batch3
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-solo-unique-batch3-gameplay-audit.md
    statement: "Aucun achat intégré ni devise payante. La gestion des cartouches, trousses de soins et pièces de rechange relève strictement de la survie en jeu."
    evidence:
      - source_url: https://store.steampowered.com/app/1262350/SIGNALIS/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1262350/SIGNALIS/
        quote: "Audit structurel [monnaie-intermediaire] sur signalis : économie strictement interne au gameplay sans vente de devises virtuelles."
  - id: signalis:obs-passe-saisonnier-expirant-01
    author: audit-solo-unique-batch3
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-solo-unique-batch3-gameplay-audit.md
    statement: "Survival-horror classique à récit fermé, sans passe de combat ni événement temporel."
    evidence:
      - source_url: https://store.steampowered.com/app/1262350/SIGNALIS/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1262350/SIGNALIS/
        quote: "Audit structurel [passe-saisonnier-expirant] sur signalis : contenu intégralement pérenne sans passe saisonnier expirant."
  - id: signalis:obs-fausse-urgence-01
    author: audit-solo-unique-batch3
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-solo-unique-batch3-gameplay-audit.md
    statement: "Zéro compte à rebours commercial ou boutique en ligne éphémère."
    evidence:
      - source_url: https://store.steampowered.com/app/1262350/SIGNALIS/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1262350/SIGNALIS/
        quote: "Audit structurel [fausse-urgence] sur signalis : absence de boutique éphémère ou de compte à rebours promotionnel."
  - id: signalis:obs-avantage-competitif-payant-01
    author: audit-solo-unique-batch3
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-solo-unique-batch3-gameplay-audit.md
    statement: "Jeu solo pur d'auteur, aucun bonus de statistiques, pack d'armes ou extension d'inventaire payante."
    evidence:
      - source_url: https://store.steampowered.com/app/1262350/SIGNALIS/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1262350/SIGNALIS/
        quote: "Audit structurel [avantage-competitif-payant] sur signalis : progression fondée uniquement sur le jeu sans avantage achetable."
  - id: signalis:obs-systeme-energie-01
    author: audit-solo-unique-batch3
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-solo-unique-batch3-gameplay-audit.md
    statement: "Parties libres et sauvegardes manuelles illimitées en salles sécurisées sans restriction de temps."
    evidence:
      - source_url: https://store.steampowered.com/app/1262350/SIGNALIS/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1262350/SIGNALIS/
        quote: "Audit structurel [systeme-energie] sur signalis : accès continu aux parties sans système de vies ou d'énergie payant."

  - id: signalis:obs-violence-graphique-01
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
      - source_url: https://store.steampowered.com/app/1262350/SIGNALIS/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1262350/SIGNALIS/
        quote: "Vérification Steam content_descriptors [id=2 Frequent Violence or Gore] sur signalis (SIGNALIS) : violence graphique et gore explicites déclarés."
  - id: signalis:obs-horreur-01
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
      - source_url: https://store.steampowered.com/app/1262350/SIGNALIS/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1262350/SIGNALIS/
        quote: "Vérification thématique [horreur -> observed] sur signalis (SIGNALIS) : œuvre d'horreur / survival horror ou d'horreur psychologique attestée."
  - id: signalis:obs-suicide-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/suicide
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Explore explicitement le désespoir suicidaire, le traumatisme et le sacrifice de soi dans son horreur psychologique."
    evidence:
      - source_url: https://store.steampowered.com/app/1262350/SIGNALIS/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1262350/SIGNALIS/
        quote: "Vérification thématique [suicide -> observed] sur signalis (SIGNALIS) : Explore explicitement le désespoir suicidaire, le traumatisme et le sacrifice de soi dans son horreur psychologique."
---

# SIGNALIS

Survival-horror rétro dystopique et mélancolique inspiré de Silent Hill et Resident Evil.
