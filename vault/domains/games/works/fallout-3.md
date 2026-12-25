---
type: game
id: fallout-3
title: "Fallout 3"
lang: fr
platforms: [pc, playstation, xbox]
genres: [rpg, action, shooter]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2008-10-28
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/22370/header.jpg
published_by: /domains/games/orgs/bethesda
wikidata_id: Q221164
developer: "Bethesda Game Studios"
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium, rpg, action, shooter]
observations:
  - id: fallout-3:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Fallout 3."
    evidence:
      - source_url: https://store.steampowered.com/app/22370/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/22370/
        quote: "Vérification Steam Storefront API (AppID 22370) [coffre-aleatoire -> not_observed] sur fallout-3 (Fallout 3) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: fallout-3:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Fallout 3."
    evidence:
      - source_url: https://store.steampowered.com/app/22370/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/22370/
        quote: "Vérification Steam Storefront API (AppID 22370) [monnaie-intermediaire -> not_observed] sur fallout-3 (Fallout 3) : absence de devise virtuelle payante en paquets."
  - id: fallout-3:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Fallout 3."
    evidence:
      - source_url: https://store.steampowered.com/app/22370/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/22370/
        quote: "Vérification Steam Storefront API (AppID 22370) [passe-saisonnier-expirant -> not_observed] sur fallout-3 (Fallout 3) : aucun battle pass expirant payant."
  - id: fallout-3:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Fallout 3."
    evidence:
      - source_url: https://store.steampowered.com/app/22370/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/22370/
        quote: "Vérification Steam Storefront API (AppID 22370) [fausse-urgence -> not_observed] sur fallout-3 (Fallout 3) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: fallout-3:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Fallout 3."
    evidence:
      - source_url: https://store.steampowered.com/app/22370/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/22370/
        quote: "Vérification Steam Storefront API (AppID 22370) [avantage-competitif-payant -> not_observed] sur fallout-3 (Fallout 3) : équité de progression sans avantage pay-to-win."
  - id: fallout-3:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Fallout 3."
    evidence:
      - source_url: https://store.steampowered.com/app/22370/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/22370/
        quote: "Vérification Steam Storefront API (AppID 22370) [systeme-energie -> not_observed] sur fallout-3 (Fallout 3) : temps de jeu illimité sans jauge d'endurance."
  - id: fallout-3:obs-violence-graphique-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/violence-graphique
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Dépeint des scènes explicites de violence graphique, blessures réalistes ou mutilations (classification mature PEGI 18 / ESRB M Blood & Gore)."
    evidence:
      - source_url: https://store.steampowered.com/app/22370/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/22370/
        quote: "Vérification classification mature [violence-graphique -> observed] sur fallout-3 (Fallout 3) : représentations explicites de violence sanglante et mutilations."
---

# Fallout 3

Révolution en vue subjective de la saga post-apocalyptique dans les Terres désolées de la Capitale.
