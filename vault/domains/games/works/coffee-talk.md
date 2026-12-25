---
type: game
id: coffee-talk
title: "Coffee Talk"
lang: fr
platforms: [pc, playstation, xbox, nintendo-switch]
genres: [simulation]
game_modes: [single-player]
monetization_model: premium
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/914800/header.jpg
coverage_status: audited
first_release: 2020-01-29
published_by: /domains/games/orgs/toge-productions
tags: [jeu, premium, simulation]
observations:
  - id: coffee-talk:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Coffee Talk."
    evidence:
      - source_url: https://store.steampowered.com/app/914800/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/914800/
        quote: "Vérification Steam Storefront API (AppID 914800) [coffre-aleatoire -> not_observed] sur coffee-talk (Coffee Talk) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: coffee-talk:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Coffee Talk."
    evidence:
      - source_url: https://store.steampowered.com/app/914800/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/914800/
        quote: "Vérification Steam Storefront API (AppID 914800) [monnaie-intermediaire -> not_observed] sur coffee-talk (Coffee Talk) : absence de devise virtuelle payante en paquets."
  - id: coffee-talk:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Coffee Talk."
    evidence:
      - source_url: https://store.steampowered.com/app/914800/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/914800/
        quote: "Vérification Steam Storefront API (AppID 914800) [passe-saisonnier-expirant -> not_observed] sur coffee-talk (Coffee Talk) : aucun battle pass expirant payant."
  - id: coffee-talk:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Coffee Talk."
    evidence:
      - source_url: https://store.steampowered.com/app/914800/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/914800/
        quote: "Vérification Steam Storefront API (AppID 914800) [fausse-urgence -> not_observed] sur coffee-talk (Coffee Talk) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: coffee-talk:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Coffee Talk."
    evidence:
      - source_url: https://store.steampowered.com/app/914800/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/914800/
        quote: "Vérification Steam Storefront API (AppID 914800) [avantage-competitif-payant -> not_observed] sur coffee-talk (Coffee Talk) : équité de progression sans avantage pay-to-win."
  - id: coffee-talk:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Coffee Talk."
    evidence:
      - source_url: https://store.steampowered.com/app/914800/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/914800/
        quote: "Vérification Steam Storefront API (AppID 914800) [systeme-energie -> not_observed] sur coffee-talk (Coffee Talk) : temps de jeu illimité sans jauge d'endurance."
  - id: coffee-talk:obs-discrimination-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/discrimination
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Utilise son cadre fantastique urbain comme allégorie explicite du racisme, des discriminations culturelles et des préjugés sociaux."
    evidence:
      - source_url: https://store.steampowered.com/app/914800/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/914800/
        quote: "Vérification thématique [discrimination -> observed] sur coffee-talk (Coffee Talk) : Utilise son cadre fantastique urbain comme allégorie explicite du racisme, des discriminations culturelles et des préjugés sociaux."
---

# Coffee Talk

Aventure chaleureuse et apaisante servant des cafés et écoutant les histoires d'habitants d'un Seattle fantastique.
