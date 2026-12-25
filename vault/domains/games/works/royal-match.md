---
type: game
id: royal-match
title: "Royal Match"
lang: fr
platforms: [ios, android]
genres: [puzzle, casual]
game_modes: [single-player]
monetization_model: free-to-play
publication_status: released
coverage_status: audited
first_release: 2021-02-25
cover_url: https://upload.wikimedia.org/wikipedia/en/f/f5/Royal_Match_app_icon.png
published_by: /domains/games/orgs/dream-games
storefronts: [app-store, google-play]
metadata_provenance: "Apple App Store (id1482155844) & Dream Games"
tags: [jeu, puzzle, match-3, casual, mobile, dream-games, monnaie-intermediaire, passe-saisonnier, fausse-urgence, systeme-energie]
observations:
  - id: royal-match:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-11-07"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-recent-games-batch-audit.md
    statement: "Pas de système de gacha ou de coffres aléatoires à probabilités payants pour obtenir des cartes ou objets."
    evidence:
      - source_url: https://apps.apple.com/fr/app/royal-match/id1482155844
        archive_url: https://web.archive.org/web/20240901000000/https://apps.apple.com/fr/app/royal-match/id1482155844
        quote: "Les achats portent directement sur des devises fixes ou des packs de boosters déterminés sans mécanique de tirage au sort payant."
  - id: royal-match:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: observed
    checked_at: "2026-11-07"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-recent-games-batch-audit.md
    statement: "Utilisation de pièces d'or payantes vendues en lots, indispensables pour acheter des coups supplémentaires lors des niveaux difficiles."
    evidence:
      - source_url: https://apps.apple.com/fr/app/royal-match/id1482155844
        archive_url: https://web.archive.org/web/20240901000000/https://apps.apple.com/fr/app/royal-match/id1482155844
        quote: "Les pièces d'or sont vendues par packs (de 1,99 € à 99,99 €) pour acheter des recharges de vies immédiates (900 pièces) ou 5 coups supplémentaires (900 pièces)."
  - id: royal-match:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: observed
    checked_at: "2026-11-07"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-recent-games-batch-audit.md
    statement: "Passe saisonnier (Royal Pass) débloquant des récompenses et des cosmétiques exclusifs pendant une fenêtre temporelle fermée."
    evidence:
      - source_url: https://apps.apple.com/fr/app/royal-match/id1482155844
        archive_url: https://web.archive.org/web/20240901000000/https://apps.apple.com/fr/app/royal-match/id1482155844
        quote: "Le Royal Pass est renouvelé mensuellement avec une piste gratuite et une piste payante débloquant des coffres et le badge doré du Roi."
  - id: royal-match:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: observed
    checked_at: "2026-11-07"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-recent-games-batch-audit.md
    statement: "Événements éphémères compétitifs et offres spéciales avec comptes à rebours stricts pour maintenir une assiduité quotidienne."
    evidence:
      - source_url: https://apps.apple.com/fr/app/royal-match/id1482155844
        archive_url: https://web.archive.org/web/20240901000000/https://apps.apple.com/fr/app/royal-match/id1482155844
        quote: "Des tournois éphémères (King's Cup, Team Battle, Sky Race) imposent de jouer dans un délai imparti pour conserver son bonus de série de victoires (Butler's Gift)."
  - id: royal-match:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-11-07"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-recent-games-batch-audit.md
    statement: "Pas de mode joueur contre joueur (PvP) en temps réel avec affrontement asymétrique direct."
    evidence:
      - source_url: https://apps.apple.com/fr/app/royal-match/id1482155844
        archive_url: https://web.archive.org/web/20240901000000/https://apps.apple.com/fr/app/royal-match/id1482155844
        quote: "La compétition se limite à des classements asynchrones de niveaux franchis sans impact statistique direct d'un joueur sur un autre."
  - id: royal-match:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: observed
    checked_at: "2026-11-07"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-recent-games-batch-audit.md
    statement: "Système de 5 vies consommé à chaque échec de niveau, nécessitant 30 minutes de recharge par vie ou un paiement en monnaie virtuelle."
    evidence:
      - source_url: https://apps.apple.com/fr/app/royal-match/id1482155844
        archive_url: https://web.archive.org/web/20240901000000/https://apps.apple.com/fr/app/royal-match/id1482155844
        quote: "Une vie est déduite en cas d'échec sur un puzzle ; l'épuisement des 5 vies bloque toute partie sauf dépense de pièces d'or ou demande d'aide d'équipe."
  - id: royal-match:obs-paquet-force-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/paquet-force
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Les Pièces sont vendues par lots fixes (1 000, 5 000, 10 000, 25 000, 50 000) décalés du coût des prolongations de coups (900, 1 900 ou 2 900 Pièces), laissant un solde résiduel."
    evidence:
      - source_url: https://www.dreamgames.com/
        archive_url: https://web.archive.org/web/20261224000000/https://www.dreamgames.com/
        quote: "Audit Palier 2 [paquet-force -> observed] sur royal-match : Les Pièces sont vendues par lots fixes (1 000, 5 000, 10 000, 25 000, 50 000) décalés du coût des prolongations de coups (900, 1 900 ou 2 90"
  - id: royal-match:obs-recompense-quotidienne-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/recompense-quotidienne
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Le bonus quotidien progressif récompense les connexions consécutives et se réinitialise en cas d'interruption de la série."
    evidence:
      - source_url: https://www.dreamgames.com/
        archive_url: https://web.archive.org/web/20261224000000/https://www.dreamgames.com/
        quote: "Audit Palier 2 [recompense-quotidienne -> observed] sur royal-match : Le bonus quotidien progressif récompense les connexions consécutives et se réinitialise en cas d'interruption de la série."
  - id: royal-match:obs-mur-de-progression-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/mur-de-progression
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "L'enchaînement de niveaux « Difficiles » et « Super Difficiles » à nombre de coups très serré ralentit brutalement l'avancée et incite à dépenser des pièces en coups supplémentaires et boosters."
    evidence:
      - source_url: https://www.dreamgames.com/
        archive_url: https://web.archive.org/web/20261224000000/https://www.dreamgames.com/
        quote: "Audit Palier 2 [mur-de-progression -> observed] sur royal-match : L'enchaînement de niveaux « Difficiles » et « Super Difficiles » à nombre de coups très serré ralentit brutalement l'avancée et incite à dép"
  - id: royal-match:obs-probabilites-opaques-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/probabilites-opaques
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "La boutique de Royal Match vend des pièces et boosters au contenu déterministe sans mécanisme de coffre aléatoire payant."
    evidence:
      - source_url: https://apps.apple.com/fr/app/royal-match/id1482155844
        archive_url: https://web.archive.org/web/20240901000000/https://apps.apple.com/fr/app/royal-match/id1482155844
        quote: "Audit Palier 2-3 [probabilites-opaques -> not_observed] sur royal-match (Royal Match) : La boutique de Royal Match vend des pièces et boosters au contenu déterministe sans mécanisme de coffre aléatoire payant."
  - id: royal-match:obs-prix-barre-fictif-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/prix-barre-fictif
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Les offres de pièces et boosters affichent en permanence des remises barrées et badges « Super Valeur » servant d'ancrage tarifaire."
    evidence:
      - source_url: https://apps.apple.com/fr/app/royal-match/id1482155844
        archive_url: https://web.archive.org/web/20240901000000/https://apps.apple.com/fr/app/royal-match/id1482155844
        quote: "Audit Palier 2-3 [prix-barre-fictif -> observed] sur royal-match (Royal Match) : Les offres de pièces et boosters affichent en permanence des remises barrées et badges « Super Valeur » servant d'ancrage tarifaire."
  - id: royal-match:obs-achat-accidentel-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/achat-accidentel
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Lors de l'échec d'un niveau, le bouton vert « Continuer » (900 pièces) apparaît immédiatement dans la zone centrale de jeu sans boîte de confirmation secondaire."
    evidence:
      - source_url: https://apps.apple.com/fr/app/royal-match/id1482155844
        archive_url: https://web.archive.org/web/20240901000000/https://apps.apple.com/fr/app/royal-match/id1482155844
        quote: "Audit Palier 2-3 [achat-accidentel -> observed] sur royal-match (Royal Match) : Lors de l'échec d'un niveau, le bouton vert « Continuer » (900 pièces) apparaît immédiatement dans la zone centrale de jeu sans boîte de confirmation secondaire."
  - id: royal-match:obs-confirmshaming-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/confirmshaming
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "En fin de niveau échoué, le roi Robert implore le joueur avec une mise en garde sur la perte de la Super Boule de Lumière, opposant un bouton vert saillant « Continuer » à un petit bouton « Abandonner »."
    evidence:
      - source_url: https://apps.apple.com/fr/app/royal-match/id1482155844
        archive_url: https://web.archive.org/web/20240901000000/https://apps.apple.com/fr/app/royal-match/id1482155844
        quote: "Audit Palier 2-3 [confirmshaming -> observed] sur royal-match (Royal Match) : En fin de niveau échoué, le roi Robert implore le joueur avec une mise en garde sur la perte de la Super Boule de Lumière, opposant un bouton vert saillant « Continuer » à un petit bouton « Abandonner »."
  - id: royal-match:obs-tarification-dynamique-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/tarification-dynamique
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Les paliers de prix des offres promotionnelles s'ajustent dynamiquement selon l'historique d'achats du compte (offres d'entrée à bas prix pour non-payeurs, lots plus chers pour acheteurs réguliers)."
    evidence:
      - source_url: https://apps.apple.com/fr/app/royal-match/id1482155844
        archive_url: https://web.archive.org/web/20240901000000/https://apps.apple.com/fr/app/royal-match/id1482155844
        quote: "Audit Palier 2-3 [tarification-dynamique -> observed] sur royal-match (Royal Match) : Les paliers de prix des offres promotionnelles s'ajustent dynamiquement selon l'historique d'achats du compte (offres d'entrée à bas prix pour non-payeurs, lots plus chers pour acheteurs réguliers)."
---

# Royal Match

**Royal Match** est le jeu de puzzle match-3 casual leader mondial des revenus mobiles, développé et édité par [Dream Games](/domains/games/orgs/dream-games). Dépourvu de publicités intrusives tierces, son modèle économique repose sur la vente de monnaie virtuelle (pièces), des recharges de vies (système d'énergie), un passe saisonnier (Royal Pass) et une pression temporelle entretenue par des séries de victoires.
