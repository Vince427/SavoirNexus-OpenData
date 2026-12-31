---
type: game
id: half-life-alyx
title: "Half-Life: Alyx"
lang: fr
platforms: [pc]
genres: [action]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2020-03-23
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/546560/header.jpg
published_by: /domains/games/orgs/valve
wikidata_id: Q75841022
wikidata_status: verified
metadata_provenance: "Wikidata (CC0) / Steam API"
tags: [jeu, premium, action]
observations:
  - id: half-life-alyx:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Half-Life: Alyx."
    evidence:
      - source_url: https://store.steampowered.com/app/546560/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/546560/
        quote: "Vérification Steam Storefront API (AppID 546560) [coffre-aleatoire -> not_observed] sur half-life-alyx (Half-Life: Alyx) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: half-life-alyx:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Half-Life: Alyx."
    evidence:
      - source_url: https://store.steampowered.com/app/546560/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/546560/
        quote: "Vérification Steam Storefront API (AppID 546560) [monnaie-intermediaire -> not_observed] sur half-life-alyx (Half-Life: Alyx) : absence de devise virtuelle payante en paquets."
  - id: half-life-alyx:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Half-Life: Alyx."
    evidence:
      - source_url: https://store.steampowered.com/app/546560/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/546560/
        quote: "Vérification Steam Storefront API (AppID 546560) [passe-saisonnier-expirant -> not_observed] sur half-life-alyx (Half-Life: Alyx) : aucun battle pass expirant payant."
  - id: half-life-alyx:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Half-Life: Alyx."
    evidence:
      - source_url: https://store.steampowered.com/app/546560/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/546560/
        quote: "Vérification Steam Storefront API (AppID 546560) [fausse-urgence -> not_observed] sur half-life-alyx (Half-Life: Alyx) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: half-life-alyx:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Half-Life: Alyx."
    evidence:
      - source_url: https://store.steampowered.com/app/546560/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/546560/
        quote: "Vérification Steam Storefront API (AppID 546560) [avantage-competitif-payant -> not_observed] sur half-life-alyx (Half-Life: Alyx) : équité de progression sans avantage pay-to-win."
  - id: half-life-alyx:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Half-Life: Alyx."
    evidence:
      - source_url: https://store.steampowered.com/app/546560/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/546560/
        quote: "Vérification Steam Storefront API (AppID 546560) [systeme-energie -> not_observed] sur half-life-alyx (Half-Life: Alyx) : temps de jeu illimité sans jauge d'endurance."
  - id: half-life-alyx:obs-violence-graphique-01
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
      - source_url: https://store.steampowered.com/app/546560/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/546560/
        quote: "Vérification Steam content_descriptors [id=2 Frequent Violence or Gore] sur half-life-alyx (Half-Life: Alyx) : violence graphique et gore explicites déclarés."
---

# Half-Life: Alyx

Fiche de référence pour Half-Life: Alyx dans le catalogue SavoirNexus.

