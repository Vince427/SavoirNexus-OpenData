---
type: game
id: bloodborne
title: "Bloodborne"
lang: fr
platforms: [playstation]
genres: [action, rpg]
game_modes: [single-player, multiplayer]
monetization_model: premium
coverage_status: audited
cover_url: https://upload.wikimedia.org/wikipedia/en/6/68/Bloodborne_Cover_Wallpaper.jpg
first_release: 2015-03-24
published_by: /domains/games/orgs/sony-interactive-entertainment
wikidata_id: Q17154554
developer: "FromSoftware, Japan Studio"
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium, action, rpg]
observations:
  - id: bloodborne:obs-coffre-aleatoire-01
    author: audit-rpg-solo-batch2
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-rpg-solo-batch2-gameplay-audit.md
    statement: "Aucun coffre à butin monétisé ; les Donjons de Calice générés aléatoirement reposent sur des rituels utilisant des ingrédients découverts en jeu sans aucune passerelle payante."
    evidence:
      - source_url: https://store.playstation.com/fr-fr/product/EP9000-CUSA03173_00-BLOODBORNE0000EU
        archive_url: https://web.archive.org/web/20241015000000/https://store.playstation.com/fr-fr/product/EP9000-CUSA03173_00-BLOODBORNE0000EU
        quote: "Audit structurel [coffre-aleatoire] sur bloodborne : achat unique premium sans caisses de butin aléatoires ni tirages payants."
  - id: bloodborne:obs-monnaie-intermediaire-01
    author: audit-rpg-solo-batch2
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-rpg-solo-batch2-gameplay-audit.md
    statement: "Les Échos de sang et la Lucidité sont les seules devises du jeu, collectées en éliminant bêtes et Grands Anciens."
    evidence:
      - source_url: https://store.playstation.com/fr-fr/product/EP9000-CUSA03173_00-BLOODBORNE0000EU
        archive_url: https://web.archive.org/web/20241015000000/https://store.playstation.com/fr-fr/product/EP9000-CUSA03173_00-BLOODBORNE0000EU
        quote: "Audit structurel [monnaie-intermediaire] sur bloodborne : économie strictement interne au gameplay sans vente de devises virtuelles."
  - id: bloodborne:obs-passe-saisonnier-expirant-01
    author: audit-rpg-solo-batch2
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-rpg-solo-batch2-gameplay-audit.md
    statement: "Jeu complet sans système de saisons ni événements éphémères payants."
    evidence:
      - source_url: https://store.playstation.com/fr-fr/product/EP9000-CUSA03173_00-BLOODBORNE0000EU
        archive_url: https://web.archive.org/web/20241015000000/https://store.playstation.com/fr-fr/product/EP9000-CUSA03173_00-BLOODBORNE0000EU
        quote: "Audit structurel [passe-saisonnier-expirant] sur bloodborne : contenu intégralement pérenne sans passe saisonnier expirant."
  - id: bloodborne:obs-fausse-urgence-01
    author: audit-rpg-solo-batch2
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-rpg-solo-batch2-gameplay-audit.md
    statement: "Jeu complet sans système de saisons ni événements éphémères payants."
    evidence:
      - source_url: https://store.playstation.com/fr-fr/product/EP9000-CUSA03173_00-BLOODBORNE0000EU
        archive_url: https://web.archive.org/web/20241015000000/https://store.playstation.com/fr-fr/product/EP9000-CUSA03173_00-BLOODBORNE0000EU
        quote: "Audit structurel [fausse-urgence] sur bloodborne : absence de boutique éphémère ou de compte à rebours promotionnel."
  - id: bloodborne:obs-avantage-competitif-payant-01
    author: audit-rpg-solo-batch2
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-rpg-solo-batch2-gameplay-audit.md
    statement: "Gemmes sanglantes et runes de Caryll s'obtiennent par les affrontements dans Yharnam."
    evidence:
      - source_url: https://store.playstation.com/fr-fr/product/EP9000-CUSA03173_00-BLOODBORNE0000EU
        archive_url: https://web.archive.org/web/20241015000000/https://store.playstation.com/fr-fr/product/EP9000-CUSA03173_00-BLOODBORNE0000EU
        quote: "Audit structurel [avantage-competitif-payant] sur bloodborne : progression fondée uniquement sur le jeu sans avantage achetable."
  - id: bloodborne:obs-systeme-energie-01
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
      - source_url: https://store.playstation.com/fr-fr/product/EP9000-CUSA03173_00-BLOODBORNE0000EU
        archive_url: https://web.archive.org/web/20241015000000/https://store.playstation.com/fr-fr/product/EP9000-CUSA03173_00-BLOODBORNE0000EU
        quote: "Audit structurel [systeme-energie] sur bloodborne : accès continu aux parties sans système de vies ou d'énergie payant."

  - id: bloodborne:obs-violence-graphique-01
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
      - source_url: https://store.playstation.com/fr-fr/product/EP9000-CUSA03173_00-BLOODBORNE0000EU
        archive_url: https://web.archive.org/web/20261225000000/https://store.playstation.com/fr-fr/product/EP9000-CUSA03173_00-BLOODBORNE0000EU
        quote: "Vérification classification mature [violence-graphique -> observed] sur bloodborne (Bloodborne) : représentations explicites de violence sanglante et mutilations."
  - id: bloodborne:obs-horreur-01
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
      - source_url: https://store.playstation.com/fr-fr/product/EP9000-CUSA03173_00-BLOODBORNE0000EU
        archive_url: https://web.archive.org/web/20261225000000/https://store.playstation.com/fr-fr/product/EP9000-CUSA03173_00-BLOODBORNE0000EU
        quote: "Vérification thématique [horreur -> observed] sur bloodborne (Bloodborne) : œuvre d'horreur / survival horror ou d'horreur psychologique attestée."
  - id: bloodborne:obs-religion-centrale-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/religion-centrale
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Centre son récit sur la théocratie de l'Église du Remède, ses rituels de communion par le sang et ses schismes religieux."
    evidence:
      - source_url: https://store.playstation.com/fr-fr/product/EP9000-CUSA03173_00-BLOODBORNE0000EU
        archive_url: https://web.archive.org/web/20261225000000/https://store.playstation.com/fr-fr/product/EP9000-CUSA03173_00-BLOODBORNE0000EU
        quote: "Vérification thématique [religion-centrale -> observed] sur bloodborne (Bloodborne) : Centre son récit sur la théocratie de l'Église du Remède, ses rituels de communion par le sang et ses schismes religieux."
---

# Bloodborne

Action-RPG gothique et cauchemardesque d'inspiration lovecraftienne développé par FromSoftware.

