---
type: game
id: ready-or-not
title: Ready or Not
lang: fr
platforms: [pc]
genres: [action, adventure]
game_modes: [single-player, multiplayer, co-op]
monetization_model: premium
coverage_status: audited
first_release: 2023-12-13
cover_url: https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1144200/2b44644b033a996a9efb95051bb01809215d0d23/header.jpg?t=1789019569
published_by: /domains/games/orgs/void-interactive
wikidata_id: Q108782352
wikidata_status: verified
metadata_provenance: "Wikidata (CC0) / Steam API"
tags: [jeu, premium, action, adventure]
observations:
  - id: ready-or-not:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Ready or Not."
    evidence:
      - source_url: https://store.steampowered.com/app/1144200/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1144200/
        quote: "Vérification Steam Storefront API (AppID 1144200) [coffre-aleatoire -> not_observed] sur ready-or-not (Ready or Not) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: ready-or-not:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Ready or Not."
    evidence:
      - source_url: https://store.steampowered.com/app/1144200/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1144200/
        quote: "Vérification Steam Storefront API (AppID 1144200) [monnaie-intermediaire -> not_observed] sur ready-or-not (Ready or Not) : absence de devise virtuelle payante en paquets."
  - id: ready-or-not:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Ready or Not."
    evidence:
      - source_url: https://store.steampowered.com/app/1144200/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1144200/
        quote: "Vérification Steam Storefront API (AppID 1144200) [passe-saisonnier-expirant -> not_observed] sur ready-or-not (Ready or Not) : aucun battle pass expirant payant."
  - id: ready-or-not:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Ready or Not."
    evidence:
      - source_url: https://store.steampowered.com/app/1144200/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1144200/
        quote: "Vérification Steam Storefront API (AppID 1144200) [fausse-urgence -> not_observed] sur ready-or-not (Ready or Not) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: ready-or-not:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Ready or Not."
    evidence:
      - source_url: https://store.steampowered.com/app/1144200/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1144200/
        quote: "Vérification Steam Storefront API (AppID 1144200) [avantage-competitif-payant -> not_observed] sur ready-or-not (Ready or Not) : équité de progression sans avantage pay-to-win."
  - id: ready-or-not:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Ready or Not."
    evidence:
      - source_url: https://store.steampowered.com/app/1144200/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1144200/
        quote: "Vérification Steam Storefront API (AppID 1144200) [systeme-energie -> not_observed] sur ready-or-not (Ready or Not) : temps de jeu illimité sans jauge d'endurance."
  - id: ready-or-not:obs-violence-graphique-01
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
      - source_url: https://store.steampowered.com/app/1144200/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1144200/
        quote: "Vérification Steam content_descriptors [id=2 Frequent Violence or Gore] sur ready-or-not (Ready or Not) : violence graphique et gore explicites déclarés."
---

# Ready or Not

Los Sueos : la police fait face  une flambe de violence et de crime  travers toute la mtropole. Les units SWAT ont t envoyes pour dsamorcer de nombreuses situations  risque : prises dotage, alertes  la bombe, forcens retranchs... Civils : restez chez vous.
