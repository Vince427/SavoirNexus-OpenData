---
type: game
id: brawl-stars
title: "Brawl Stars"
lang: fr
platforms: [ios, android]
genres: [action, shooter]
game_modes: [multiplayer, pvp]
monetization_model: free-to-play
coverage_status: audited
cover_url: https://thumb.wikimedia.org/wikipedia/en/thumb/b/b2/Brawl_Stars_logo_2025.svg/330px-Brawl_Stars_logo_2025.svg.png
first_release: 2018-12-12
published_by: /domains/games/orgs/supercell
wikidata_id: Q30330493
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, free-to-play, action, shooter, coffre-aleatoire, passe-saisonnier-expirant, monnaie-intermediaire]

claims:
  - id: brawl-stars:c01
    statement: >
      Les Starr Drops offrent des récompenses aléatoires de raretés variables
      (Rare à Légendaire) dont le tirage n'est pas connu préalablement par le
      joueur.
    pattern: /patterns/coffre-aleatoire
    status: verified
    confidence: proven
    severity: 4
    valid_from: 2023-06-27
    evidence:
      - kind: article
        source_url: https://support.supercell.com/brawl-stars/en/articles/starr-drops.html
        archive_url: http://web.archive.org/web/20231001000000/https://support.supercell.com/brawl-stars/en/articles/starr-drops.html
        captured: 2023-10-01
        quote: >
          Starr Drops give random rewards based on chance percentages across five
          rarity tiers.

  - id: brawl-stars:c02
    statement: >
      Le Brawl Pass propose une progression saisonnière dont les paliers de
      récompenses non validés expirent à la fin du mois.
    pattern: /patterns/passe-saisonnier-expirant
    status: verified
    confidence: proven
    severity: 3
    valid_from: 2020-05-13
    evidence:
      - kind: article
        source_url: https://supercell.com/en/games/brawlstars/
        archive_url: http://web.archive.org/web/20231001000000/https://supercell.com/en/games/brawlstars/
        captured: 2023-10-01
        quote: >
          Complete quests to advance through the Brawl Pass tiers each season.

  - id: brawl-stars:c03
    statement: >
      Les Gemmes constituent la monnaie achetable en argent réel pour acquérir
      des skins, des brawlers ou débloquer des niveaux.
    pattern: /patterns/monnaie-intermediaire
    status: verified
    confidence: proven
    severity: 3
    valid_from: 2018-12-12
    evidence:
      - kind: article
        source_url: https://support.supercell.com/brawl-stars/en/articles/gems.html
        archive_url: http://web.archive.org/web/20231001000000/https://support.supercell.com/brawl-stars/en/articles/gems.html
        captured: 2023-10-01
        quote: >
          Gems are the premium currency in Brawl Stars.
