---
type: game
id: wikidata-q758920
title: "Audition Online"
lang: fr
platforms: [pc]
genres: [casual, mmo]
game_modes: [multiplayer, co-op, pvp, mmo]
monetization_model: free-to-play
publication_status: released
coverage_status: audited
wikidata_id: Q758920
metadata_provenance: "Wikidata (CC0)"
first_release: 2004-10-14
cover_url: "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/349720/header.jpg"
tags: [jeu, audited, released, casual]
observations:
  - id: wikidata-q758920:obs-coffre-aleatoire-01
    criterion: coffre-aleatoire
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-27"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-wikidata-2006-2007-batch-audit.md
    statement: "Présence de tickets gacha, boîtes Mystery Shopper et tirages aléatoires en boutique pour remporter des tenues permanentes rares."
    evidence:
      - source_url: https://store.steampowered.com/app/349720/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/349720/
        quote: "Relevé d'audit [coffre-aleatoire -> observed] sur wikidata-q758920 : mécaniques gacha documentées sur les boutiques officielles d'Audition."
  - id: wikidata-q758920:obs-monnaie-intermediaire-01
    criterion: monnaie-intermediaire
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-27"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-wikidata-2006-2007-batch-audit.md
    statement: "Double monnaie distinguant les Den gagnés en jeu du Cash premium (Bana Cash / Nexon Cash) acheté en argent réel."
    evidence:
      - source_url: https://store.steampowered.com/app/349720/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/349720/
        quote: "Relevé d'audit [monnaie-intermediaire -> observed] sur wikidata-q758920 : achats au Fashion Mall facturés en monnaie Cash intermédiaire."
  - id: wikidata-q758920:obs-passe-saisonnier-expirant-01
    criterion: passe-saisonnier-expirant
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-27"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-wikidata-2006-2007-batch-audit.md
    statement: "Aucun passe de combat saisonnier payant à paliers sur le client PC historique."
    evidence:
      - source_url: https://store.steampowered.com/app/349720/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/349720/
        quote: "Relevé d'audit [passe-saisonnier-expirant -> not_observed] sur wikidata-q758920 : modèle de boutique directe et gacha sans battle pass PC."
  - id: wikidata-q758920:obs-fausse-urgence-01
    criterion: fausse-urgence
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-27"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-wikidata-2006-2007-batch-audit.md
    statement: "Système de location d'articles à durée limitée (7 ou 30 jours) et ventes temporaires d'accessoires exclusifs."
    evidence:
      - source_url: https://store.steampowered.com/app/349720/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/349720/
        quote: "Relevé d'audit [fausse-urgence -> observed] sur wikidata-q758920 : expiration programmée des tenues louées incitant au rachat."
  - id: wikidata-q758920:obs-avantage-competitif-payant-01
    criterion: avantage-competitif-payant
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-27"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-wikidata-2006-2007-batch-audit.md
    statement: "Boutique vendant des métronome/guides visuels de rythme, multiplicateurs de Den/EXP et objets à bonus statistiques."
    evidence:
      - source_url: https://store.steampowered.com/app/349720/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/349720/
        quote: "Relevé d'audit [avantage-competitif-payant -> observed] sur wikidata-q758920 : objets fonctionnels payants facilitant le timing, le score et les gains."
  - id: wikidata-q758920:obs-systeme-energie-01
    criterion: systeme-energie
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-27"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-wikidata-2006-2007-batch-audit.md
    statement: "Aucune jauge d'énergie bloquant l'entrée dans les salons de danse sur PC."
    evidence:
      - source_url: https://store.steampowered.com/app/349720/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/349720/
        quote: "Relevé d'audit [systeme-energie -> not_observed] sur wikidata-q758920 : parties rythmiques enchaînables sans limite d'endurance."
  - id: wikidata-q758920:obs-anti-triche-noyau-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/anti-triche-noyau
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Déploie sur PC l'anti-triche au niveau noyau XIGNCODE3 (pilote noyau Ring 0 xhunter1.sys), bloquant l'exécution sous Linux / SteamOS (Proton)."
    evidence:
      - source_url: https://store.steampowered.com/app/349720/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/349720/
        quote: "Vérification technique [anti-triche-noyau -> observed] sur wikidata-q758920 (Audition Online) : présence attestée de XIGNCODE3 sur la version PC."
---

# Audition Online

MMO de danse free-to-play lancé en Corée en octobre 2004 puis déployé mondialement à partir de 2006, pionnier du Fashion Mall à **Cash**, tickets gacha, locations 7/30 jours et objets d'aide/multiplicateurs (audit Palier 1 : 4/6).
