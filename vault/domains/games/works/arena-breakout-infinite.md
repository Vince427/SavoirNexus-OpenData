---
type: game
id: arena-breakout-infinite
title: "Arena Breakout: Infinite"
lang: fr
platforms: [pc]
genres: [shooter, action, survival]
game_modes: [multiplayer, pvp, co-op]
monetization_model: free-to-play
publication_status: released
coverage_status: audited
first_release: "2025-09-15"
wikidata_id: Q125534442
wikidata_status: verified
cover_url: https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2073620/eccc13f9398a6af599a78ec7a437d6540f43a3c5/header.jpg?t=1797596315
developer: "MoreFun Studios"
publisher: "MoreFun Studios"
storefronts: [steam]
metadata_provenance: "Steam Storefront API (App 2073620) & Wikidata (Q125534442)"
tags: [jeu, audited, released, free-to-play, shooter, action, survival]
observations:
  - id: arena-breakout-infinite:obs-coffre-aleatoire-01
    criterion: coffre-aleatoire
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Les cosmétiques haut de gamme (skins d'armes, gants, couteaux) sont commercialisés via des tirages aléatoires de type loterie/gacha payants."
    evidence:
      - source_url: https://store.steampowered.com/app/2073620/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2073620/
        quote: "Audit Palier 1 [coffre-aleatoire -> observed] sur arena-breakout-infinite : Système de tirages cosmétiques aléatoires payants en Bonds pour skins d'armes et armes de mêlée rares."
  - id: arena-breakout-infinite:obs-monnaie-intermediaire-01
    criterion: monnaie-intermediaire
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Les Bonds constituent la monnaie virtuelle achetée contre argent réel pour financer le Battle Pass, les tirages cosmétiques et les coffres sécurisés."
    evidence:
      - source_url: https://store.steampowered.com/app/2073620/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2073620/
        quote: "Audit Palier 1 [monnaie-intermediaire -> observed] sur arena-breakout-infinite : Achats intégrés de packs de Bonds convertis en passes, emplacements de confort et cosmétiques."
  - id: arena-breakout-infinite:obs-passe-saisonnier-expirant-01
    criterion: passe-saisonnier-expirant
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Le Battle Pass saisonnier payant en Bonds comporte des récompenses et fournitures liées à une durée de saison limitée."
    evidence:
      - source_url: https://store.steampowered.com/app/2073620/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2073620/
        quote: "Audit Palier 1 [passe-saisonnier-expirant -> observed] sur arena-breakout-infinite : Passe de combat saisonnier payant en Bonds à réinitialisation périodique."
  - id: arena-breakout-infinite:obs-fausse-urgence-01
    criterion: fausse-urgence
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Les loteries cosmétiques et lots d'équipement visuel tournent sur des événements temporaires avec comptes à rebours."
    evidence:
      - source_url: https://store.steampowered.com/app/2073620/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2073620/
        quote: "Audit Palier 1 [fausse-urgence -> observed] sur arena-breakout-infinite : Bannières cosmétiques et offres promotionnelles à durée limitée renouvelées par saison."
  - id: arena-breakout-infinite:obs-systeme-energie-01
    criterion: systeme-energie
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Aucune jauge d'énergie ne limite le nombre de raids d'extraction lançables par session."
    evidence:
      - source_url: https://store.steampowered.com/app/2073620/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2073620/
        quote: "Audit Palier 1 [systeme-energie -> not_observed] sur arena-breakout-infinite : Accès illimité aux raids multijoueurs sans système d'endurance."
  - id: arena-breakout-infinite:obs-avantage-competitif-payant-01
    criterion: avantage-competitif-payant
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Après la suppression de l'achat direct de Koen en argent réel, les armes, armures et munitions de combat doivent être gagnées en raid ; les Bonds restent limités au confort et aux cosmétiques."
    evidence:
      - source_url: https://store.steampowered.com/app/2073620/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2073620/
        quote: "Audit Palier 1 [avantage-competitif-payant -> not_observed] sur arena-breakout-infinite : Suppression confirmée de la vente directe de Koen : l'équipement de combat s'obtient uniquement par extraction et jeu."
  - id: arena-breakout-infinite:obs-anti-triche-noyau-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/anti-triche-noyau
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Déploie sur PC l'anti-triche au niveau noyau Anti-Cheat Expert / ACE (pilote noyau Ring 0 ACE-BASE.sys), bloquant l'exécution sous Linux / SteamOS (Proton)."
    evidence:
      - source_url: https://store.steampowered.com/app/2073620/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2073620/
        quote: "Vérification technique [anti-triche-noyau -> observed] sur arena-breakout-infinite (Arena Breakout: Infinite) : présence attestée de Anti-Cheat Expert sur la version PC."
  - id: arena-breakout-infinite:obs-paquet-force-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/paquet-force
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Les Bonds d'Arena Breakout: Infinite sont vendus par paliers de recharge fixes décalés du tarif des coffres sécurisés, lots et cosmétiques."
    evidence:
      - source_url: https://store.steampowered.com/app/2073620/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2073620/
        quote: "Audit Palier 2-3 [paquet-force -> observed] sur arena-breakout-infinite (Arena Breakout: Infinite) : Les Bonds d'Arena Breakout: Infinite sont vendus par paliers de recharge fixes décalés du tarif des coffres sécurisés, lots et cosmétiques."
  - id: arena-breakout-infinite:obs-guerre-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/guerre
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Arena Breakout: Infinite place des combats tactiques militaires réalistes avec armes à feu et équipement balistique au premier plan."
    evidence:
      - source_url: https://store.steampowered.com/app/2073620/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2073620/
        quote: "Audit Palier 2-3 [guerre -> observed] sur arena-breakout-infinite (Arena Breakout: Infinite) : Arena Breakout: Infinite place des combats tactiques militaires réalistes avec armes à feu et équipement balistique au premier plan."
---

# Arena Breakout: Infinite

Jeu de tir d'extraction tactique free-to-play sur PC développé par MoreFun Studios. Après le retrait de l'achat direct de Koen, la monétisation repose sur les Bonds, le Battle Pass et les tirages cosmétiques aléatoires.

Audité sur les six critères structurels du Palier 1 (`4/6` pratiques observées : `coffre-aleatoire`, `monnaie-intermediaire`, `passe-saisonnier-expirant`, `fausse-urgence`), **Arena Breakout: Infinite** relève du modèle free-to-play.
