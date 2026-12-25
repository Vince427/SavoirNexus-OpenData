---
type: game
id: pokemon-tcg-pocket
title: "Pokémon TCG Pocket"
lang: fr
platforms: [ios, android]
genres: [card-game, strategy]
game_modes: [single-player, multiplayer]
monetization_model: free-to-play
publication_status: released
coverage_status: audited
cover_url: https://thumb.wikimedia.org/wikipedia/commons/thumb/c/c2/Pokemon_TCG_Pocket_logo.png/330px-Pokemon_TCG_Pocket_logo.png
first_release: "2024-10-30"
published_by: /domains/games/orgs/the-pokemon-company
metadata_provenance: "Vérification multi-sources (novembre 2026)"
tags: [jeu, audited, released, free-to-play]
observations:
  - id: pokemon-tcg-pocket:obs-coffre-aleatoire-01
    criterion: coffre-aleatoire
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Modèle gacha centré sur l'ouverture de boosters de cartes numériques achetables via Poké Lingots."
    evidence:
      - source_url: https://tcgpocket.pokemon.com/
        archive_url: https://web.archive.org/web/20261117000000/https://tcgpocket.pokemon.com/
        quote: "Relevé d'audit [coffre-aleatoire -> observed] sur pokemon-tcg-pocket : ouverture de boosters aléatoires achetables."
  - id: pokemon-tcg-pocket:obs-monnaie-intermediaire-01
    criterion: monnaie-intermediaire
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Utilise des Poké Lingots vendus en packs payants pour acheter des boosters, objets cosmétiques et accélérer les minuteries."
    evidence:
      - source_url: https://tcgpocket.pokemon.com/
        archive_url: https://web.archive.org/web/20261117000000/https://tcgpocket.pokemon.com/
        quote: "Relevé d'audit [monnaie-intermediaire -> observed] sur pokemon-tcg-pocket : achat de packs de Poké Lingots."
  - id: pokemon-tcg-pocket:obs-passe-saisonnier-expirant-01
    criterion: passe-saisonnier-expirant
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Propose un Passe Premium mensuel avec missions et récompenses à durée limitée expirant en fin de cycle."
    evidence:
      - source_url: https://tcgpocket.pokemon.com/
        archive_url: https://web.archive.org/web/20261117000000/https://tcgpocket.pokemon.com/
        quote: "Relevé d'audit [passe-saisonnier-expirant -> observed] sur pokemon-tcg-pocket : missions et cartes promo du Passe Premium mensuel."
  - id: pokemon-tcg-pocket:obs-fausse-urgence-01
    criterion: fausse-urgence
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Multiplie les événements temporaires à minuterie (Pioches Miracle Chansey, packs promo éphémères) et offres limitées en boutique."
    evidence:
      - source_url: https://tcgpocket.pokemon.com/
        archive_url: https://web.archive.org/web/20261117000000/https://tcgpocket.pokemon.com/
        quote: "Relevé d'audit [fausse-urgence -> observed] sur pokemon-tcg-pocket : événements et lots boutique à durée limitée sous compte à rebours."
  - id: pokemon-tcg-pocket:obs-avantage-competitif-payant-01
    criterion: avantage-competitif-payant
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Aucun bonus de statistiques exclusif payant en match PvP ; les decks restent constructibles sans exclusivité pay-to-win."
    evidence:
      - source_url: https://tcgpocket.pokemon.com/
        archive_url: https://web.archive.org/web/20261117000000/https://tcgpocket.pokemon.com/
        quote: "Relevé d'audit [avantage-competitif-payant -> not_observed] sur pokemon-tcg-pocket : aucune statistique de carte réservée au paiement."
  - id: pokemon-tcg-pocket:obs-systeme-energie-01
    criterion: systeme-energie
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "La cadence d'ouverture de boosters et de Pioches Miracle dépend de jauges temporisées (Vitalité Booster / Miracle) accélérables par paiement."
    evidence:
      - source_url: https://tcgpocket.pokemon.com/
        archive_url: https://web.archive.org/web/20261117000000/https://tcgpocket.pokemon.com/
        quote: "Relevé d'audit [systeme-energie -> observed] sur pokemon-tcg-pocket : jauges de recharge Vitalité contournables via Poké Lingots."
  - id: pokemon-tcg-pocket:obs-paquet-force-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/paquet-force
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Les Poké Lingots sont commercialisés par paliers forfaitaires (5, 25, 50, 100, 200, 500) incommensurables avec le coût exact d'ouverture d'un booster (6 Lingots) ou d'un lot de 10 (60 Lingots)."
    evidence:
      - source_url: https://tcgpocket.pokemon.com/
        archive_url: https://web.archive.org/web/20261224000000/https://tcgpocket.pokemon.com/
        quote: "Audit Palier 2 [paquet-force -> observed] sur pokemon-tcg-pocket : Les Poké Lingots sont commercialisés par paliers forfaitaires (5, 25, 50, 100, 200, 500) incommensurables avec le coût exact d'ouverture d'u"
  - id: pokemon-tcg-pocket:obs-probabilites-opaques-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/probabilites-opaques
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "L'écran Taux d'apparition expose avant ouverture la probabilité exacte de chaque carte individuelle au centième de pourcent selon sa position dans le booster."
    evidence:
      - source_url: https://tcgpocket.pokemon.com/
        archive_url: https://web.archive.org/web/20261224000000/https://tcgpocket.pokemon.com/
        quote: "Audit Palier 2 [probabilites-opaques -> not_observed] sur pokemon-tcg-pocket : L'écran Taux d'apparition expose avant ouverture la probabilité exacte de chaque carte individuelle au centième de pourcent selon sa positio"
  - id: pokemon-tcg-pocket:obs-recompense-quotidienne-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/recompense-quotidienne
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Cadeaux quotidiens de connexion, boosters gratuits à rechargement horaire plafonné et campagnes de présence sur plusieurs jours incitant à ouvrir l'application chaque jour."
    evidence:
      - source_url: https://tcgpocket.pokemon.com/
        archive_url: https://web.archive.org/web/20261117000000/https://tcgpocket.pokemon.com/
        quote: "Audit Palier 2-3 [recompense-quotidienne -> observed] sur pokemon-tcg-pocket (Pokémon TCG Pocket) : Cadeaux quotidiens de connexion, boosters gratuits à rechargement horaire plafonné et campagnes de présence sur plusieurs jours incitant à ouvrir l'application chaque jour."
---

# Pokémon TCG Pocket

Jeu de cartes à collectionner numérique édité par The Pokémon Company, sorti le 30 octobre 2024 sur iOS et Android. Modèle free-to-play reposant sur l'ouverture de boosters, la monnaie premium (Poké Lingots) et un abonnement Passe Premium.
