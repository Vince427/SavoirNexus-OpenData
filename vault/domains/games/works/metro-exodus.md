---
type: game
id: metro-exodus
title: "Metro Exodus"
lang: fr
platforms: [pc, playstation, xbox]
genres: [shooter, action, survival]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2019-02-15
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/412020/header.jpg
published_by: /domains/games/orgs/deep-silver
wikidata_id: Q30238508
developer: "4A Games"
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium, shooter, action, survival]
observations:
  - id: metro-exodus:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Metro Exodus."
    evidence:
      - source_url: https://store.steampowered.com/app/412020/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/412020/
        quote: "Vérification Steam Storefront API (AppID 412020) [coffre-aleatoire -> not_observed] sur metro-exodus (Metro Exodus) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: metro-exodus:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Metro Exodus."
    evidence:
      - source_url: https://store.steampowered.com/app/412020/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/412020/
        quote: "Vérification Steam Storefront API (AppID 412020) [monnaie-intermediaire -> not_observed] sur metro-exodus (Metro Exodus) : absence de devise virtuelle payante en paquets."
  - id: metro-exodus:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Metro Exodus."
    evidence:
      - source_url: https://store.steampowered.com/app/412020/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/412020/
        quote: "Vérification Steam Storefront API (AppID 412020) [passe-saisonnier-expirant -> not_observed] sur metro-exodus (Metro Exodus) : aucun battle pass expirant payant."
  - id: metro-exodus:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Metro Exodus."
    evidence:
      - source_url: https://store.steampowered.com/app/412020/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/412020/
        quote: "Vérification Steam Storefront API (AppID 412020) [fausse-urgence -> not_observed] sur metro-exodus (Metro Exodus) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: metro-exodus:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Metro Exodus."
    evidence:
      - source_url: https://store.steampowered.com/app/412020/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/412020/
        quote: "Vérification Steam Storefront API (AppID 412020) [avantage-competitif-payant -> not_observed] sur metro-exodus (Metro Exodus) : équité de progression sans avantage pay-to-win."
  - id: metro-exodus:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Metro Exodus."
    evidence:
      - source_url: https://store.steampowered.com/app/412020/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/412020/
        quote: "Vérification Steam Storefront API (AppID 412020) [systeme-energie -> not_observed] sur metro-exodus (Metro Exodus) : temps de jeu illimité sans jauge d'endurance."
  - id: metro-exodus:obs-violence-graphique-01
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
      - source_url: https://store.steampowered.com/app/412020/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/412020/
        quote: "Vérification Steam content_descriptors [id=2 Frequent Violence or Gore] sur metro-exodus (Metro Exodus) : violence graphique et gore explicites déclarés."
---

# Metro Exodus

Épopée ferroviaire à bord de l'Aurora à travers les vastes terres sauvages de la Russie post-nucléaire.
