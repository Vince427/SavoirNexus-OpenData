---
type: game
id: rematch
title: "REMATCH"
lang: fr
platforms: [pc, playstation, xbox]
genres: [sports, action]
game_modes: [multiplayer, co-op, pvp]
monetization_model: premium-plus-mtx
publication_status: released
coverage_status: audited
first_release: "2025-06-19"
wikidata_id: Q131434638
wikidata_status: verified
cover_url: https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2138720/header.jpg?t=1796807011
published_by: /domains/games/orgs/kepler-interactive
developer: "Sloclap"
publisher: "Sloclap / Kepler Interactive"
storefronts: [steam, psn, xbox-store]
metadata_provenance: "Steam Storefront API (App 2138720) & Wikidata (Q131434638)"
tags: [jeu, audited, released, premium-plus-mtx, sports, action, kepler-interactive]
observations:
  - id: rematch:obs-coffre-aleatoire-01
    criterion: coffre-aleatoire
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Aucun coffre aléatoire payant ni système de tirage gacha ; tous les éléments cosmétiques sont affichés à prix fixe."
    evidence:
      - source_url: https://store.steampowered.com/app/2138720/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2138720/
        quote: "Audit Palier 1 [coffre-aleatoire -> not_observed] sur rematch : Boutique cosmétique REMATCH sans mécanisme de loot box ni récompense aléatoire payante."
  - id: rematch:obs-monnaie-intermediaire-01
    criterion: monnaie-intermediaire
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Les Quants constituent la monnaie virtuelle achetée en argent réel pour acquérir des tenues cosmétiques et le Captain Pass."
    evidence:
      - source_url: https://store.steampowered.com/app/2138720/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2138720/
        quote: "Audit Palier 1 [monnaie-intermediaire -> observed] sur rematch : Achat de Quants en boutique pour débloquer le Captain Pass et des articles de personnalisation."
  - id: rematch:obs-passe-saisonnier-expirant-01
    criterion: passe-saisonnier-expirant
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Le Captain Pass fonctionne par saisons à durée limitée avec paliers de récompenses cosmétiques payants."
    evidence:
      - source_url: https://store.steampowered.com/app/2138720/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2138720/
        quote: "Audit Palier 1 [passe-saisonnier-expirant -> observed] sur rematch : Passe saisonnier Captain Pass offrant des récompenses thématiques liées au calendrier de chaque saison."
  - id: rematch:obs-fausse-urgence-01
    criterion: fausse-urgence
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "La boutique en ligne renouvelle périodiquement ses lots cosmétiques par rotations temporaires."
    evidence:
      - source_url: https://store.steampowered.com/app/2138720/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2138720/
        quote: "Audit Palier 1 [fausse-urgence -> observed] sur rematch : Vitrine cosmétique à rotation périodique mettant en avant des tenues disponibles temporairement."
  - id: rematch:obs-systeme-energie-01
    criterion: systeme-energie
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Aucune jauge d'énergie ni limite de matchs ne restreint les sessions multijoueurs."
    evidence:
      - source_url: https://store.steampowered.com/app/2138720/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2138720/
        quote: "Audit Palier 1 [systeme-energie -> not_observed] sur rematch : Matchmaking en ligne accessible librement sans compteur d'endurance."
  - id: rematch:obs-avantage-competitif-payant-01
    criterion: avantage-competitif-payant
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Le gameplay compétitif 5v5 repose uniquement sur l'habileté des joueurs ; aucun bonus de statistiques ou d'aptitudes n'est vendu."
    evidence:
      - source_url: https://store.steampowered.com/app/2138720/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2138720/
        quote: "Audit Palier 1 [avantage-competitif-payant -> not_observed] sur rematch : Matchs de football arcade strictement équilibrés sans aucun achat conférant d'avantage en jeu."
  - id: rematch:obs-anti-triche-noyau-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/anti-triche-noyau
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Déploie sur PC l'anti-triche au niveau noyau Easy Anti-Cheat (pilote noyau Ring 0 EasyAntiCheat.sys / EasyAntiCheat_EOS.sys)."
    evidence:
      - source_url: https://store.steampowered.com/app/2138720/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2138720/
        quote: "Vérification technique [anti-triche-noyau -> observed] sur rematch (REMATCH) : présence attestée de Easy Anti-Cheat sur la version PC."
  - id: rematch:obs-paquet-force-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/paquet-force
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "La monnaie virtuelle de REMATCH est vendue en paquets fixes décalés du prix unitaire du passe saisonnier et des ensembles cosmétiques."
    evidence:
      - source_url: https://store.steampowered.com/app/2138720/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2138720/
        quote: "Audit Palier 2-3 [paquet-force -> observed] sur rematch (REMATCH) : La monnaie virtuelle de REMATCH est vendue en paquets fixes décalés du prix unitaire du passe saisonnier et des ensembles cosmétiques."
  - id: rematch:obs-probabilites-opaques-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/probabilites-opaques
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "La boutique de REMATCH commercialise des objets cosmétiques et passes au contenu défini sans coffres aléatoires payants."
    evidence:
      - source_url: https://store.steampowered.com/app/2138720/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2138720/
        quote: "Audit Palier 2-3 [probabilites-opaques -> not_observed] sur rematch (REMATCH) : La boutique de REMATCH commercialise des objets cosmétiques et passes au contenu défini sans coffres aléatoires payants."
---

# REMATCH

Jeu de football arcade multijoueur à la troisième personne développé par Sloclap (*Sifu*). Vendu à prix modéré sans avantage de gameplay payant, il comporte la monnaie virtuelle Quants, un Captain Pass saisonnier et une boutique cosmétique rotative.

Audité sur les six critères structurels du Palier 1 (`3/6` pratiques observées : `monnaie-intermediaire`, `passe-saisonnier-expirant`, `fausse-urgence`), **REMATCH** relève du modèle achat unique avec microtransactions (`premium-plus-mtx`).
