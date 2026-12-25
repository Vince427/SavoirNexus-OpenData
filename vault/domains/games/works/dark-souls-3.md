---
type: game
id: dark-souls-3
title: "Dark Souls III"
lang: fr
platforms: [pc, playstation, xbox]
genres: [rpg, action]
game_modes: [single-player, multiplayer, co-op]
monetization_model: premium
coverage_status: audited
first_release: 2016-03-24
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/374320/header.jpg
published_by: /domains/games/orgs/bandai-namco
wikidata_id: Q20112508
developer: "FromSoftware"
metadata_provenance: "Wikidata (CC0)"
aliases:
  - "DS3"
tags: [jeu, premium, rpg, action]
observations:
  - id: dark-souls-3:obs-coffre-aleatoire-01
    author: audit-rpg-solo-batch2
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-rpg-solo-batch2-gameplay-audit.md
    statement: "Aucun tirage de coffre payant ; présence uniquement de coffres diégétiques et de mimics en jeu."
    evidence:
      - source_url: https://store.steampowered.com/app/374320/DARK_SOULS_III/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/374320/DARK_SOULS_III/
        quote: "Audit structurel [coffre-aleatoire] sur dark-souls-3 : achat unique premium sans caisses de butin aléatoires ni tirages payants."
  - id: dark-souls-3:obs-monnaie-intermediaire-01
    author: audit-rpg-solo-batch2
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-rpg-solo-batch2-gameplay-audit.md
    statement: "Les Âmes servent d'unique monnaie d'échange auprès de la Servante de Lige-Feu et pour monter de niveau auprès de la Gardienne du Feu."
    evidence:
      - source_url: https://store.steampowered.com/app/374320/DARK_SOULS_III/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/374320/DARK_SOULS_III/
        quote: "Audit structurel [monnaie-intermediaire] sur dark-souls-3 : économie strictement interne au gameplay sans vente de devises virtuelles."
  - id: dark-souls-3:obs-passe-saisonnier-expirant-01
    author: audit-rpg-solo-batch2
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-rpg-solo-batch2-gameplay-audit.md
    statement: "Pas de passe de combat saisonnier expirant ni d'événements temporaires chronométrés."
    evidence:
      - source_url: https://store.steampowered.com/app/374320/DARK_SOULS_III/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/374320/DARK_SOULS_III/
        quote: "Audit structurel [passe-saisonnier-expirant] sur dark-souls-3 : contenu intégralement pérenne sans passe saisonnier expirant."
  - id: dark-souls-3:obs-fausse-urgence-01
    author: audit-rpg-solo-batch2
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-rpg-solo-batch2-gameplay-audit.md
    statement: "Pas de passe de combat saisonnier expirant ni d'événements temporaires chronométrés."
    evidence:
      - source_url: https://store.steampowered.com/app/374320/DARK_SOULS_III/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/374320/DARK_SOULS_III/
        quote: "Audit structurel [fausse-urgence] sur dark-souls-3 : absence de boutique éphémère ou de compte à rebours promotionnel."
  - id: dark-souls-3:obs-avantage-competitif-payant-01
    author: audit-rpg-solo-batch2
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-rpg-solo-batch2-gameplay-audit.md
    statement: "Les armes de boss, braises et anneaux sont découverts par l'exploration et les serments multijoueurs (Lames de la Lune Noire, Phalanges de Rosaria) sans boutique payante."
    evidence:
      - source_url: https://store.steampowered.com/app/374320/DARK_SOULS_III/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/374320/DARK_SOULS_III/
        quote: "Audit structurel [avantage-competitif-payant] sur dark-souls-3 : progression fondée uniquement sur le jeu sans avantage achetable."
  - id: dark-souls-3:obs-systeme-energie-01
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
      - source_url: https://store.steampowered.com/app/374320/DARK_SOULS_III/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/374320/DARK_SOULS_III/
        quote: "Audit structurel [systeme-energie] sur dark-souls-3 : accès continu aux parties sans système de vies ou d'énergie payant."

  - id: dark-souls-3:obs-violence-graphique-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/violence-graphique
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Dépeint des scènes explicites de violence graphique, blessures réalistes ou mutilations (classification mature PEGI 18 / ESRB M Blood & Gore)."
    evidence:
      - source_url: https://store.steampowered.com/app/374320/DARK_SOULS_III/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/374320/DARK_SOULS_III/
        quote: "Vérification classification mature [violence-graphique -> observed] sur dark-souls-3 (Dark Souls III) : représentations explicites de violence sanglante et mutilations."
  - id: dark-souls-3:obs-religion-centrale-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/religion-centrale
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Met au premier plan la Cathédrale des Profondeurs, les clergés déchus et la crise du dogme de l'Âge du Feu."
    evidence:
      - source_url: https://store.steampowered.com/app/374320/DARK_SOULS_III/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/374320/DARK_SOULS_III/
        quote: "Vérification thématique [religion-centrale -> observed] sur dark-souls-3 (Dark Souls III) : Met au premier plan la Cathédrale des Profondeurs, les clergés déchus et la crise du dogme de l'Âge du Feu."
---

# Dark Souls III

Conclusion sombre et grandiose de la trilogie culte d'action-RPG de FromSoftware.
