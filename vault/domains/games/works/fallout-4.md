---
type: game
id: fallout-4
title: Fallout 4
lang: fr
platforms: [pc]
genres: [rpg]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2015-11-09
cover_url: https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/377160/header.jpg?t=1786648137
published_by: /domains/games/orgs/bethesda-softworks
wikidata_id: Q10493813
developer: "Bethesda Game Studios"
wikidata_status: verified
metadata_provenance: "Wikidata (CC0) / Steam API"
tags: [jeu, premium, rpg]
observations:
  - id: fallout-4:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Fallout 4."
    evidence:
      - source_url: https://store.steampowered.com/app/377160/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/377160/
        quote: "Vérification Steam Storefront API (AppID 377160) [coffre-aleatoire -> not_observed] sur fallout-4 (Fallout 4) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: fallout-4:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Fallout 4."
    evidence:
      - source_url: https://store.steampowered.com/app/377160/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/377160/
        quote: "Vérification Steam Storefront API (AppID 377160) [monnaie-intermediaire -> not_observed] sur fallout-4 (Fallout 4) : absence de devise virtuelle payante en paquets."
  - id: fallout-4:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Fallout 4."
    evidence:
      - source_url: https://store.steampowered.com/app/377160/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/377160/
        quote: "Vérification Steam Storefront API (AppID 377160) [passe-saisonnier-expirant -> not_observed] sur fallout-4 (Fallout 4) : aucun battle pass expirant payant."
  - id: fallout-4:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Fallout 4."
    evidence:
      - source_url: https://store.steampowered.com/app/377160/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/377160/
        quote: "Vérification Steam Storefront API (AppID 377160) [fausse-urgence -> not_observed] sur fallout-4 (Fallout 4) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: fallout-4:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Fallout 4."
    evidence:
      - source_url: https://store.steampowered.com/app/377160/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/377160/
        quote: "Vérification Steam Storefront API (AppID 377160) [avantage-competitif-payant -> not_observed] sur fallout-4 (Fallout 4) : équité de progression sans avantage pay-to-win."
  - id: fallout-4:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Fallout 4."
    evidence:
      - source_url: https://store.steampowered.com/app/377160/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/377160/
        quote: "Vérification Steam Storefront API (AppID 377160) [systeme-energie -> not_observed] sur fallout-4 (Fallout 4) : temps de jeu illimité sans jauge d'endurance."
  - id: fallout-4:obs-violence-graphique-01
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
      - source_url: https://store.steampowered.com/app/377160/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/377160/
        quote: "Vérification Steam content_descriptors [id=2 Frequent Violence or Gore] sur fallout-4 (Fallout 4) : violence graphique et gore explicites déclarés."
---

# Fallout 4

Fallout 4 a t cr par Bethesda Game Studios, les crateurs prims de Starfield et The Elder Scrolls V: Skyrim. Vritable rfrence du jeu de rle en monde ouvert, il a reu plus de 200 distinctions, dont celles de jeu de l'anne par DICE et BAFTA.
