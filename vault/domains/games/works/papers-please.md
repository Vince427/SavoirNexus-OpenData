---
type: game
id: papers-please
title: "Papers, Please"
lang: fr
platforms: [pc, ios, android]
genres: [simulation, puzzle]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2013-08-08
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/239030/header.jpg
published_by: /domains/games/orgs/3909
wikidata_id: Q14565978
developer: "Lucas Pope"
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium, simulation, puzzle]
observations:
  - id: papers-please:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Papers, Please."
    evidence:
      - source_url: https://store.steampowered.com/app/239030/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/239030/
        quote: "Vérification Steam Storefront API (AppID 239030) [coffre-aleatoire -> not_observed] sur papers-please (Papers, Please) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: papers-please:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Papers, Please."
    evidence:
      - source_url: https://store.steampowered.com/app/239030/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/239030/
        quote: "Vérification Steam Storefront API (AppID 239030) [monnaie-intermediaire -> not_observed] sur papers-please (Papers, Please) : absence de devise virtuelle payante en paquets."
  - id: papers-please:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Papers, Please."
    evidence:
      - source_url: https://store.steampowered.com/app/239030/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/239030/
        quote: "Vérification Steam Storefront API (AppID 239030) [passe-saisonnier-expirant -> not_observed] sur papers-please (Papers, Please) : aucun battle pass expirant payant."
  - id: papers-please:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Papers, Please."
    evidence:
      - source_url: https://store.steampowered.com/app/239030/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/239030/
        quote: "Vérification Steam Storefront API (AppID 239030) [fausse-urgence -> not_observed] sur papers-please (Papers, Please) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: papers-please:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Papers, Please."
    evidence:
      - source_url: https://store.steampowered.com/app/239030/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/239030/
        quote: "Vérification Steam Storefront API (AppID 239030) [avantage-competitif-payant -> not_observed] sur papers-please (Papers, Please) : équité de progression sans avantage pay-to-win."
  - id: papers-please:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Papers, Please."
    evidence:
      - source_url: https://store.steampowered.com/app/239030/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/239030/
        quote: "Vérification Steam Storefront API (AppID 239030) [systeme-energie -> not_observed] sur papers-please (Papers, Please) : temps de jeu illimité sans jauge d'endurance."
  - id: papers-please:obs-discrimination-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/discrimination
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Place le joueur au cœur d'une bureaucratie frontalière xénophobe pratiquant le profilage ethnique et la persécution politique."
    evidence:
      - source_url: https://store.steampowered.com/app/239030/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/239030/
        quote: "Vérification thématique [discrimination -> observed] sur papers-please (Papers, Please) : Place le joueur au cœur d'une bureaucratie frontalière xénophobe pratiquant le profilage ethnique et la persécution politique."
  - id: papers-please:obs-politique-centrale-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/politique-centrale
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Simule la bureaucratie frontalière d'un régime totalitaire (Arstotzka) et confronte le joueur à la résistance politique clandestine."
    evidence:
      - source_url: https://store.steampowered.com/app/239030/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/239030/
        quote: "Vérification thématique [politique-centrale -> observed] sur papers-please (Papers, Please) : Simule la bureaucratie frontalière d'un régime totalitaire (Arstotzka) et confronte le joueur à la résistance politique clandestine."
---



# Papers, Please

Dystopie documentaire et thriller moral à la frontière de l'Arstotzka.
