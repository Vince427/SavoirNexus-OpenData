---
type: game
id: fragpunk
title: "FragPunk"
lang: fr
platforms: [pc, playstation, xbox]
genres: [shooter, action]
game_modes: [multiplayer, pvp, co-op]
monetization_model: free-to-play
publication_status: released
coverage_status: audited
first_release: "2025-03-06"
wikidata_id: Q126477337
wikidata_status: verified
cover_url: https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2943650/01250bedebbbe6825d6806a115707b4887452a7e/header.jpg?t=1797562377
published_by: /domains/games/orgs/netease-games
developer: "Bad Guitar Studio"
publisher: "NetEase Games"
storefronts: [steam, psn, xbox-store]
metadata_provenance: "Steam Storefront API (App 2943650) & Wikidata (Q126477337)"
tags: [jeu, audited, released, free-to-play, shooter, action, netease-games]
observations:
  - id: fragpunk:obs-coffre-aleatoire-01
    criterion: coffre-aleatoire
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Le jeu intègre des mécaniques de tirages aléatoires payants (Curiosity Pop Cans / loteries cosmétiques) pour obtenir des skins rares d'armes et de Lancers."
    evidence:
      - source_url: https://store.steampowered.com/app/2943650/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2943650/
        quote: "Audit Palier 1 [coffre-aleatoire -> observed] sur fragpunk : Système de loteries cosmétiques aléatoires (Curiosity Pop Cans) accessibles via la monnaie payante."
  - id: fragpunk:obs-monnaie-intermediaire-01
    criterion: monnaie-intermediaire
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "L'économie repose sur une architecture multi-devises incluant les FragPunk Coins achetables en argent réel ainsi que des jetons de boutique."
    evidence:
      - source_url: https://store.steampowered.com/app/2943650/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2943650/
        quote: "Audit Palier 1 [monnaie-intermediaire -> observed] sur fragpunk : Achat de FragPunk Coins en packs tarifaires au sein d'une économie comptant plusieurs devises virtuelles."
  - id: fragpunk:obs-passe-saisonnier-expirant-01
    criterion: passe-saisonnier-expirant
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Des passes de combat saisonniers (Premium et Ultimate) ainsi que des abonnements associés débloquent des récompenses liées à des saisons temporaires."
    evidence:
      - source_url: https://store.steampowered.com/app/2943650/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2943650/
        quote: "Audit Palier 1 [passe-saisonnier-expirant -> observed] sur fragpunk : Passes saisonniers payants Premium et Ultimate renouvelés à chaque saison de jeu."
  - id: fragpunk:obs-fausse-urgence-01
    criterion: fausse-urgence
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "La boutique cosmétique fait tourner des packs d'armes et bannières promotionnelles à disponibilité temporaire."
    evidence:
      - source_url: https://store.steampowered.com/app/2943650/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2943650/
        quote: "Audit Palier 1 [fausse-urgence -> observed] sur fragpunk : Boutique rotative affichant des lots et loteries cosmétiques à durée limitée."
  - id: fragpunk:obs-systeme-energie-01
    criterion: systeme-energie
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Aucune jauge d'énergie ne limite le nombre de parties compétitives ou rapides enchaînées."
    evidence:
      - source_url: https://store.steampowered.com/app/2943650/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2943650/
        quote: "Audit Palier 1 [systeme-energie -> not_observed] sur fragpunk : Matchmaking gratuit illimité sans compteur d'endurance."
  - id: fragpunk:obs-avantage-competitif-payant-01
    criterion: avantage-competitif-payant
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Bien que le déblocage des Lancers demande du temps ou un achat, les cartes Shard et l'armement en match ne confèrent pas de bonus statistiques payants."
    evidence:
      - source_url: https://store.steampowered.com/app/2943650/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2943650/
        quote: "Audit Palier 1 [avantage-competitif-payant -> not_observed] sur fragpunk : Affrontements PvP 5v5 reposant sur des armes et cartes Shard non améliorables en argent réel."
  - id: fragpunk:obs-anti-triche-noyau-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/anti-triche-noyau
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Déploie sur PC l'anti-triche au niveau noyau NEAC Protect (pilote noyau Ring 0 NeacSafe64.sys)."
    evidence:
      - source_url: https://store.steampowered.com/app/2943650/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2943650/
        quote: "Vérification technique [anti-triche-noyau -> observed] sur fragpunk (FragPunk) : présence attestée de NEAC Protect sur la version PC."
  - id: fragpunk:obs-paquet-force-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/paquet-force
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Les FragPunk Coins sont vendus par paliers fixes incommensurables avec le prix unitaire des skins d'armes et du passe saisonnier."
    evidence:
      - source_url: https://store.steampowered.com/app/2943650/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2943650/
        quote: "Audit Palier 2-3 [paquet-force -> observed] sur fragpunk (FragPunk) : Les FragPunk Coins sont vendus par paliers fixes incommensurables avec le prix unitaire des skins d'armes et du passe saisonnier."
---

# FragPunk

FPS tactique 5v5 free-to-play de Bad Guitar Studio et NetEase Games dynamisé par des cartes Shard modifiant les règles de chaque manche. Son économie repose sur les FragPunk Coins, des loteries cosmétiques et des passes saisonniers.

Audité sur les six critères structurels du Palier 1 (`4/6` pratiques observées : `coffre-aleatoire`, `monnaie-intermediaire`, `passe-saisonnier-expirant`, `fausse-urgence`), **FragPunk** relève du modèle free-to-play.
