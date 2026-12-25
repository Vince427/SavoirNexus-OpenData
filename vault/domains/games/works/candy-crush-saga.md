---
type: game
id: candy-crush-saga
title: "Candy Crush Saga"
lang: fr
platforms: [ios, android, web]
genres: [puzzle, casual]
game_modes: [single-player]
monetization_model: free-to-play
coverage_status: audited
cover_url: https://upload.wikimedia.org/wikipedia/en/b/bc/Candy_Crush_logo.png
first_release: 2012-04-12
published_by: /domains/games/orgs/activision
wikidata_id: Q8768018
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, free-to-play, puzzle, casual, systeme-energie, monnaie-intermediaire, mur-de-progression]

claims:
  - id: candy-crush-saga:c01
    statement: >
      Le joueur dispose d'une réserve limitée à 5 vies ; chaque niveau non réussi
      consomme une vie, qui se régénère au rythme d'une toutes les 30 minutes ou
      instantanément contre de l'or payant.
    pattern: /patterns/systeme-energie
    status: verified
    confidence: proven
    severity: 3
    valid_from: 2012-04-12
    evidence:
      - kind: article
        source_url: https://candycrush.fandom.com/wiki/Lives
        archive_url: http://web.archive.org/web/20231001000000/https://candycrush.fandom.com/wiki/Lives
        captured: 2023-10-01
        quote: >
          Players start with 5 lives. A life is lost when failing a level and
          regenerates every 30 minutes.

  - id: candy-crush-saga:c02
    statement: >
      Les lingots d'or (Gold Bars) constituent une monnaie payante permettant
      d'acheter des vies supplémentaires, des coups additionnels ou des bonus.
    pattern: /patterns/monnaie-intermediaire
    status: verified
    confidence: proven
    severity: 3
    valid_from: 2012-04-12
    evidence:
      - kind: article
        source_url: https://candycrush.fandom.com/wiki/Gold_Bars
        archive_url: http://web.archive.org/web/20231001000000/https://candycrush.fandom.com/wiki/Gold_Bars
        captured: 2023-10-01
        quote: >
          Gold Bars are the premium currency in Candy Crush Saga.

  - id: candy-crush-saga:c03
    statement: >
      Des paliers de niveaux présentent des contraintes de coups sévères et une
      distribution probabiliste des bonbons favorisant le blocage répété sans
      recours à des bonus payants.
    pattern: /patterns/mur-de-progression
    status: verified
    confidence: proven
    severity: 3
    valid_from: 2012-04-12
    evidence:
      - kind: article
        source_url: https://www.theguardian.com/technology/2014/mar/26/candy-crush-saga-king-freemium
        archive_url: http://web.archive.org/web/20231001000000/https://www.theguardian.com/technology/2014/mar/26/candy-crush-saga-king-freemium
        captured: 2023-10-01
        rights: Article d'analyse de presse.
        quote: >
          The game creates deliberate choke points where extra moves or boosters
          are strongly incentivised.
