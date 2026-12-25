---
type: game
id: dredge
title: DREDGE
lang: fr
platforms: [pc]
genres: [adventure, rpg]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2023-03-30
cover_url: https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1562430/header.jpg?t=1780479732
published_by: /domains/games/orgs/team17
wikidata_id: Q117353457
wikidata_status: verified
metadata_provenance: "Wikidata (CC0) / Steam API"
tags: [jeu, premium, adventure, rpg]
observations:
  - id: dredge:obs-coffre-aleatoire-01
    author: audit-solo-unique-batch3
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-solo-unique-batch3-gameplay-audit.md
    statement: "Le dragage d'épaves et la pêche aux aberrations s'effectuent par mini-jeux de timing diégétiques gratuits. Zéro coffre ou loterie payante."
    evidence:
      - source_url: https://store.steampowered.com/app/1562430/DREDGE/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1562430/DREDGE/
        quote: "Audit structurel [coffre-aleatoire] sur dredge : achat unique premium sans caisses de butin aléatoires ni tirages payants."
  - id: dredge:obs-monnaie-intermediaire-01
    author: audit-solo-unique-batch3
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-solo-unique-batch3-gameplay-audit.md
    statement: "L'argent gagné à la poissonnerie sert exclusivement à réparer la coque et acheter du matériel auprès des marchands insulaires ; aucune monnaie virtuelle payante."
    evidence:
      - source_url: https://store.steampowered.com/app/1562430/DREDGE/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1562430/DREDGE/
        quote: "Audit structurel [monnaie-intermediaire] sur dredge : économie strictement interne au gameplay sans vente de devises virtuelles."
  - id: dredge:obs-passe-saisonnier-expirant-01
    author: audit-solo-unique-batch3
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-solo-unique-batch3-gameplay-audit.md
    statement: "Aucune formule d'abonnement ou de passe de saison temporaire."
    evidence:
      - source_url: https://store.steampowered.com/app/1562430/DREDGE/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1562430/DREDGE/
        quote: "Audit structurel [passe-saisonnier-expirant] sur dredge : contenu intégralement pérenne sans passe saisonnier expirant."
  - id: dredge:obs-fausse-urgence-01
    author: audit-solo-unique-batch3
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-solo-unique-batch3-gameplay-audit.md
    statement: "Le cycle jour/nuit et la jauge de panique nocturne relèvent de la mise en scène d'horreur atmosphérique et ne comportent aucune contrainte d'achat éphémère."
    evidence:
      - source_url: https://store.steampowered.com/app/1562430/DREDGE/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1562430/DREDGE/
        quote: "Audit structurel [fausse-urgence] sur dredge : absence de boutique éphémère ou de compte à rebours promotionnel."
  - id: dredge:obs-avantage-competitif-payant-01
    author: audit-solo-unique-batch3
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-solo-unique-batch3-gameplay-audit.md
    statement: "Jeu solo pur. Les extensions payantes « The Pale Reach » et « The Iron Rig » sont des DLCs d'extension narrative traditionnels à prix fixe sans éléments pay-to-win."
    evidence:
      - source_url: https://store.steampowered.com/app/1562430/DREDGE/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1562430/DREDGE/
        quote: "Audit structurel [avantage-competitif-payant] sur dredge : progression fondée uniquement sur le jeu sans avantage achetable."
  - id: dredge:obs-systeme-energie-01
    author: audit-solo-unique-batch3
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-solo-unique-batch3-gameplay-audit.md
    statement: "Le joueur peut naviguer, pêcher et explorer sans aucune limite de temps de session réelle."
    evidence:
      - source_url: https://store.steampowered.com/app/1562430/DREDGE/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1562430/DREDGE/
        quote: "Audit structurel [systeme-energie] sur dredge : accès continu aux parties sans système de vies ou d'énergie payant."

  - id: dredge:obs-horreur-01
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
      - source_url: https://store.steampowered.com/app/1562430/DREDGE/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1562430/DREDGE/
        quote: "Vérification thématique [horreur -> observed] sur dredge (DREDGE) : œuvre d'horreur / survival horror ou d'horreur psychologique attestée."
---

# DREDGE

DREDGE est une aventure solo de pêche en eau trouble. Vendez votre prix, améliorez votre bateau et faites glisser les profondeurs pour y dénicher des secrets enfouis depuis la nuit des temps.
