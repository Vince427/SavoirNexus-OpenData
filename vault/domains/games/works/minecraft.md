---
type: game
id: minecraft
title: "Minecraft"
lang: fr
platforms: [pc, playstation, xbox, nintendo-switch, ios, android]
genres: [sandbox, survival, adventure]
game_modes: [single-player, multiplayer, co-op]
monetization_model: premium-plus-mtx
coverage_status: audited
first_release: 2011-11-18
cover_url: https://thumb.wikimedia.org/wikipedia/commons/thumb/4/49/Minecraft_-_Block_breaking_%28Full_frame%29.png/960px-Minecraft_-_Block_breaking_%28Full_frame%29.png
published_by: /domains/games/orgs/xbox-game-studios
wikidata_id: Q49740
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium, sandbox, survival, adventure]
observations:
  - id: minecraft:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-10-30"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-observatoire-full-6criteria-audit.md
    statement: "Aucun coffre de butin aleatoire ou tirage gacha payant n'est present dans l'oeuvre."
    evidence:
      - source_url: https://www.minecraft.net/en-us/marketplace
        archive_url: https://web.archive.org/web/20261222011851/https://www.minecraft.net/en-us/marketplace
        quote: "Releve d'audit Observatoire [coffre-aleatoire -> not_observed] sur minecraft (Q49740) : Aucun coffre de butin aleatoire ou tirage gacha payant n'est present dans l'oeuvre."
  - id: minecraft:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: observed
    checked_at: "2026-10-30"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-observatoire-full-6criteria-audit.md
    statement: "Les Minecoins servent de monnaie intermediaire dans le Marketplace de l'edition Bedrock."
    evidence:
      - source_url: https://www.minecraft.net/en-us/marketplace
        archive_url: https://web.archive.org/web/20261222011851/https://www.minecraft.net/en-us/marketplace
        quote: "Releve d'audit Observatoire [monnaie-intermediaire -> observed] sur minecraft (Q49740) : Les Minecoins servent de monnaie intermediaire dans le Marketplace de l'edition Bedrock."
  - id: minecraft:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-10-30"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-observatoire-full-6criteria-audit.md
    statement: "Aucun passe saisonnier payant a expiration temporelle n'est integre."
    evidence:
      - source_url: https://www.minecraft.net/en-us/marketplace
        archive_url: https://web.archive.org/web/20261222011851/https://www.minecraft.net/en-us/marketplace
        quote: "Releve d'audit Observatoire [passe-saisonnier-expirant -> not_observed] sur minecraft (Q49740) : Aucun passe saisonnier payant a expiration temporelle n'est integre."
  - id: minecraft:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: observed
    checked_at: "2026-10-30"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-observatoire-full-6criteria-audit.md
    statement: "Le Marketplace Bedrock affiche des promotions temporaires a compte a rebours."
    evidence:
      - source_url: https://www.minecraft.net/en-us/marketplace
        archive_url: https://web.archive.org/web/20261222011851/https://www.minecraft.net/en-us/marketplace
        quote: "Releve d'audit Observatoire [fausse-urgence -> observed] sur minecraft (Q49740) : Le Marketplace Bedrock affiche des promotions temporaires a compte a rebours."
  - id: minecraft:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-10-30"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-observatoire-full-6criteria-audit.md
    statement: "Aucun achat en argent reel ne procure d'avantage de puissance ou d'acceleration competitive."
    evidence:
      - source_url: https://www.minecraft.net/en-us/marketplace
        archive_url: https://web.archive.org/web/20261222011851/https://www.minecraft.net/en-us/marketplace
        quote: "Releve d'audit Observatoire [avantage-competitif-payant -> not_observed] sur minecraft (Q49740) : Aucun achat en argent reel ne procure d'avantage de puissance ou d'acceleration competitive."
  - id: minecraft:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-10-30"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-observatoire-full-6criteria-audit.md
    statement: "Aucune jauge d'energie, de vies ou d'endurance ne bride la duree des sessions de jeu."
    evidence:
      - source_url: https://www.minecraft.net/en-us/marketplace
        archive_url: https://web.archive.org/web/20261222011851/https://www.minecraft.net/en-us/marketplace
        quote: "Releve d'audit Observatoire [systeme-energie -> not_observed] sur minecraft (Q49740) : Aucune jauge d'energie, de vies ou d'endurance ne bride la duree des sessions de jeu."
  - id: minecraft:obs-paquet-force-01
    author: savoirnexus-audit
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/paquet-force
    result: observed
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-global-laws-palier2-audit.md
    statement: "Dans le Marketplace de l'édition Bedrock, les Minecoins sont commercialisés par paquets forfaitaires (320, 1 020, 1 720, 3 500 Minecoins) qui ne correspondent pas exactement aux tarifs des packs de contenu (310, 490, 660, 830, 990 ou 1 340 Minecoins), laissant un solde résiduel — pratique visée par la plainte BEUC (2024) et l'action coordonnée CPC (septembre 2026)."
    evidence:
      - source_url: https://www.minecraft.net/en-us/marketplace
        archive_url: https://web.archive.org/web/20261222011851/https://www.minecraft.net/en-us/marketplace
        quote: "Audit Palier 2 [paquet-force -> observed] sur minecraft : paliers d'achat de Minecoins (320 à 3 500) décalés des tarifs du Marketplace Bedrock créant un reliquat captif."
  - id: minecraft:obs-probabilites-opaques-01
    author: savoirnexus-audit
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/probabilites-opaques
    result: not_observed
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-global-laws-palier2-audit.md
    statement: "Le Marketplace officiel de Minecraft vend des mondes, textures et skins à contenu connu d'avance sans mécanique aléatoire payante."
    evidence:
      - source_url: https://www.minecraft.net/en-us/marketplace
        archive_url: https://web.archive.org/web/20261222011851/https://www.minecraft.net/en-us/marketplace
        quote: "Audit Palier 2 [probabilites-opaques -> not_observed] sur minecraft : aucune mécanique de loot box payante dans le Marketplace officiel."
  - id: minecraft:obs-resiliation-difficile-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/resiliation-difficile
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "L'abonnement Minecraft Realms se souscrit en quelques clics directement dans le jeu mais sa résiliation est impossible en jeu et impose de naviguer sur les portails externes Microsoft, PlayStation, Nintendo ou Apple."
    evidence:
      - source_url: https://www.minecraft.net/en-us/marketplace
        archive_url: https://web.archive.org/web/20261222011851/https://www.minecraft.net/en-us/marketplace
        quote: "Audit Palier 2-3 [resiliation-difficile -> observed] sur minecraft (Minecraft) : L'abonnement Minecraft Realms se souscrit en quelques clics directement dans le jeu mais sa résiliation est impossible en jeu et impose de naviguer sur les portails externes Microsoft, PlayStation, Nintendo ou Apple."
---

# Minecraft

Jeu d'aventure et de construction sandbox composé de blocs procéduraux développé par Mojang.
