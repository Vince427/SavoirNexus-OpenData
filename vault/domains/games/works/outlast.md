---
type: game
id: outlast
title: "Outlast"
lang: fr
platforms: [pc, playstation, xbox, nintendo-switch]
genres: [horror]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2013-09-04
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/238320/header.jpg
published_by: /domains/games/orgs/red-barrels
wikidata_id: Q14777538
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium, horror]
observations:
  - id: outlast:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Outlast."
    evidence:
      - source_url: https://store.steampowered.com/app/238320/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/238320/
        quote: "Vérification Steam Storefront API (AppID 238320) [coffre-aleatoire -> not_observed] sur outlast (Outlast) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: outlast:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Outlast."
    evidence:
      - source_url: https://store.steampowered.com/app/238320/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/238320/
        quote: "Vérification Steam Storefront API (AppID 238320) [monnaie-intermediaire -> not_observed] sur outlast (Outlast) : absence de devise virtuelle payante en paquets."
  - id: outlast:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Outlast."
    evidence:
      - source_url: https://store.steampowered.com/app/238320/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/238320/
        quote: "Vérification Steam Storefront API (AppID 238320) [passe-saisonnier-expirant -> not_observed] sur outlast (Outlast) : aucun battle pass expirant payant."
  - id: outlast:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Outlast."
    evidence:
      - source_url: https://store.steampowered.com/app/238320/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/238320/
        quote: "Vérification Steam Storefront API (AppID 238320) [fausse-urgence -> not_observed] sur outlast (Outlast) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: outlast:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Outlast."
    evidence:
      - source_url: https://store.steampowered.com/app/238320/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/238320/
        quote: "Vérification Steam Storefront API (AppID 238320) [avantage-competitif-payant -> not_observed] sur outlast (Outlast) : équité de progression sans avantage pay-to-win."
  - id: outlast:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Outlast."
    evidence:
      - source_url: https://store.steampowered.com/app/238320/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/238320/
        quote: "Vérification Steam Storefront API (AppID 238320) [systeme-energie -> not_observed] sur outlast (Outlast) : temps de jeu illimité sans jauge d'endurance."
  - id: outlast:obs-violence-graphique-01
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
      - source_url: https://store.steampowered.com/app/238320/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/238320/
        quote: "Vérification Steam content_descriptors [id=2 Frequent Violence or Gore] sur outlast (Outlast) : violence graphique et gore explicites déclarés."
  - id: outlast:obs-horreur-01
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
      - source_url: https://store.steampowered.com/app/238320/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/238320/
        quote: "Vérification thématique [horreur -> observed] sur outlast (Outlast) : œuvre d'horreur / survival horror ou d'horreur psychologique attestée."
  - id: outlast:obs-sexualite-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/sexualite
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Comporte des scènes explicites de nudité ou de contenu sexuel adulte (descripteur de contenu Steam [1] : Nudité / Contenu sexuel)."
    evidence:
      - source_url: https://store.steampowered.com/app/238320/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/238320/
        quote: "Vérification Steam content_descriptors [ids=[1] Nudity/Sexual Content] sur outlast (Outlast) : présence déclarée de nudité ou de scènes sexuelles explicites."
---

# Outlast

Survival-horror à la première personne dans un asile psychiatrique terrifiant armé d'un caméscope.
