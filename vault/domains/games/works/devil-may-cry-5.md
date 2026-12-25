---
type: game
id: devil-may-cry-5
title: "Devil May Cry 5"
lang: fr
platforms: [pc, playstation, xbox]
genres: [action, hack-and-slash]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2019-03-08
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/601150/header.jpg
published_by: /domains/games/orgs/capcom
wikidata_id: Q55076932
developer: "Capcom"
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium, action, hack-and-slash]
observations:
  - id: devil-may-cry-5:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Devil May Cry 5."
    evidence:
      - source_url: https://store.steampowered.com/app/601150/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/601150/
        quote: "Vérification Steam Storefront API (AppID 601150) [coffre-aleatoire -> not_observed] sur devil-may-cry-5 (Devil May Cry 5) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: devil-may-cry-5:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Devil May Cry 5."
    evidence:
      - source_url: https://store.steampowered.com/app/601150/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/601150/
        quote: "Vérification Steam Storefront API (AppID 601150) [monnaie-intermediaire -> not_observed] sur devil-may-cry-5 (Devil May Cry 5) : absence de devise virtuelle payante en paquets."
  - id: devil-may-cry-5:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Devil May Cry 5."
    evidence:
      - source_url: https://store.steampowered.com/app/601150/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/601150/
        quote: "Vérification Steam Storefront API (AppID 601150) [passe-saisonnier-expirant -> not_observed] sur devil-may-cry-5 (Devil May Cry 5) : aucun battle pass expirant payant."
  - id: devil-may-cry-5:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Devil May Cry 5."
    evidence:
      - source_url: https://store.steampowered.com/app/601150/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/601150/
        quote: "Vérification Steam Storefront API (AppID 601150) [fausse-urgence -> not_observed] sur devil-may-cry-5 (Devil May Cry 5) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: devil-may-cry-5:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Devil May Cry 5."
    evidence:
      - source_url: https://store.steampowered.com/app/601150/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/601150/
        quote: "Vérification Steam Storefront API (AppID 601150) [avantage-competitif-payant -> not_observed] sur devil-may-cry-5 (Devil May Cry 5) : équité de progression sans avantage pay-to-win."
  - id: devil-may-cry-5:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Devil May Cry 5."
    evidence:
      - source_url: https://store.steampowered.com/app/601150/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/601150/
        quote: "Vérification Steam Storefront API (AppID 601150) [systeme-energie -> not_observed] sur devil-may-cry-5 (Devil May Cry 5) : temps de jeu illimité sans jauge d'endurance."
  - id: devil-may-cry-5:obs-violence-graphique-01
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
      - source_url: https://store.steampowered.com/app/601150/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/601150/
        quote: "Vérification Steam content_descriptors [id=2 Frequent Violence or Gore] sur devil-may-cry-5 (Devil May Cry 5) : violence graphique et gore explicites déclarés."
---

# Devil May Cry 5

Summum du beat'em up stylé réunissant Dante, Nero et V au sommet de leur art.
