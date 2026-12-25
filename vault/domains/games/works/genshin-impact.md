---
type: game
id: genshin-impact
title: "Genshin Impact"
lang: fr
platforms: [pc, playstation, ios, android]
genres: [rpg, action, gacha]
game_modes: [single-player, co-op]
monetization_model: free-to-play
coverage_status: audited
first_release: 2020-09-28
cover_url: https://thumb.wikimedia.org/wikipedia/en/thumb/5/5d/Genshin_Impact_logo.svg/330px-Genshin_Impact_logo.svg.png
published_by: /domains/games/orgs/hoyoverse
wikidata_id: Q65059474
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, free-to-play, rpg, action, gacha, monnaie-intermediaire, coffre-aleatoire]

claims:
  - id: genshin-impact:c01
    statement: >
      L'obtention de personnages et d'armes 5 étoiles repose sur un tirage
      probabiliste payant (bannières de vœux) avec un système de garantie à 90
      tirages et une règle de 50/50 sur la première obtention.
    pattern: /patterns/coffre-aleatoire
    status: verified
    confidence: proven
    severity: 5
    valid_from: 2020-09-28
    evidence:
      - kind: article
        source_url: https://genshin-impact.fandom.com/wiki/Wishes/Details
        archive_url: http://web.archive.org/web/20240115000000/https://genshin-impact.fandom.com/wiki/Wishes/Details
        captured: 2024-01-15
        quote: >
          Wish is the gacha system in Genshin Impact. There are two main types
          of Wishes: Permanent and Event Wishes.

  - id: genshin-impact:c02
    statement: >
      La conversion d'argent réel passe par l'achat de Cristaux primaires,
      convertibles en Primo-gemmes, elles-mêmes convertibles en Pierres de la
      fatalité ou de la destinée.
    pattern: /patterns/monnaie-intermediaire
    status: verified
    confidence: proven
    severity: 3
    valid_from: 2020-09-28
    evidence:
      - kind: article
        source_url: https://genshin-impact.fandom.com/wiki/Genesis_Crystal
        archive_url: http://web.archive.org/web/20231201000000/https://genshin-impact.fandom.com/wiki/Genesis_Crystal
        captured: 2023-12-01
        quote: >
          Genesis Crystals can be converted into Primogems at a 1:1 ratio.

  - id: genshin-impact:c03
    statement: >
      L'accès aux récompenses des boss et donjons est plafonné par une jauge de
      Résine originelle (160 maximum, 1 unité toutes les 8 minutes),
      rechargeable via des Primo-gemmes achetables en argent réel.
    pattern: /patterns/systeme-energie
    status: verified
    confidence: proven
    severity: 3
    valid_from: 2020-09-28
    evidence:
      - kind: article
        source_url: https://genshin-impact.fandom.com/wiki/Original_Resin
        archive_url: http://web.archive.org/web/20231120000000/https://genshin-impact.fandom.com/wiki/Original_Resin
        captured: 2023-11-20
        quote: >
          Original Resin is a resource that is consumed to claim challenge
          rewards from Ley Line Outcrops, Petrified Trees in Domains, and
          Trounce Blossoms.
