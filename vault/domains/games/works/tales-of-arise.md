---
type: game
id: tales-of-arise
title: "Tales of Arise"
lang: fr
platforms: [pc, playstation, xbox]
genres: [rpg, action]
game_modes: [single-player]
monetization_model: premium
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/740130/header.jpg
coverage_status: audited
first_release: 2021-09-10
published_by: /domains/games/orgs/bandai-namco
tags: [jeu, premium, rpg, action]
observations:
  - id: tales-of-arise:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Tales of Arise."
    evidence:
      - source_url: https://store.steampowered.com/app/740130/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/740130/
        quote: "Vérification Steam Storefront API (AppID 740130) [coffre-aleatoire -> not_observed] sur tales-of-arise (Tales of Arise) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: tales-of-arise:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Tales of Arise."
    evidence:
      - source_url: https://store.steampowered.com/app/740130/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/740130/
        quote: "Vérification Steam Storefront API (AppID 740130) [monnaie-intermediaire -> not_observed] sur tales-of-arise (Tales of Arise) : absence de devise virtuelle payante en paquets."
  - id: tales-of-arise:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Tales of Arise."
    evidence:
      - source_url: https://store.steampowered.com/app/740130/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/740130/
        quote: "Vérification Steam Storefront API (AppID 740130) [passe-saisonnier-expirant -> not_observed] sur tales-of-arise (Tales of Arise) : aucun battle pass expirant payant."
  - id: tales-of-arise:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Tales of Arise."
    evidence:
      - source_url: https://store.steampowered.com/app/740130/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/740130/
        quote: "Vérification Steam Storefront API (AppID 740130) [fausse-urgence -> not_observed] sur tales-of-arise (Tales of Arise) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: tales-of-arise:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Tales of Arise."
    evidence:
      - source_url: https://store.steampowered.com/app/740130/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/740130/
        quote: "Vérification Steam Storefront API (AppID 740130) [avantage-competitif-payant -> not_observed] sur tales-of-arise (Tales of Arise) : équité de progression sans avantage pay-to-win."
  - id: tales-of-arise:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Tales of Arise."
    evidence:
      - source_url: https://store.steampowered.com/app/740130/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/740130/
        quote: "Vérification Steam Storefront API (AppID 740130) [systeme-energie -> not_observed] sur tales-of-arise (Tales of Arise) : temps de jeu illimité sans jauge d'endurance."
  - id: tales-of-arise:obs-discrimination-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/discrimination
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Place trois siècles d'asservissement colonial et de discrimination ethnique des Dahnans par les Renans au cœur du scénario."
    evidence:
      - source_url: https://store.steampowered.com/app/740130/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/740130/
        quote: "Vérification thématique [discrimination -> observed] sur tales-of-arise (Tales of Arise) : Place trois siècles d'asservissement colonial et de discrimination ethnique des Dahnans par les Renans au cœur du scénario."
---

# Tales of Arise

Renouveau graphique et dynamique de la saga Tales of porté par l'affranchissement des peuples de Dahna et Rena.
