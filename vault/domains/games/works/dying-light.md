---
type: game
id: dying-light
title: "Dying Light"
lang: fr
platforms: [pc, playstation, xbox, nintendo-switch]
genres: [action, survival, horror]
game_modes: [single-player, multiplayer, co-op]
monetization_model: premium
coverage_status: audited
first_release: 2015-01-27
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/239140/header.jpg
published_by: /domains/games/orgs/techland
wikidata_id: Q13415302
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium, action, survival, horror]
observations:
  - id: dying-light:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Dying Light."
    evidence:
      - source_url: https://store.steampowered.com/app/239140/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/239140/
        quote: "Vérification Steam Storefront API (AppID 239140) [coffre-aleatoire -> not_observed] sur dying-light (Dying Light) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: dying-light:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Dying Light."
    evidence:
      - source_url: https://store.steampowered.com/app/239140/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/239140/
        quote: "Vérification Steam Storefront API (AppID 239140) [monnaie-intermediaire -> not_observed] sur dying-light (Dying Light) : absence de devise virtuelle payante en paquets."
  - id: dying-light:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Dying Light."
    evidence:
      - source_url: https://store.steampowered.com/app/239140/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/239140/
        quote: "Vérification Steam Storefront API (AppID 239140) [passe-saisonnier-expirant -> not_observed] sur dying-light (Dying Light) : aucun battle pass expirant payant."
  - id: dying-light:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Dying Light."
    evidence:
      - source_url: https://store.steampowered.com/app/239140/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/239140/
        quote: "Vérification Steam Storefront API (AppID 239140) [fausse-urgence -> not_observed] sur dying-light (Dying Light) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: dying-light:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Dying Light."
    evidence:
      - source_url: https://store.steampowered.com/app/239140/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/239140/
        quote: "Vérification Steam Storefront API (AppID 239140) [avantage-competitif-payant -> not_observed] sur dying-light (Dying Light) : équité de progression sans avantage pay-to-win."
  - id: dying-light:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Dying Light."
    evidence:
      - source_url: https://store.steampowered.com/app/239140/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/239140/
        quote: "Vérification Steam Storefront API (AppID 239140) [systeme-energie -> not_observed] sur dying-light (Dying Light) : temps de jeu illimité sans jauge d'endurance."
  - id: dying-light:obs-violence-graphique-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/violence-graphique
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Dépeint des scènes explicites de violence sanglante, blessures graves ou démembrements (descripteur de contenu Steam n° 2 : Violence fréquente ou gore)."
    evidence:
      - source_url: https://store.steampowered.com/app/239140/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/239140/
        quote: "Vérification Steam content_descriptors [id=2 Frequent Violence or Gore] sur dying-light (Dying Light) : violence graphique et gore explicites déclarés."
  - id: dying-light:obs-horreur-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/horreur
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Repose sur un climat de terreur soutenu, d'épouvante ou d'horreur psychologique intense destiné à provoquer l'effroi chez le joueur."
    evidence:
      - source_url: https://store.steampowered.com/app/239140/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/239140/
        quote: "Vérification thématique [horreur -> observed] sur dying-light (Dying Light) : œuvre d'horreur / survival horror ou d'horreur psychologique attestée."
---

# Dying Light

Jeu d'action de survie en monde ouvert mêlant parkour fluide et apocalypse zombie.
