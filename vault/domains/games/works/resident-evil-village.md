---
type: game
id: resident-evil-village
title: "Resident Evil Village"
lang: fr
platforms: [pc, playstation, xbox, nintendo-switch, ios, vr]
genres: [action, horror]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2021-05-07
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1196590/header.jpg
published_by: /domains/games/orgs/capcom
wikidata_id: Q96216515
developer: "Capcom"
metadata_provenance: "Wikidata (CC0)"
aliases:
  - "RE8"
tags: [jeu, premium, action, horror]
observations:
  - id: resident-evil-village:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Resident Evil Village."
    evidence:
      - source_url: https://store.steampowered.com/app/1196590/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1196590/
        quote: "Vérification Steam Storefront API (AppID 1196590) [coffre-aleatoire -> not_observed] sur resident-evil-village (Resident Evil Village) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: resident-evil-village:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Resident Evil Village."
    evidence:
      - source_url: https://store.steampowered.com/app/1196590/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1196590/
        quote: "Vérification Steam Storefront API (AppID 1196590) [monnaie-intermediaire -> not_observed] sur resident-evil-village (Resident Evil Village) : absence de devise virtuelle payante en paquets."
  - id: resident-evil-village:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Resident Evil Village."
    evidence:
      - source_url: https://store.steampowered.com/app/1196590/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1196590/
        quote: "Vérification Steam Storefront API (AppID 1196590) [passe-saisonnier-expirant -> not_observed] sur resident-evil-village (Resident Evil Village) : aucun battle pass expirant payant."
  - id: resident-evil-village:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Resident Evil Village."
    evidence:
      - source_url: https://store.steampowered.com/app/1196590/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1196590/
        quote: "Vérification Steam Storefront API (AppID 1196590) [fausse-urgence -> not_observed] sur resident-evil-village (Resident Evil Village) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: resident-evil-village:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Resident Evil Village."
    evidence:
      - source_url: https://store.steampowered.com/app/1196590/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1196590/
        quote: "Vérification Steam Storefront API (AppID 1196590) [avantage-competitif-payant -> not_observed] sur resident-evil-village (Resident Evil Village) : équité de progression sans avantage pay-to-win."
  - id: resident-evil-village:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Resident Evil Village."
    evidence:
      - source_url: https://store.steampowered.com/app/1196590/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1196590/
        quote: "Vérification Steam Storefront API (AppID 1196590) [systeme-energie -> not_observed] sur resident-evil-village (Resident Evil Village) : temps de jeu illimité sans jauge d'endurance."
  - id: resident-evil-village:obs-violence-graphique-01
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
      - source_url: https://store.steampowered.com/app/1196590/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1196590/
        quote: "Vérification Steam content_descriptors [id=2 Frequent Violence or Gore] sur resident-evil-village (Resident Evil Village) : violence graphique et gore explicites déclarés."
  - id: resident-evil-village:obs-horreur-01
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
      - source_url: https://store.steampowered.com/app/1196590/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1196590/
        quote: "Vérification thématique [horreur -> observed] sur resident-evil-village (Resident Evil Village) : œuvre d'horreur / survival horror ou d'horreur psychologique attestée."
  - id: resident-evil-village:obs-religion-centrale-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/religion-centrale
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Centre son intrigue sur le culte messianique de Mère Miranda et la dévotion fanatique des villageois."
    evidence:
      - source_url: https://store.steampowered.com/app/1196590/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1196590/
        quote: "Vérification thématique [religion-centrale -> observed] sur resident-evil-village (Resident Evil Village) : Centre son intrigue sur le culte messianique de Mère Miranda et la dévotion fanatique des villageois."
---

# Resident Evil Village

Huitime pisode canonique plongeant Ethan Winters dans un village d'Europe de l'Est cauchemardesque.
