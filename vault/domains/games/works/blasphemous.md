---
type: game
id: blasphemous
title: "Blasphemous"
lang: fr
platforms: [pc, playstation, xbox, nintendo-switch]
genres: [action, platformer, roguelike]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2019-09-10
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/774361/header.jpg
published_by: /domains/games/orgs/team17
wikidata_id: Q64624738
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium, action, platformer, roguelike]
observations:
  - id: blasphemous:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Blasphemous."
    evidence:
      - source_url: https://store.steampowered.com/app/774361/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/774361/
        quote: "Vérification Steam Storefront API (AppID 774361) [coffre-aleatoire -> not_observed] sur blasphemous (Blasphemous) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: blasphemous:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Blasphemous."
    evidence:
      - source_url: https://store.steampowered.com/app/774361/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/774361/
        quote: "Vérification Steam Storefront API (AppID 774361) [monnaie-intermediaire -> not_observed] sur blasphemous (Blasphemous) : absence de devise virtuelle payante en paquets."
  - id: blasphemous:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Blasphemous."
    evidence:
      - source_url: https://store.steampowered.com/app/774361/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/774361/
        quote: "Vérification Steam Storefront API (AppID 774361) [passe-saisonnier-expirant -> not_observed] sur blasphemous (Blasphemous) : aucun battle pass expirant payant."
  - id: blasphemous:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Blasphemous."
    evidence:
      - source_url: https://store.steampowered.com/app/774361/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/774361/
        quote: "Vérification Steam Storefront API (AppID 774361) [fausse-urgence -> not_observed] sur blasphemous (Blasphemous) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: blasphemous:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Blasphemous."
    evidence:
      - source_url: https://store.steampowered.com/app/774361/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/774361/
        quote: "Vérification Steam Storefront API (AppID 774361) [avantage-competitif-payant -> not_observed] sur blasphemous (Blasphemous) : équité de progression sans avantage pay-to-win."
  - id: blasphemous:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Blasphemous."
    evidence:
      - source_url: https://store.steampowered.com/app/774361/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/774361/
        quote: "Vérification Steam Storefront API (AppID 774361) [systeme-energie -> not_observed] sur blasphemous (Blasphemous) : temps de jeu illimité sans jauge d'endurance."
  - id: blasphemous:obs-violence-graphique-01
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
      - source_url: https://store.steampowered.com/app/774361/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/774361/
        quote: "Vérification Steam content_descriptors [id=2 Frequent Violence or Gore] sur blasphemous (Blasphemous) : violence graphique et gore explicites déclarés."
  - id: blasphemous:obs-religion-centrale-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/religion-centrale
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Place le dogme pénitentiel inspiré du catholicisme baroque espagnol, la flagellation, le Miracle et l'Inquisition au cœur de son univers et de son récit."
    evidence:
      - source_url: https://store.steampowered.com/app/774361/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/774361/
        quote: "Vérification thématique [religion-centrale -> observed] sur blasphemous (Blasphemous) : Place le dogme pénitentiel inspiré du catholicisme baroque espagnol, la flagellation, le Miracle et l'Inquisition au cœur de son univers et de son récit."
---

# Blasphemous

Metroidvania gothique et impitoyable inspiré du folklore andalou.
