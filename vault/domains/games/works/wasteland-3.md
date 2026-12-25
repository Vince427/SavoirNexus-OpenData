---
type: game
id: wasteland-3
title: "Wasteland 3"
lang: fr
platforms: [pc, playstation, xbox]
genres: [rpg, strategy]
game_modes: [single-player, co-op]
monetization_model: premium
coverage_status: audited
first_release: 2020-08-28
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/719040/header.jpg
published_by: /domains/games/orgs/inxile-entertainment
wikidata_id: Q27964645
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium, rpg, strategy]
observations:
  - id: wasteland-3:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Wasteland 3."
    evidence:
      - source_url: https://store.steampowered.com/app/719040/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/719040/
        quote: "Vérification Steam Storefront API (AppID 719040) [coffre-aleatoire -> not_observed] sur wasteland-3 (Wasteland 3) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: wasteland-3:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Wasteland 3."
    evidence:
      - source_url: https://store.steampowered.com/app/719040/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/719040/
        quote: "Vérification Steam Storefront API (AppID 719040) [monnaie-intermediaire -> not_observed] sur wasteland-3 (Wasteland 3) : absence de devise virtuelle payante en paquets."
  - id: wasteland-3:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Wasteland 3."
    evidence:
      - source_url: https://store.steampowered.com/app/719040/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/719040/
        quote: "Vérification Steam Storefront API (AppID 719040) [passe-saisonnier-expirant -> not_observed] sur wasteland-3 (Wasteland 3) : aucun battle pass expirant payant."
  - id: wasteland-3:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Wasteland 3."
    evidence:
      - source_url: https://store.steampowered.com/app/719040/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/719040/
        quote: "Vérification Steam Storefront API (AppID 719040) [fausse-urgence -> not_observed] sur wasteland-3 (Wasteland 3) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: wasteland-3:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Wasteland 3."
    evidence:
      - source_url: https://store.steampowered.com/app/719040/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/719040/
        quote: "Vérification Steam Storefront API (AppID 719040) [avantage-competitif-payant -> not_observed] sur wasteland-3 (Wasteland 3) : équité de progression sans avantage pay-to-win."
  - id: wasteland-3:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Wasteland 3."
    evidence:
      - source_url: https://store.steampowered.com/app/719040/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/719040/
        quote: "Vérification Steam Storefront API (AppID 719040) [systeme-energie -> not_observed] sur wasteland-3 (Wasteland 3) : temps de jeu illimité sans jauge d'endurance."
  - id: wasteland-3:obs-violence-graphique-01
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
      - source_url: https://store.steampowered.com/app/719040/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/719040/
        quote: "Vérification Steam content_descriptors [id=2 Frequent Violence or Gore] sur wasteland-3 (Wasteland 3) : violence graphique et gore explicites déclarés."
---

# Wasteland 3

RPG post-apocalyptique tactique et mordant dans les neiges nucléaires du Colorado conçu par inXile.
