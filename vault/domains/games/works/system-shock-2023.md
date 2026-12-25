---
type: game
id: system-shock-2023
title: "System Shock"
lang: fr
platforms: [pc, playstation, xbox]
genres: [shooter, action, rpg]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2023-05-30
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/482400/header.jpg
published_by: /domains/games/orgs/prime-matter
wikidata_id: Q28408018
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium, shooter, action, rpg]
observations:
  - id: system-shock-2023:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans System Shock."
    evidence:
      - source_url: https://store.steampowered.com/app/482400/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/482400/
        quote: "Vérification Steam Storefront API (AppID 482400) [coffre-aleatoire -> not_observed] sur system-shock-2023 (System Shock) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: system-shock-2023:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans System Shock."
    evidence:
      - source_url: https://store.steampowered.com/app/482400/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/482400/
        quote: "Vérification Steam Storefront API (AppID 482400) [monnaie-intermediaire -> not_observed] sur system-shock-2023 (System Shock) : absence de devise virtuelle payante en paquets."
  - id: system-shock-2023:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans System Shock."
    evidence:
      - source_url: https://store.steampowered.com/app/482400/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/482400/
        quote: "Vérification Steam Storefront API (AppID 482400) [passe-saisonnier-expirant -> not_observed] sur system-shock-2023 (System Shock) : aucun battle pass expirant payant."
  - id: system-shock-2023:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans System Shock."
    evidence:
      - source_url: https://store.steampowered.com/app/482400/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/482400/
        quote: "Vérification Steam Storefront API (AppID 482400) [fausse-urgence -> not_observed] sur system-shock-2023 (System Shock) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: system-shock-2023:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans System Shock."
    evidence:
      - source_url: https://store.steampowered.com/app/482400/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/482400/
        quote: "Vérification Steam Storefront API (AppID 482400) [avantage-competitif-payant -> not_observed] sur system-shock-2023 (System Shock) : équité de progression sans avantage pay-to-win."
  - id: system-shock-2023:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans System Shock."
    evidence:
      - source_url: https://store.steampowered.com/app/482400/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/482400/
        quote: "Vérification Steam Storefront API (AppID 482400) [systeme-energie -> not_observed] sur system-shock-2023 (System Shock) : temps de jeu illimité sans jauge d'endurance."
  - id: system-shock-2023:obs-violence-graphique-01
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
      - source_url: https://store.steampowered.com/app/482400/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/482400/
        quote: "Vérification Steam content_descriptors [id=2 Frequent Violence or Gore] sur system-shock-2023 (System Shock) : violence graphique et gore explicites déclarés."
  - id: system-shock-2023:obs-horreur-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/horreur
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Repose sur un climat de terreur soutenu, d'épouvante ou d'horreur psychologique intense destiné à provoquer l'effroi chez le joueur."
    evidence:
      - source_url: https://store.steampowered.com/app/482400/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/482400/
        quote: "Vérification thématique [horreur -> observed] sur system-shock-2023 (System Shock) : œuvre d'horreur / survival horror ou d'horreur psychologique attestée."
---

# System Shock

Remake fidèle et somptueux de l'immersive sim de 1994 face à l'intelligence artificielle psychopathe SHODAN.