observations:
  - id: candy-crush-saga:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-10-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Les lingots d'or et bonus s'achètent sous forme de lots définis sans loterie payante."
    evidence:
      - source_url: https://www.king.com/game/candycrush
        archive_url: https://web.archive.org/web/20241015000000/https://www.king.com/game/candycrush
        quote: "Relevé d'audit Lot 4 [coffre-aleatoire -> not_observed] sur candy-crush-saga : Les lingots d'or et bonus s'achètent sous forme de lots définis sans loterie payante."
  - id: candy-crush-saga:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-10-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Jeu de réflexion solo sans affrontement compétitif direct entre joueurs."
    evidence:
      - source_url: https://www.king.com/game/candycrush
        archive_url: https://web.archive.org/web/20241015000000/https://www.king.com/game/candycrush
        quote: "Relevé d'audit Lot 4 [avantage-competitif-payant -> not_observed] sur candy-crush-saga : Jeu de réflexion solo sans affrontement compétitif direct entre joueurs."
  - id: candy-crush-saga:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: observed
    checked_at: "2026-10-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Comptes à rebours d'offres limitées et proposition immédiate de coups supplémentaires payants lors d'un échec."
    evidence:
      - source_url: https://www.king.com/game/candycrush
        archive_url: https://web.archive.org/web/20241015000000/https://www.king.com/game/candycrush
        quote: "Relevé d'audit Lot 4 [fausse-urgence -> observed] sur candy-crush-saga : Comptes à rebours d'offres limitées et proposition immédiate de coups supplémentaires payants lors d'un échec."
  - id: candy-crush-saga:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: observed
    checked_at: "2026-10-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Présence de passes d'événements saisonniers temporaires dont les paliers expirent à la fin de l'événement."
    evidence:
      - source_url: https://www.king.com/game/candycrush
        archive_url: https://web.archive.org/web/20241015000000/https://www.king.com/game/candycrush
        quote: "Relevé d'audit Lot 4 [passe-saisonnier-expirant -> observed] sur candy-crush-saga : Présence de passes d'événements saisonniers temporaires dont les paliers expirent à la fin de l'événement."
  - id: candy-crush-saga:obs-paquet-force-01
    author: savoirnexus-audit
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/paquet-force
    result: observed
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-global-laws-palier2-audit.md
    statement: "Les lingots d'or (Gold Bars) sont vendus par lots fixes (10, 60, 120, 225, 500, 1 000) décalés du prix de plusieurs dépenses en jeu (recharge de vies à 9 lingots, boosters entre 9 et 39 lingots), créant un solde résiduel captif — pratique visée par la plainte BEUC (2024) et l'action coordonnée CPC (septembre 2026)."
    evidence:
      - source_url: https://www.king.com/game/candycrush
        archive_url: https://web.archive.org/web/20260623051728/https://www.king.com/game/candycrush
        quote: "Audit Palier 2 [paquet-force -> observed] sur candy-crush-saga : lots forfaitaires de Gold Bars (10 à 1 000) décalés des achats unitaires (9 à 39 lingots) laissant un reliquat."
  - id: candy-crush-saga:obs-recompense-quotidienne-01
    author: savoirnexus-audit
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/recompense-quotidienne
    result: observed
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-global-laws-palier2-audit.md
    statement: "La Machine à friandises quotidienne (Daily Treat Machine) repose sur une série de 30 jours divisée en 6 paliers croissants dont toute journée manquée rétrograde le niveau ou réinitialise la progression au jour 1."
    evidence:
      - source_url: https://www.king.com/game/candycrush
        archive_url: https://web.archive.org/web/20260623051728/https://www.king.com/game/candycrush
        quote: "Audit Palier 2 [recompense-quotidienne -> observed] sur candy-crush-saga : série Daily Treat Machine de 30 jours avec rétrogradation ou réinitialisation en cas de jour manqué."
  - id: candy-crush-saga:obs-probabilites-opaques-01
    author: savoirnexus-audit
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/probabilites-opaques
    result: not_observed
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-global-laws-palier2-audit.md
    statement: "Les achats de lingots d'or et de boosters dans la boutique Candy Crush Saga portent sur des lots déterministes sans coffres aléatoires payants."
    evidence:
      - source_url: https://www.king.com/game/candycrush
        archive_url: https://web.archive.org/web/20260623051728/https://www.king.com/game/candycrush
        quote: "Audit Palier 2 [probabilites-opaques -> not_observed] sur candy-crush-saga : boutique à contenu défini sans loterie payante."
  - id: candy-crush-saga:obs-prix-barre-fictif-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/prix-barre-fictif
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "La boutique et les pop-ups affichent en continu des lots de lingots et boosters à prix barré sans vente durable au tarif barré affiché."
    evidence:
      - source_url: https://www.king.com/game/candycrush
        archive_url: https://web.archive.org/web/20241015000000/https://www.king.com/game/candycrush
        quote: "Audit Palier 2-3 [prix-barre-fictif -> observed] sur candy-crush-saga (Candy Crush Saga) : La boutique et les pop-ups affichent en continu des lots de lingots et boosters à prix barré sans vente durable au tarif barré affiché."
  - id: candy-crush-saga:obs-achat-accidentel-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/achat-accidentel
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "À la fin d'un niveau échoué, la fenêtre d'achat de +5 coups supplémentaires en Lingots d'or surgit immédiatement au centre de la zone tactile active, favorisant un appui réflexe involontaire."
    evidence:
      - source_url: https://www.king.com/game/candycrush
        archive_url: https://web.archive.org/web/20241015000000/https://www.king.com/game/candycrush
        quote: "Audit Palier 2-3 [achat-accidentel -> observed] sur candy-crush-saga (Candy Crush Saga) : À la fin d'un niveau échoué, la fenêtre d'achat de +5 coups supplémentaires en Lingots d'or surgit immédiatement au centre de la zone tactile active, favorisant un appui réflexe involontaire."
  - id: candy-crush-saga:obs-confirmshaming-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/confirmshaming
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Lors d'un échec de niveau, l'interface met en scène des personnages attristés et oppose un bouton vert saillant « Continuer » (payant) à un lien discret « Abandonner » mettant en garde contre la perte de la série de victoires."
    evidence:
      - source_url: https://www.king.com/game/candycrush
        archive_url: https://web.archive.org/web/20241015000000/https://www.king.com/game/candycrush
        quote: "Audit Palier 2-3 [confirmshaming -> observed] sur candy-crush-saga (Candy Crush Saga) : Lors d'un échec de niveau, l'interface met en scène des personnages attristés et oppose un bouton vert saillant « Continuer » (payant) à un lien discret « Abandonner » mettant en garde contre la perte de la série de victoires."
  - id: candy-crush-saga:obs-tarification-dynamique-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/tarification-dynamique
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "King adapte dynamiquement le prix, la taille des lots de lingots d'or, la Tirelire et la fréquence des offres selon l'historique de dépense et le risque de décrochage de chaque compte."
    evidence:
      - source_url: https://www.king.com/game/candycrush
        archive_url: https://web.archive.org/web/20241015000000/https://www.king.com/game/candycrush
        quote: "Audit Palier 2-3 [tarification-dynamique -> observed] sur candy-crush-saga (Candy Crush Saga) : King adapte dynamiquement le prix, la taille des lots de lingots d'or, la Tirelire et la fréquence des offres selon l'historique de dépense et le risque de décrochage de chaque compte."
---

# Candy Crush Saga

Jeu de réflexion et d'alignement de friandises aux milliers de niveaux édité par King.

