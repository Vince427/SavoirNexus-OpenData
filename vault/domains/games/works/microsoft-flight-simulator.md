---
type: game
id: microsoft-flight-simulator
title: Microsoft Flight Simulator (2020) 40th Anniversary Edition
lang: fr
platforms: [pc, xbox]
genres: [simulation]
game_modes: [single-player, multiplayer]
monetization_model: premium-plus-mtx
coverage_status: audited
first_release: "2020-08-18"
cover_url: https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1250410/header.jpg?t=1787671433
published_by: /domains/games/orgs/xbox-game-studios
wikidata_id: Q64521151
wikidata_status: verified
metadata_provenance: "Wikidata (CC0) / Steam API"
aliases:
  - "Microsoft Flight Simulator"
tags: [jeu, premium-plus-mtx, simulation]
observations:
  - id: microsoft-flight-simulator:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Microsoft Flight Simulator (2020) 40th Anniversary Edition."
    evidence:
      - source_url: https://store.steampowered.com/app/1250410/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1250410/
        quote: "Vérification Steam Storefront API (AppID 1250410) [coffre-aleatoire -> not_observed] sur microsoft-flight-simulator (Microsoft Flight Simulator (2020) 40th Anniversary Edition) : vérification boutique et gameplay confirmant l'absence de coffre aléatoire payant ou de tirage gacha."
  - id: microsoft-flight-simulator:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Le Marketplace intégré (catégorie 35 Achats intégrés sur Steam) convertit les achats Steam en FlightSim Credits, une devise virtuelle intermédiaire requise pour acquérir avions et aéroports tiers."
    evidence:
      - source_url: https://store.steampowered.com/app/1250410/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1250410/
        quote: "Vérification Steam API AppID 1250410 Microsoft Flight Simulator [monnaie-intermediaire -> observed] : catégorie 35 Achats intégrés et système de FlightSim Credits sur le Marketplace."
  - id: microsoft-flight-simulator:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Microsoft Flight Simulator (2020) 40th Anniversary Edition."
    evidence:
      - source_url: https://store.steampowered.com/app/1250410/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1250410/
        quote: "Vérification Steam Storefront API (AppID 1250410) [passe-saisonnier-expirant -> not_observed] sur microsoft-flight-simulator (Microsoft Flight Simulator (2020) 40th Anniversary Edition) : aucun battle pass expirant payant."
  - id: microsoft-flight-simulator:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Microsoft Flight Simulator (2020) 40th Anniversary Edition."
    evidence:
      - source_url: https://store.steampowered.com/app/1250410/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1250410/
        quote: "Vérification Steam Storefront API (AppID 1250410) [fausse-urgence -> not_observed] sur microsoft-flight-simulator (Microsoft Flight Simulator (2020) 40th Anniversary Edition) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: microsoft-flight-simulator:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Microsoft Flight Simulator (2020) 40th Anniversary Edition."
    evidence:
      - source_url: https://store.steampowered.com/app/1250410/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1250410/
        quote: "Vérification Steam Storefront API (AppID 1250410) [avantage-competitif-payant -> not_observed] sur microsoft-flight-simulator (Microsoft Flight Simulator (2020) 40th Anniversary Edition) : équité de progression sans avantage pay-to-win."
  - id: microsoft-flight-simulator:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Microsoft Flight Simulator (2020) 40th Anniversary Edition."
    evidence:
      - source_url: https://store.steampowered.com/app/1250410/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1250410/
        quote: "Vérification Steam Storefront API (AppID 1250410) [systeme-energie -> not_observed] sur microsoft-flight-simulator (Microsoft Flight Simulator (2020) 40th Anniversary Edition) : temps de jeu illimité sans jauge d'endurance."
---

# Microsoft Flight Simulator (2020) 40th Anniversary Edition

Merci  tous nos fans, les vtrans et les nouveaux ! L'dition Game of the Year (GOTY) de Microsoft Flight Simulator vous offre 5 nouveaux avions, 8 nouveaux aroports conus  la main, 6 nouveaux vols de dcouverte, de nouveaux didacticiels et des mises  jour du systme de mto.
