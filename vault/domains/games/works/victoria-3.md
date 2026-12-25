---
type: game
id: victoria-3
title: "Victoria 3"
lang: fr
platforms: [pc]
genres: [strategy, simulation]
game_modes: [single-player, multiplayer]
monetization_model: premium
coverage_status: audited
first_release: 2022-10-25
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/529340/header.jpg
published_by: /domains/games/orgs/paradox-interactive
wikidata_id: Q106935293
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium, strategy, simulation]
observations:
  - id: victoria-3:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Victoria 3."
    evidence:
      - source_url: https://store.steampowered.com/app/529340/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/529340/
        quote: "Vérification Steam Storefront API (AppID 529340) [coffre-aleatoire -> not_observed] sur victoria-3 (Victoria 3) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: victoria-3:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Victoria 3."
    evidence:
      - source_url: https://store.steampowered.com/app/529340/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/529340/
        quote: "Vérification Steam Storefront API (AppID 529340) [monnaie-intermediaire -> not_observed] sur victoria-3 (Victoria 3) : absence de devise virtuelle payante en paquets."
  - id: victoria-3:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Victoria 3."
    evidence:
      - source_url: https://store.steampowered.com/app/529340/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/529340/
        quote: "Vérification Steam Storefront API (AppID 529340) [passe-saisonnier-expirant -> not_observed] sur victoria-3 (Victoria 3) : aucun battle pass expirant payant."
  - id: victoria-3:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Victoria 3."
    evidence:
      - source_url: https://store.steampowered.com/app/529340/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/529340/
        quote: "Vérification Steam Storefront API (AppID 529340) [fausse-urgence -> not_observed] sur victoria-3 (Victoria 3) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: victoria-3:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Victoria 3."
    evidence:
      - source_url: https://store.steampowered.com/app/529340/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/529340/
        quote: "Vérification Steam Storefront API (AppID 529340) [avantage-competitif-payant -> not_observed] sur victoria-3 (Victoria 3) : équité de progression sans avantage pay-to-win."
  - id: victoria-3:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Victoria 3."
    evidence:
      - source_url: https://store.steampowered.com/app/529340/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/529340/
        quote: "Vérification Steam Storefront API (AppID 529340) [systeme-energie -> not_observed] sur victoria-3 (Victoria 3) : temps de jeu illimité sans jauge d'endurance."
  - id: victoria-3:obs-politique-centrale-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/politique-centrale
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Place les groupes d'intérêt politiques, les idéologies, les lois constitutionnelles et la lutte des classes au centre de toutes ses mécaniques."
    evidence:
      - source_url: https://store.steampowered.com/app/529340/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/529340/
        quote: "Vérification thématique [politique-centrale -> observed] sur victoria-3 (Victoria 3) : Place les groupes d'intérêt politiques, les idéologies, les lois constitutionnelles et la lutte des classes au centre de toutes ses mécaniques."
---

# Victoria 3

Simulation sociétale et économique de l'ère industrielle de 1836 à 1936.
