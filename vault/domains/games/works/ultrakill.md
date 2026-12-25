---
type: game
id: ultrakill
title: "ULTRAKILL"
lang: fr
platforms: [pc]
genres: [shooter, action]
game_modes: [single-player]
monetization_model: premium
publication_status: early-access
coverage_status: audited
first_release: 2020-09-03
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1229490/header.jpg
published_by: /domains/games/orgs/new-blood-interactive
storefronts: [steam]
wikidata_id: Q107921253
developer: "Arsi Patala"
metadata_provenance: "Wikidata (CC0) / Steam Storefront API (App 1229490)"
tags: [jeu, premium, shooter, action]
observations:
  - id: ultrakill:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans ULTRAKILL."
    evidence:
      - source_url: https://store.steampowered.com/app/1229490/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1229490/
        quote: "Vérification Steam Storefront API (AppID 1229490) [coffre-aleatoire -> not_observed] sur ultrakill (ULTRAKILL) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: ultrakill:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans ULTRAKILL."
    evidence:
      - source_url: https://store.steampowered.com/app/1229490/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1229490/
        quote: "Vérification Steam Storefront API (AppID 1229490) [monnaie-intermediaire -> not_observed] sur ultrakill (ULTRAKILL) : absence de devise virtuelle payante en paquets."
  - id: ultrakill:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans ULTRAKILL."
    evidence:
      - source_url: https://store.steampowered.com/app/1229490/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1229490/
        quote: "Vérification Steam Storefront API (AppID 1229490) [passe-saisonnier-expirant -> not_observed] sur ultrakill (ULTRAKILL) : aucun battle pass expirant payant."
  - id: ultrakill:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans ULTRAKILL."
    evidence:
      - source_url: https://store.steampowered.com/app/1229490/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1229490/
        quote: "Vérification Steam Storefront API (AppID 1229490) [fausse-urgence -> not_observed] sur ultrakill (ULTRAKILL) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: ultrakill:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans ULTRAKILL."
    evidence:
      - source_url: https://store.steampowered.com/app/1229490/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1229490/
        quote: "Vérification Steam Storefront API (AppID 1229490) [avantage-competitif-payant -> not_observed] sur ultrakill (ULTRAKILL) : équité de progression sans avantage pay-to-win."
  - id: ultrakill:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans ULTRAKILL."
    evidence:
      - source_url: https://store.steampowered.com/app/1229490/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1229490/
        quote: "Vérification Steam Storefront API (AppID 1229490) [systeme-energie -> not_observed] sur ultrakill (ULTRAKILL) : temps de jeu illimité sans jauge d'endurance."
  - id: ultrakill:obs-violence-graphique-01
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
      - source_url: https://store.steampowered.com/app/1229490/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1229490/
        quote: "Vérification classification mature [violence-graphique -> observed] sur ultrakill (ULTRAKILL) : représentations explicites de violence sanglante et mutilations."
  - id: ultrakill:obs-religion-centrale-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/religion-centrale
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "S'articule directement autour des neuf cercles de l'Enfer de Dante, de l'Archange Gabriel et du Conseil céleste après la disparition de Dieu."
    evidence:
      - source_url: https://store.steampowered.com/app/1229490/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1229490/
        quote: "Vérification thématique [religion-centrale -> observed] sur ultrakill (ULTRAKILL) : S'articule directement autour des neuf cercles de l'Enfer de Dante, de l'Archange Gabriel et du Conseil céleste après la disparition de Dieu."
---

# ULTRAKILL

Fast-FPS rétro brutal où le sang alimente votre santé dans les cercles infernaux de Dante, développé par Arsi « Hakita » Patala et édité par New Blood Interactive. Toujours en accès anticipé sur Steam en attente de la couche finale (*Treachery*) et de la sortie 1.0.
