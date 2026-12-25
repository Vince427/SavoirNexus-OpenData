---
type: game
id: tyranny
title: "Tyranny"
lang: fr
platforms: [pc]
genres: [rpg]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2016-11-10
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/362960/header.jpg
published_by: /domains/games/orgs/paradox-interactive
wikidata_id: Q23759901
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium, rpg]
observations:
  - id: tyranny:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Tyranny."
    evidence:
      - source_url: https://store.steampowered.com/app/362960/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/362960/
        quote: "Vérification Steam Storefront API (AppID 362960) [coffre-aleatoire -> not_observed] sur tyranny (Tyranny) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: tyranny:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Tyranny."
    evidence:
      - source_url: https://store.steampowered.com/app/362960/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/362960/
        quote: "Vérification Steam Storefront API (AppID 362960) [monnaie-intermediaire -> not_observed] sur tyranny (Tyranny) : absence de devise virtuelle payante en paquets."
  - id: tyranny:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Tyranny."
    evidence:
      - source_url: https://store.steampowered.com/app/362960/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/362960/
        quote: "Vérification Steam Storefront API (AppID 362960) [passe-saisonnier-expirant -> not_observed] sur tyranny (Tyranny) : aucun battle pass expirant payant."
  - id: tyranny:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Tyranny."
    evidence:
      - source_url: https://store.steampowered.com/app/362960/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/362960/
        quote: "Vérification Steam Storefront API (AppID 362960) [fausse-urgence -> not_observed] sur tyranny (Tyranny) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: tyranny:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Tyranny."
    evidence:
      - source_url: https://store.steampowered.com/app/362960/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/362960/
        quote: "Vérification Steam Storefront API (AppID 362960) [avantage-competitif-payant -> not_observed] sur tyranny (Tyranny) : équité de progression sans avantage pay-to-win."
  - id: tyranny:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Tyranny."
    evidence:
      - source_url: https://store.steampowered.com/app/362960/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/362960/
        quote: "Vérification Steam Storefront API (AppID 362960) [systeme-energie -> not_observed] sur tyranny (Tyranny) : temps de jeu illimité sans jauge d'endurance."
  - id: tyranny:obs-politique-centrale-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/politique-centrale
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Place le joueur comme magistrat (Scelleur de destin) appliquant la loi politique d'un empire totalitaire sur des provinces conquises."
    evidence:
      - source_url: https://store.steampowered.com/app/362960/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/362960/
        quote: "Vérification thématique [politique-centrale -> observed] sur tyranny (Tyranny) : Place le joueur comme magistrat (Scelleur de destin) appliquant la loi politique d'un empire totalitaire sur des provinces conquises."
---

# Tyranny

RPG sombre et original où le mal a déjà triomphé et où le joueur incarne un officier juridique du tyran Kyros.