observations:
  - id: brawl-stars:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-10-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Les matchs 3v3 et Survivant peuvent être lancés sans limite de vies ou d'endurance."
    evidence:
      - source_url: https://supercell.com/en/games/brawlstars/
        archive_url: https://web.archive.org/web/20241015000000/https://supercell.com/en/games/brawlstars/
        quote: "Relevé d'audit Lot 4 [systeme-energie -> not_observed] sur brawl-stars : Les matchs 3v3 et Survivant peuvent être lancés sans limite de vies ou d'endurance."
  - id: brawl-stars:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: observed
    checked_at: "2026-10-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "L'achat de Gemmes et de ressources permet d'accélérer l'obtention des niveaux de pouvoir 11, gadgets et Hypercharges en PvP."
    evidence:
      - source_url: https://supercell.com/en/games/brawlstars/
        archive_url: https://web.archive.org/web/20241015000000/https://supercell.com/en/games/brawlstars/
        quote: "Relevé d'audit Lot 4 [avantage-competitif-payant -> observed] sur brawl-stars : L'achat de Gemmes et de ressources permet d'accélérer l'obtention des niveaux de pouvoir 11, gadgets et Hypercharges en PvP."
  - id: brawl-stars:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: observed
    checked_at: "2026-10-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "La boutique affiche quotidiennement des offres spéciales et packs promotionnels soumis à un compte à rebours d'expiration."
    evidence:
      - source_url: https://supercell.com/en/games/brawlstars/
        archive_url: https://web.archive.org/web/20241015000000/https://supercell.com/en/games/brawlstars/
        quote: "Relevé d'audit Lot 4 [fausse-urgence -> observed] sur brawl-stars : La boutique affiche quotidiennement des offres spéciales et packs promotionnels soumis à un compte à rebours d'expiration."
  - id: brawl-stars:obs-paquet-force-01
    author: savoirnexus-audit
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/paquet-force
    result: observed
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-global-laws-palier2-audit.md
    statement: "Les Gemmes sont vendues en paquets forfaitaires (30, 80, 170, 360, 950, 2 000 Gemmes) systématiquement décalés des prix boutique (skins à 29, 79, 149, 199 ou 299 Gemmes ; brawlers à 169, 349 ou 699 Gemmes), générant un solde résiduel captif — pratique visée par la plainte BEUC de septembre 2024."
    evidence:
      - source_url: https://supercell.com/en/games/brawlstars/
        archive_url: https://web.archive.org/web/20261108133103/https://supercell.com/en/games/brawlstars/
        quote: "Audit Palier 2 [paquet-force -> observed] sur brawl-stars : paliers de Gemmes (30 à 2 000) décalés des tarifs des skins (29 à 299) et brawlers (169 à 699) créant un reliquat."
  - id: brawl-stars:obs-probabilites-opaques-01
    author: savoirnexus-audit
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/probabilites-opaques
    result: not_observed
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-global-laws-palier2-audit.md
    statement: "Supercell publie sur son portail d'assistance officiel les probabilités exactes des Prix Starr (50 % Rare, 28 % Super rare, 15 % Épique, 5 % Mythique, 2 % Légendaire) ainsi que les taux détaillés par catégorie de récompense."
    evidence:
      - source_url: https://supercell.com/en/games/brawlstars/
        archive_url: https://web.archive.org/web/20261108133103/https://supercell.com/en/games/brawlstars/
        quote: "Audit Palier 2 [probabilites-opaques -> not_observed] sur brawl-stars : publication officielle des taux des Prix Starr (50 % à 2 %) et distributions par palier."
  - id: brawl-stars:obs-recompense-quotidienne-01
    author: savoirnexus-audit
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/recompense-quotidienne
    result: observed
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-global-laws-palier2-audit.md
    statement: "Brawl Stars intègre un compteur de série de connexions quotidiennes (Daily Streak) dont le compteur retombe au jour 1 dès qu'une journée de connexion est manquée, incitant à l'ouverture quotidienne de l'application."
    evidence:
      - source_url: https://supercell.com/en/games/brawlstars/
        archive_url: https://web.archive.org/web/20261108133103/https://supercell.com/en/games/brawlstars/
        quote: "Audit Palier 2 [recompense-quotidienne -> observed] sur brawl-stars : série quotidienne Daily Streak dont le compteur est réinitialisé au jour 1 en cas d'absence."
  - id: brawl-stars:obs-prix-barre-fictif-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/prix-barre-fictif
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Les offres spéciales de la boutique mettent en avant des multiplicateurs « x3 / x5 / x10 Valeur » et prix barrés sur des lots cosmétiques ou de ressources inédits."
    evidence:
      - source_url: https://supercell.com/en/games/brawlstars/
        archive_url: https://web.archive.org/web/20261224000000/https://supercell.com/en/games/brawlstars/
        quote: "Audit Palier 2 [prix-barre-fictif -> observed] sur brawl-stars : Les offres spéciales de la boutique mettent en avant des multiplicateurs « x3 / x5 / x10 Valeur » et prix barrés sur des lots cosmétiques ou"
  - id: brawl-stars:obs-mur-de-progression-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/mur-de-progression
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "La montée des Brawlers au Pouvoir 11 avec Hypercharge exige des dizaines de milliers de Pièces, créant un mur d'économie contournable par Pass Brawl et packs."
    evidence:
      - source_url: https://supercell.com/en/games/brawlstars/
        archive_url: https://web.archive.org/web/20241015000000/https://supercell.com/en/games/brawlstars/
        quote: "Audit Palier 2-3 [mur-de-progression -> observed] sur brawl-stars (Brawl Stars) : La montée des Brawlers au Pouvoir 11 avec Hypercharge exige des dizaines de milliers de Pièces, créant un mur d'économie contournable par Pass Brawl et packs."
  - id: brawl-stars:obs-achat-accidentel-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/achat-accidentel
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "De nombreuses dépenses en Gemmes (offres boutique, paliers de Brawl Pass, recharges) s'exécutent d'une simple pression sur l'écran sans confirmation secondaire distincte, exposant les jeunes joueurs aux achats involontaires."
    evidence:
      - source_url: https://supercell.com/en/games/brawlstars/
        archive_url: https://web.archive.org/web/20241015000000/https://supercell.com/en/games/brawlstars/
        quote: "Audit Palier 2-3 [achat-accidentel -> observed] sur brawl-stars (Brawl Stars) : De nombreuses dépenses en Gemmes (offres boutique, paliers de Brawl Pass, recharges) s'exécutent d'une simple pression sur l'écran sans confirmation secondaire distincte, exposant les jeunes joueurs aux achats involontaires."
  - id: brawl-stars:obs-confirmshaming-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/confirmshaming
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Les écrans d'élimination de défis et de perte de série mettent l'accent sur l'abandon des récompenses face au bouton de continuation payant en Gemmes."
    evidence:
      - source_url: https://supercell.com/en/games/brawlstars/
        archive_url: https://web.archive.org/web/20241015000000/https://supercell.com/en/games/brawlstars/
        quote: "Audit Palier 2-3 [confirmshaming -> observed] sur brawl-stars (Brawl Stars) : Les écrans d'élimination de défis et de perte de série mettent l'accent sur l'abandon des récompenses face au bouton de continuation payant en Gemmes."
  - id: brawl-stars:obs-pression-sociale-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/pression-sociale
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "La Méga Tirelire et les événements de Club affichent publiquement les tickets joués et victoires de chaque membre : l'inactivité d'un joueur réduit les récompenses de tout le club."
    evidence:
      - source_url: https://supercell.com/en/games/brawlstars/
        archive_url: https://web.archive.org/web/20241015000000/https://supercell.com/en/games/brawlstars/
        quote: "Audit Palier 2-3 [pression-sociale -> observed] sur brawl-stars (Brawl Stars) : La Méga Tirelire et les événements de Club affichent publiquement les tickets joués et victoires de chaque membre : l'inactivité d'un joueur réduit les récompenses de tout le club."
  - id: brawl-stars:obs-tarification-dynamique-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/tarification-dynamique
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "La section « Pour vous » génère des offres individualisées de Brawlers, skins et ressources variant d'un compte à l'autre selon la progression et l'historique d'achats."
    evidence:
      - source_url: https://supercell.com/en/games/brawlstars/
        archive_url: https://web.archive.org/web/20241015000000/https://supercell.com/en/games/brawlstars/
        quote: "Audit Palier 2-3 [tarification-dynamique -> observed] sur brawl-stars (Brawl Stars) : La section « Pour vous » génère des offres individualisées de Brawlers, skins et ressources variant d'un compte à l'autre selon la progression et l'historique d'achats."
---

# Brawl Stars

Jeu de combat multijoueur arène en 3 contre 3 sur mobile édité par Supercell.

