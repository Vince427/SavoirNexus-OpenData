---
type: game
id: planet-zoo
title: "Planet Zoo"
lang: fr
platforms: [pc, playstation, xbox]
genres: [simulation, strategy]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2019-11-05
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/703080/header.jpg
published_by: /domains/games/orgs/frontier-developments
wikidata_id: Q63346419
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium, simulation, strategy]
observations:
  - id: planet-zoo:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Planet Zoo."
    evidence:
      - source_url: https://store.steampowered.com/app/703080/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/703080/
        quote: "Vérification Steam Storefront API (AppID 703080) [coffre-aleatoire -> not_observed] sur planet-zoo (Planet Zoo) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: planet-zoo:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Planet Zoo."
    evidence:
      - source_url: https://store.steampowered.com/app/703080/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/703080/
        quote: "Vérification Steam Storefront API (AppID 703080) [monnaie-intermediaire -> not_observed] sur planet-zoo (Planet Zoo) : absence de devise virtuelle payante en paquets."
  - id: planet-zoo:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Planet Zoo."
    evidence:
      - source_url: https://store.steampowered.com/app/703080/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/703080/
        quote: "Vérification Steam Storefront API (AppID 703080) [passe-saisonnier-expirant -> not_observed] sur planet-zoo (Planet Zoo) : aucun battle pass expirant payant."
  - id: planet-zoo:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Planet Zoo."
    evidence:
      - source_url: https://store.steampowered.com/app/703080/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/703080/
        quote: "Vérification Steam Storefront API (AppID 703080) [fausse-urgence -> not_observed] sur planet-zoo (Planet Zoo) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: planet-zoo:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Planet Zoo."
    evidence:
      - source_url: https://store.steampowered.com/app/703080/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/703080/
        quote: "Vérification Steam Storefront API (AppID 703080) [avantage-competitif-payant -> not_observed] sur planet-zoo (Planet Zoo) : équité de progression sans avantage pay-to-win."
  - id: planet-zoo:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Planet Zoo."
    evidence:
      - source_url: https://store.steampowered.com/app/703080/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/703080/
        quote: "Vérification Steam Storefront API (AppID 703080) [systeme-energie -> not_observed] sur planet-zoo (Planet Zoo) : temps de jeu illimité sans jauge d'endurance."
  - id: planet-zoo:obs-anti-triche-noyau-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/anti-triche-noyau
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Intègre sur PC le DRM intrusif Denuvo Anti-Tamper (Denuvo Anti-tamper), exigeant une validation en ligne périodique et contrôlant l'environnement matériel."
    evidence:
      - source_url: https://store.steampowered.com/app/703080/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/703080/
        quote: "Vérification technique [anti-triche-noyau -> observed] sur planet-zoo (Planet Zoo) : présence attestée de Denuvo Anti-Tamper sur la version PC."
---

# Planet Zoo

Simulateur de zoo complet mettant l'accent sur le bien-être animal et la conservation.
