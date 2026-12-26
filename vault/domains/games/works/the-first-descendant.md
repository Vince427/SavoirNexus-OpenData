---
type: game
id: the-first-descendant
title: "The First Descendant"
lang: fr
platforms: [pc, playstation, xbox]
genres: [shooter, action, rpg]
game_modes: [single-player, multiplayer, co-op]
monetization_model: free-to-play
publication_status: released
coverage_status: audited
first_release: 2024-07-02
cover_url: https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2074920/dc8ac02c8328d66f2f78ea8b83472bdd7e281a62/header.jpg?t=1789716956
published_by: /domains/games/orgs/nexon
storefronts: [steam]
metadata_provenance: "Steam Storefront API (App 2074920)"
tags: [jeu, shooter, looter-shooter, action, rpg, co-op, free-to-play, nexon, passe-saisonnier, monnaie-virtuelle, fausse-urgence, avantage-competitif-payant]
observations:
  - id: the-first-descendant:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-11-07"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-recent-games-batch-audit.md
    statement: "Pas de système de loot box payante à tirage aveugle direct dans la boutique (achats directs de personnages et cosmétiques)."
    evidence:
      - source_url: https://store.steampowered.com/app/2074920/
        archive_url: https://web.archive.org/web/20261107000000/https://store.steampowered.com/app/2074920/
        quote: "Boutique Steam App 2074920 : Les objets et personnages sont achetables à l'unité en boutique sans coffre aléatoire payant direct."
  - id: the-first-descendant:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: observed
    checked_at: "2026-11-07"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-recent-games-batch-audit.md
    statement: "Utilisation du Caliber, monnaie virtuelle payante vendue par paliers asymétriques pour masquer les tarifs réels."
    evidence:
      - source_url: https://store.steampowered.com/app/2074920/
        archive_url: https://web.archive.org/web/20261107000000/https://store.steampowered.com/app/2074920/
        quote: "Le Caliber est vendu par packs (250, 520, 1060, etc.) dont les montants ne correspondent pas exactement aux prix unitaires des articles en boutique."
  - id: the-first-descendant:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: observed
    checked_at: "2026-11-07"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-recent-games-batch-audit.md
    statement: "Présence d'un Battle Pass saisonnier payant avec compte à rebours et récompenses expirantes."
    evidence:
      - source_url: https://store.steampowered.com/app/2074920/
        archive_url: https://web.archive.org/web/20261107000000/https://store.steampowered.com/app/2074920/
        quote: "Système de passe de combat à paliers payants avec fenêtre de validité saisonnière stricte créant une pression temporelle au jeu."
  - id: the-first-descendant:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: observed
    checked_at: "2026-11-07"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-recent-games-batch-audit.md
    statement: "Boutique rotative à compte à rebours créant une urgence d'achat sur des skins et packs temporaires."
    evidence:
      - source_url: https://store.steampowered.com/app/2074920/
        archive_url: https://web.archive.org/web/20261107000000/https://store.steampowered.com/app/2074920/
        quote: "Présence de bannières avec décompte temporel pour les cosmétiques exclusifs de saison incitant à l'achat rapide."
  - id: the-first-descendant:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: observed
    checked_at: "2026-11-07"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-recent-games-batch-audit.md
    statement: "Vente directe de Légataires Ultimes, d'activateurs d'énergie et de catalyseurs augmentant directement la puissance des builds."
    evidence:
      - source_url: https://store.steampowered.com/app/2074920/
        archive_url: https://web.archive.org/web/20261107000000/https://store.steampowered.com/app/2074920/
        quote: "La boutique permet d'acquérir immédiatement des Légataires Ultimes et composants de puissance sans passer par le grind intensif de matériaux."
  - id: the-first-descendant:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-11-07"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-recent-games-batch-audit.md
    statement: "Looter-shooter jouable en continu sans barre d'énergie limitant le nombre de parties."
    evidence:
      - source_url: https://store.steampowered.com/app/2074920/
        archive_url: https://web.archive.org/web/20261107000000/https://store.steampowered.com/app/2074920/
        quote: "Les missions d'Infiltration et de Colosses sont accessibles sans restriction de jauge d'endurance horaire."
  - id: the-first-descendant:obs-anti-triche-noyau-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/anti-triche-noyau
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Déploie sur PC l'anti-triche au niveau noyau Nexon Game Security / BlackCipher (module noyau Ring 0) et Easy Anti-Cheat (pilote noyau Ring 0 EasyAntiCheat.sys / EasyAntiCheat_EOS.sys)."
    evidence:
      - source_url: https://store.steampowered.com/app/2074920/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2074920/
        quote: "Vérification technique [anti-triche-noyau -> observed] sur the-first-descendant (The First Descendant) : présence attestée de Nexon Game Security+Easy Anti-Cheat sur la version PC."
  - id: the-first-descendant:obs-connexion-permanente-solo-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/connexion-permanente-solo
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "The First Descendant permet de jouer sa campagne et ses opérations en instance privée solo mais impose une connexion permanente aux serveurs Nexon."
    evidence:
      - source_url: https://store.steampowered.com/app/2074920/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2074920/
        quote: "Vérification [connexion-permanente-solo -> observed] sur the-first-descendant : instances privées solo dépendantes d'une connexion permanente aux serveurs Nexon."
  - id: the-first-descendant:obs-paquet-force-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/paquet-force
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Le Calibre est vendu par paliers forfaitaires (250, 520, 1 060, 2 750, 5 750) décalés des prix de nombreux personnages et ensembles (300, 900, 1 050 ou 3 000 Calibre), forçant l'achat du lot supérieur."
    evidence:
      - source_url: https://store.steampowered.com/app/2074920/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2074920/
        quote: "Audit Palier 2 [paquet-force -> observed] sur the-first-descendant : Le Calibre est vendu par paliers forfaitaires (250, 520, 1 060, 2 750, 5 750) décalés des prix de nombreux personnages et ensembles (300, 90"
  - id: the-first-descendant:obs-recompense-quotidienne-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/recompense-quotidienne
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Événements réguliers d'assiduité quotidienne (Daily Login Check-In) à récompenses croissantes dont les jours manqués empêchent d'atteindre les récompenses finales."
    evidence:
      - source_url: https://store.steampowered.com/app/2074920/
        archive_url: https://web.archive.org/web/20261107000000/https://store.steampowered.com/app/2074920/
        quote: "Audit Palier 2-3 [recompense-quotidienne -> observed] sur the-first-descendant (The First Descendant) : Événements réguliers d'assiduité quotidienne (Daily Login Check-In) à récompenses croissantes dont les jours manqués empêchent d'atteindre les récompenses finales."
  - id: the-first-descendant:obs-probabilites-opaques-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/probabilites-opaques
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "La boutique de The First Descendant vend des personnages, cosmétiques et matériaux déterministes et publie les taux des objets de gameplay gratuits."
    evidence:
      - source_url: https://store.steampowered.com/app/2074920/
        archive_url: https://web.archive.org/web/20261107000000/https://store.steampowered.com/app/2074920/
        quote: "Audit Palier 2-3 [probabilites-opaques -> not_observed] sur the-first-descendant (The First Descendant) : La boutique de The First Descendant vend des personnages, cosmétiques et matériaux déterministes et publie les taux des objets de gameplay gratuits."
  - id: the-first-descendant:obs-mur-de-progression-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/mur-de-progression
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "La recherche des nouveaux Descendants et Catalyseurs impose des délais de fabrication de 16 à 36 heures réelles contournables instantanément par achat de Calibre."
    evidence:
      - source_url: https://store.steampowered.com/app/2074920/
        archive_url: https://web.archive.org/web/20261107000000/https://store.steampowered.com/app/2074920/
        quote: "Audit Palier 2-3 [mur-de-progression -> observed] sur the-first-descendant (The First Descendant) : La recherche des nouveaux Descendants et Catalyseurs impose des délais de fabrication de 16 à 36 heures réelles contournables instantanément par achat de Calibre."
---

# The First Descendant

The First Descendant est un jeu de tir et de butin (looter-shooter) coopératif à la troisième personne développé par Nexon Games sous Unreal Engine 5.

Adoptant un modèle free-to-play, le titre repose sur une économie à base de monnaie intermédiaire (Caliber), de passes saisonniers expirants, de vitrines marchandes à durée limitée et d'achats directs d'éléments influant sur la puissance en jeu.
