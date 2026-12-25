---
type: game
id: final-fantasy-xvi
wikidata_id: Q99397792
developer: "Square Enix"
title: "Final Fantasy XVI"
lang: fr
platforms: [playstation, pc]
genres: [rpg, action]
game_modes: [single-player]
monetization_model: premium
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2515020/header.jpg
coverage_status: audited
first_release: 2023-06-22
published_by: /domains/games/orgs/square-enix
aliases:
  - "FF16"
  - "FFXVI"
tags: [jeu, premium, rpg, action]
observations:
  - id: final-fantasy-xvi:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Final Fantasy XVI."
    evidence:
      - source_url: https://store.steampowered.com/app/2515020/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2515020/
        quote: "Vérification Steam Storefront API (AppID 2515020) [coffre-aleatoire -> not_observed] sur final-fantasy-xvi (Final Fantasy XVI) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: final-fantasy-xvi:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Final Fantasy XVI."
    evidence:
      - source_url: https://store.steampowered.com/app/2515020/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2515020/
        quote: "Vérification Steam Storefront API (AppID 2515020) [monnaie-intermediaire -> not_observed] sur final-fantasy-xvi (Final Fantasy XVI) : absence de devise virtuelle payante en paquets."
  - id: final-fantasy-xvi:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Final Fantasy XVI."
    evidence:
      - source_url: https://store.steampowered.com/app/2515020/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2515020/
        quote: "Vérification Steam Storefront API (AppID 2515020) [passe-saisonnier-expirant -> not_observed] sur final-fantasy-xvi (Final Fantasy XVI) : aucun battle pass expirant payant."
  - id: final-fantasy-xvi:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Final Fantasy XVI."
    evidence:
      - source_url: https://store.steampowered.com/app/2515020/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2515020/
        quote: "Vérification Steam Storefront API (AppID 2515020) [fausse-urgence -> not_observed] sur final-fantasy-xvi (Final Fantasy XVI) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: final-fantasy-xvi:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Final Fantasy XVI."
    evidence:
      - source_url: https://store.steampowered.com/app/2515020/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2515020/
        quote: "Vérification Steam Storefront API (AppID 2515020) [avantage-competitif-payant -> not_observed] sur final-fantasy-xvi (Final Fantasy XVI) : équité de progression sans avantage pay-to-win."
  - id: final-fantasy-xvi:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Final Fantasy XVI."
    evidence:
      - source_url: https://store.steampowered.com/app/2515020/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2515020/
        quote: "Vérification Steam Storefront API (AppID 2515020) [systeme-energie -> not_observed] sur final-fantasy-xvi (Final Fantasy XVI) : temps de jeu illimité sans jauge d'endurance."
  - id: final-fantasy-xvi:obs-violence-graphique-01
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
      - source_url: https://store.steampowered.com/app/2515020/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2515020/
        quote: "Vérification Steam content_descriptors [id=2 Frequent Violence or Gore] sur final-fantasy-xvi (Final Fantasy XVI) : violence graphique et gore explicites déclarés."
  - id: final-fantasy-xvi:obs-discrimination-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/discrimination
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Place l'esclavage institutionnel, le marquage facial et la déshumanisation systémique des Pourvus (Bearers) au cœur du récit."
    evidence:
      - source_url: https://store.steampowered.com/app/2515020/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2515020/
        quote: "Vérification thématique [discrimination -> observed] sur final-fantasy-xvi (Final Fantasy XVI) : Place l'esclavage institutionnel, le marquage facial et la déshumanisation systémique des Pourvus (Bearers) au cœur du récit."
---

# Final Fantasy XVI

Action-RPG sombre et viscéral au cœur des guerres de Valisthéa et des combats démesurés entre Primordiaux.
