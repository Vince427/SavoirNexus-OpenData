---
type: game
id: borderlands-3
title: "Borderlands 3"
lang: fr
platforms: [pc, playstation, xbox]
genres: [shooter, rpg, action]
game_modes: [single-player, multiplayer, co-op]
monetization_model: premium
coverage_status: audited
first_release: 2020-03-13
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/397540/header.jpg
published_by: /domains/games/orgs/2k
wikidata_id: Q62565147
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium, shooter, rpg, action]
observations:
  - id: borderlands-3:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Borderlands 3."
    evidence:
      - source_url: https://store.steampowered.com/app/397540/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/397540/
        quote: "Vérification Steam Storefront API (AppID 397540) [coffre-aleatoire -> not_observed] sur borderlands-3 (Borderlands 3) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: borderlands-3:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Borderlands 3."
    evidence:
      - source_url: https://store.steampowered.com/app/397540/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/397540/
        quote: "Vérification Steam Storefront API (AppID 397540) [monnaie-intermediaire -> not_observed] sur borderlands-3 (Borderlands 3) : absence de devise virtuelle payante en paquets."
  - id: borderlands-3:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Borderlands 3."
    evidence:
      - source_url: https://store.steampowered.com/app/397540/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/397540/
        quote: "Vérification Steam Storefront API (AppID 397540) [passe-saisonnier-expirant -> not_observed] sur borderlands-3 (Borderlands 3) : aucun battle pass expirant payant."
  - id: borderlands-3:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Borderlands 3."
    evidence:
      - source_url: https://store.steampowered.com/app/397540/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/397540/
        quote: "Vérification Steam Storefront API (AppID 397540) [fausse-urgence -> not_observed] sur borderlands-3 (Borderlands 3) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: borderlands-3:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Borderlands 3."
    evidence:
      - source_url: https://store.steampowered.com/app/397540/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/397540/
        quote: "Vérification Steam Storefront API (AppID 397540) [avantage-competitif-payant -> not_observed] sur borderlands-3 (Borderlands 3) : équité de progression sans avantage pay-to-win."
  - id: borderlands-3:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Borderlands 3."
    evidence:
      - source_url: https://store.steampowered.com/app/397540/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/397540/
        quote: "Vérification Steam Storefront API (AppID 397540) [systeme-energie -> not_observed] sur borderlands-3 (Borderlands 3) : temps de jeu illimité sans jauge d'endurance."
  - id: borderlands-3:obs-violence-graphique-01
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
      - source_url: https://store.steampowered.com/app/397540/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/397540/
        quote: "Vérification Steam content_descriptors [id=2 Frequent Violence or Gore] sur borderlands-3 (Borderlands 3) : violence graphique et gore explicites déclarés."
---

# Borderlands 3

Aventure de tir et de butin galactique aux milliards d'armes extravagantes.
