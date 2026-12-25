---
type: game
id: civilization-v
title: "Sid Meier's Civilization V"
lang: fr
platforms: [pc]
genres: [strategy]
game_modes: [single-player, multiplayer]
monetization_model: premium
coverage_status: audited
first_release: 2010-09-23
cover_url: https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/8930/header.jpg?t=1724341158
published_by: /domains/games/orgs/2k
wikidata_id: Q2385
developer: "Firaxis Games"
wikidata_status: verified
metadata_provenance: "Wikidata (CC0) / Steam API"
tags: [jeu, premium, strategy]
observations:
  - id: civilization-v:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Sid Meier's Civilization V."
    evidence:
      - source_url: https://store.steampowered.com/app/8930/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/8930/
        quote: "Vérification Steam Storefront API (AppID 8930) [coffre-aleatoire -> not_observed] sur civilization-v (Sid Meier's Civilization V) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: civilization-v:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Sid Meier's Civilization V."
    evidence:
      - source_url: https://store.steampowered.com/app/8930/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/8930/
        quote: "Vérification Steam Storefront API (AppID 8930) [monnaie-intermediaire -> not_observed] sur civilization-v (Sid Meier's Civilization V) : absence de devise virtuelle payante en paquets."
  - id: civilization-v:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Sid Meier's Civilization V."
    evidence:
      - source_url: https://store.steampowered.com/app/8930/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/8930/
        quote: "Vérification Steam Storefront API (AppID 8930) [passe-saisonnier-expirant -> not_observed] sur civilization-v (Sid Meier's Civilization V) : aucun battle pass expirant payant."
  - id: civilization-v:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Sid Meier's Civilization V."
    evidence:
      - source_url: https://store.steampowered.com/app/8930/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/8930/
        quote: "Vérification Steam Storefront API (AppID 8930) [fausse-urgence -> not_observed] sur civilization-v (Sid Meier's Civilization V) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: civilization-v:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Sid Meier's Civilization V."
    evidence:
      - source_url: https://store.steampowered.com/app/8930/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/8930/
        quote: "Vérification Steam Storefront API (AppID 8930) [avantage-competitif-payant -> not_observed] sur civilization-v (Sid Meier's Civilization V) : équité de progression sans avantage pay-to-win."
  - id: civilization-v:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Sid Meier's Civilization V."
    evidence:
      - source_url: https://store.steampowered.com/app/8930/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/8930/
        quote: "Vérification Steam Storefront API (AppID 8930) [systeme-energie -> not_observed] sur civilization-v (Sid Meier's Civilization V) : temps de jeu illimité sans jauge d'endurance."
  - id: civilization-v:obs-politique-centrale-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/politique-centrale
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Place le choix des doctrines sociales, des idéologies modernes (Liberté, Ordre, Autocratie) et du Congrès mondial au centre de la stratégie."
    evidence:
      - source_url: https://store.steampowered.com/app/8930/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/8930/
        quote: "Vérification thématique [politique-centrale -> observed] sur civilization-v (Sid Meier's Civilization V) : Place le choix des doctrines sociales, des idéologies modernes (Liberté, Ordre, Autocratie) et du Congrès mondial au centre de la stratégie."
---

# Sid Meier's Civilization V

Crez, dcouvrez et tlchargez des cartes, scenarios, interfaces, etc... conus par des joueurs !
