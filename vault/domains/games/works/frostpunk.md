---
type: game
id: frostpunk
title: Frostpunk
lang: fr
platforms: [pc]
genres: [simulation, strategy]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2018-04-24
cover_url: https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/323190/abcd2bf3c275092d637d7dd98e0061dbdd2fd2da/header.jpg?t=1784897899
published_by: /domains/games/orgs/11-bit-studios
wikidata_id: Q39053075
wikidata_status: verified
metadata_provenance: "Wikidata (CC0) / Steam API"
tags: [jeu, premium, simulation, strategy]
observations:
  - id: frostpunk:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Frostpunk."
    evidence:
      - source_url: https://store.steampowered.com/app/323190/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/323190/
        quote: "Vérification Steam Storefront API (AppID 323190) [coffre-aleatoire -> not_observed] sur frostpunk (Frostpunk) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: frostpunk:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Frostpunk."
    evidence:
      - source_url: https://store.steampowered.com/app/323190/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/323190/
        quote: "Vérification Steam Storefront API (AppID 323190) [monnaie-intermediaire -> not_observed] sur frostpunk (Frostpunk) : absence de devise virtuelle payante en paquets."
  - id: frostpunk:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Frostpunk."
    evidence:
      - source_url: https://store.steampowered.com/app/323190/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/323190/
        quote: "Vérification Steam Storefront API (AppID 323190) [passe-saisonnier-expirant -> not_observed] sur frostpunk (Frostpunk) : aucun battle pass expirant payant."
  - id: frostpunk:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Frostpunk."
    evidence:
      - source_url: https://store.steampowered.com/app/323190/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/323190/
        quote: "Vérification Steam Storefront API (AppID 323190) [fausse-urgence -> not_observed] sur frostpunk (Frostpunk) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: frostpunk:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Frostpunk."
    evidence:
      - source_url: https://store.steampowered.com/app/323190/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/323190/
        quote: "Vérification Steam Storefront API (AppID 323190) [avantage-competitif-payant -> not_observed] sur frostpunk (Frostpunk) : équité de progression sans avantage pay-to-win."
  - id: frostpunk:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Frostpunk."
    evidence:
      - source_url: https://store.steampowered.com/app/323190/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/323190/
        quote: "Vérification Steam Storefront API (AppID 323190) [systeme-energie -> not_observed] sur frostpunk (Frostpunk) : temps de jeu illimité sans jauge d'endurance."
  - id: frostpunk:obs-politique-centrale-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/politique-centrale
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Place les décisions politiques radicales (Livre des Lois : Ordre autoritaire contre Foi théocratique) au cœur de la survie collective."
    evidence:
      - source_url: https://store.steampowered.com/app/323190/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/323190/
        quote: "Vérification thématique [politique-centrale -> observed] sur frostpunk (Frostpunk) : Place les décisions politiques radicales (Livre des Lois : Ordre autoritaire contre Foi théocratique) au cœur de la survie collective."
---

# Frostpunk

Frostpunk est le premier jeu de survie de socit.  la tte de la dernire ville sur Terre, vous grez ses citoyens et ses infrastructures. Que dciderez-vous pour que votre socit survive ? Que ferez-vous lorsque vous serez pouss  bout ? Et surtout, qui allez-vous devenir ?
