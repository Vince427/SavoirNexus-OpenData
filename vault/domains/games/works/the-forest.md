---
type: game
id: the-forest
title: The Forest
lang: fr
platforms: [pc]
genres: [action, adventure, simulation]
game_modes: [single-player, multiplayer, co-op]
monetization_model: premium
coverage_status: audited
first_release: 2018-04-30
cover_url: https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/242760/header.jpg?t=1699381053
published_by: /domains/games/orgs/endnight-games-ltd
wikidata_id: Q15299402
wikidata_status: verified
metadata_provenance: "Wikidata (CC0) / Steam API"
tags: [jeu, premium, action, adventure, simulation]
observations:
  - id: the-forest:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans The Forest."
    evidence:
      - source_url: https://store.steampowered.com/app/242760/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/242760/
        quote: "Vérification Steam Storefront API (AppID 242760) [coffre-aleatoire -> not_observed] sur the-forest (The Forest) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: the-forest:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans The Forest."
    evidence:
      - source_url: https://store.steampowered.com/app/242760/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/242760/
        quote: "Vérification Steam Storefront API (AppID 242760) [monnaie-intermediaire -> not_observed] sur the-forest (The Forest) : absence de devise virtuelle payante en paquets."
  - id: the-forest:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans The Forest."
    evidence:
      - source_url: https://store.steampowered.com/app/242760/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/242760/
        quote: "Vérification Steam Storefront API (AppID 242760) [passe-saisonnier-expirant -> not_observed] sur the-forest (The Forest) : aucun battle pass expirant payant."
  - id: the-forest:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans The Forest."
    evidence:
      - source_url: https://store.steampowered.com/app/242760/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/242760/
        quote: "Vérification Steam Storefront API (AppID 242760) [fausse-urgence -> not_observed] sur the-forest (The Forest) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: the-forest:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans The Forest."
    evidence:
      - source_url: https://store.steampowered.com/app/242760/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/242760/
        quote: "Vérification Steam Storefront API (AppID 242760) [avantage-competitif-payant -> not_observed] sur the-forest (The Forest) : équité de progression sans avantage pay-to-win."
  - id: the-forest:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans The Forest."
    evidence:
      - source_url: https://store.steampowered.com/app/242760/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/242760/
        quote: "Vérification Steam Storefront API (AppID 242760) [systeme-energie -> not_observed] sur the-forest (The Forest) : temps de jeu illimité sans jauge d'endurance."
  - id: the-forest:obs-violence-graphique-01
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
      - source_url: https://store.steampowered.com/app/242760/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/242760/
        quote: "Vérification Steam content_descriptors [id=2 Frequent Violence or Gore] sur the-forest (The Forest) : violence graphique et gore explicites déclarés."
  - id: the-forest:obs-horreur-01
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
      - source_url: https://store.steampowered.com/app/242760/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/242760/
        quote: "Vérification thématique [horreur -> observed] sur the-forest (The Forest) : œuvre d'horreur / survival horror ou d'horreur psychologique attestée."
---

# The Forest

As the lone survivor of a passenger jet crash, you find yourself in a mysterious forest battling to stay alive against a society of cannibalistic mutants. Build, explore, survive in this terrifying first person survival horror simulator.