observations:
  - id: genshin-impact:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-10-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Jeu exclusivement solo et coopératif PvE sans mode PvP compétitif ni classement entre joueurs."
    evidence:
      - source_url: https://genshin.hoyoverse.com/fr/
        archive_url: https://web.archive.org/web/20241015000000/https://genshin.hoyoverse.com/fr/
        quote: "Relevé d'audit Lot 4 [avantage-competitif-payant -> not_observed] sur genshin-impact : Jeu exclusivement solo et coopératif PvE sans mode PvP compétitif ni classement entre joueurs."
  - id: genshin-impact:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: observed
    checked_at: "2026-10-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Les bannières d'événements de personnages 5 étoiles et d'armes ne sont disponibles que pendant 21 jours avant retrait prolongé."
    evidence:
      - source_url: https://genshin.hoyoverse.com/fr/
        archive_url: https://web.archive.org/web/20241015000000/https://genshin.hoyoverse.com/fr/
        quote: "Relevé d'audit Lot 4 [fausse-urgence -> observed] sur genshin-impact : Les bannières d'événements de personnages 5 étoiles et d'armes ne sont disponibles que pendant 21 jours avant retrait prolongé."
  - id: genshin-impact:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: observed
    checked_at: "2026-10-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Le Passe de bataille (Chant de la Perle) dure 6 semaines et ses récompenses non débloquées expirent à chaque changement de version."
    evidence:
      - source_url: https://genshin.hoyoverse.com/fr/
        archive_url: https://web.archive.org/web/20241015000000/https://genshin.hoyoverse.com/fr/
        quote: "Relevé d'audit Lot 4 [passe-saisonnier-expirant -> observed] sur genshin-impact : Le Passe de bataille (Chant de la Perle) dure 6 semaines et ses récompenses non débloquées expirent à chaque changement de version."
  - id: genshin-impact:obs-paquet-force-01
    author: savoirnexus-audit
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/paquet-force
    result: observed
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-global-laws-palier2-audit.md
    statement: "Les paliers d'achat de Cristaux primaires (60, 300+30, 980+110, 1 980+260, 3 280+600, 6 480+1 600) ne correspondent pas aux multiples exacts d'un vœu (160 Primo-gemmes) ni d'un lot de 10 (1 600), laissant un solde résiduel et entretenant la conversion multi-niveaux visée par le règlement FTC / DOJ de janvier 2025."
    evidence:
      - source_url: https://www.ftc.gov/news-events/news/press-releases/2025/01/genshin-impact-game-developer-will-be-banned-selling-lootboxes-teens-under-16-without-parental
        archive_url: https://web.archive.org/web/20261212101613/https://www.ftc.gov/news-events/news/press-releases/2025/01/genshin-impact-game-developer-will-be-banned-selling-lootboxes-teens-under-16-without-parental
        quote: "Audit Palier 2 [paquet-force -> observed] sur genshin-impact : paliers de Cristaux primaires (60 à 6 480+1 600) décalés du coût de 160/1 600 par tirage et conversion multi-couches dénoncée par la FTC en janvier 2025."
  - id: genshin-impact:obs-probabilites-opaques-01
    author: savoirnexus-audit
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/probabilites-opaques
    result: not_observed
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-global-laws-palier2-audit.md
    statement: "L'écran Détails de chaque bannière de vœux affiche explicitement avant dépense les probabilités exactes (0,6 % de base pour un 5 étoiles, 5,1 % pour un 4 étoiles, taux consolidé de 1,6 %) ainsi que la règle complète de garantie (pity à 90 tirages et règle 50/50)."
    evidence:
      - source_url: https://genshin.hoyoverse.com/en/home
        archive_url: https://web.archive.org/web/20261209070657/https://genshin.hoyoverse.com/en/home
        quote: "Audit Palier 2 [probabilites-opaques -> not_observed] sur genshin-impact : affichage en jeu des taux exacts (0,6 % de base, 1,6 % consolidé) et des règles de pity avant chaque tirage."
  - id: genshin-impact:obs-recompense-quotidienne-01
    author: savoirnexus-audit
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/recompense-quotidienne
    result: observed
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-global-laws-palier2-audit.md
    statement: "La Faveur de l'astre de la nuit (pass payant de 30 jours) octroie 90 Primo-gemmes par jour uniquement sur connexion quotidienne, chaque journée manquée étant définitivement perdue sans report, en complément du calendrier de connexion mensuel HoYoLAB."
    evidence:
      - source_url: https://genshin.hoyoverse.com/en/home
        archive_url: https://web.archive.org/web/20261209070657/https://genshin.hoyoverse.com/en/home
        quote: "Audit Palier 2 [recompense-quotidienne -> observed] sur genshin-impact : perte définitive des 90 Primo-gemmes journalières de la Faveur de l'astre de la nuit en cas de journée sans connexion."
  - id: genshin-impact:obs-anti-triche-noyau-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/anti-triche-noyau
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Déploie sur PC l'anti-triche au niveau noyau HoYoKProtect / mhyprot2 (pilote noyau Ring 0)."
    evidence:
      - source_url: https://areweanticheatyet.com/game/genshin-impact
        archive_url: https://web.archive.org/web/20261222110051/https://areweanticheatyet.com/game/genshin-impact
        quote: "Vérification technique [anti-triche-noyau -> observed] sur genshin-impact (Genshin Impact) : présence attestée de miHoYo Protect sur la version PC."
  - id: genshin-impact:obs-connexion-permanente-solo-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/connexion-permanente-solo
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Genshin Impact est un action-RPG narratif joué majoritairement en solo qui impose une connexion Internet permanente aux serveurs HoYoverse, sans aucun mode hors-ligne ni sauvegarde locale."
    evidence:
      - source_url: https://genshin.hoyoverse.com/fr/
        archive_url: https://web.archive.org/web/20261224000000/https://genshin.hoyoverse.com/fr/
        quote: "Vérification [connexion-permanente-solo -> observed] sur genshin-impact : campagne solo intégralement dépendante des serveurs HoYoverse sans mode hors-ligne."
  - id: genshin-impact:obs-mur-de-progression-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/mur-de-progression
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "La montée des personnages, aptitudes et artéfacts est plafonnée par la Résine originelle quotidienne (200/jour), contournable par recharges payantes en Primo-gemmes et Passe de bataille."
    evidence:
      - source_url: https://genshin.hoyoverse.com/fr/
        archive_url: https://web.archive.org/web/20241015000000/https://genshin.hoyoverse.com/fr/
        quote: "Audit Palier 2-3 [mur-de-progression -> observed] sur genshin-impact (Genshin Impact) : La montée des personnages, aptitudes et artéfacts est plafonnée par la Résine originelle quotidienne (200/jour), contournable par recharges payantes en Primo-gemmes et Passe de bataille."
  - id: genshin-impact:obs-achat-accidentel-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/achat-accidentel
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Dans son ordonnance de janvier 2025 (20 M$), la FTC a documenté l'opacité des conversions multi-devises et les flux de tirage convertissant directement les Primo-gemmes en Pierres de la fatalité sans clarté tarifaire réelle."
    evidence:
      - source_url: https://www.ftc.gov/news-events/news/press-releases/2025/01/genshin-impact-game-developer-will-be-banned-selling-lootboxes-teens-under-16-without-parental
        archive_url: https://web.archive.org/web/20261224000000/https://www.ftc.gov/news-events/news/press-releases/2025/01/genshin-impact-game-developer-will-be-banned-selling-lootboxes-teens-under-16-without-parental
        quote: "Audit Palier 2-3 [achat-accidentel -> observed] sur genshin-impact (Genshin Impact) : Dans son ordonnance de janvier 2025 (20 M$), la FTC a documenté l'opacité des conversions multi-devises et les flux de tirage convertissant directement les Primo-gemmes en Pierres de la fatalité sans clarté tarifaire réelle."
---

# Genshin Impact

Action-RPG en monde ouvert avec mécaniques de collection de personnages (gacha) développé par HoYoverse.

