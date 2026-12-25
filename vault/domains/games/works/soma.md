---
type: game
id: soma
title: "SOMA"
lang: fr
platforms: [pc, playstation, xbox]
genres: [horror, adventure]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2015-09-22
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/282140/header.jpg
published_by: /domains/games/orgs/frictional-games
wikidata_id: Q15061847
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium, horror, adventure]
observations:
  - id: soma:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans SOMA."
    evidence:
      - source_url: https://store.steampowered.com/app/282140/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/282140/
        quote: "Vérification Steam Storefront API (AppID 282140) [coffre-aleatoire -> not_observed] sur soma (SOMA) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: soma:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans SOMA."
    evidence:
      - source_url: https://store.steampowered.com/app/282140/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/282140/
        quote: "Vérification Steam Storefront API (AppID 282140) [monnaie-intermediaire -> not_observed] sur soma (SOMA) : absence de devise virtuelle payante en paquets."
  - id: soma:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans SOMA."
    evidence:
      - source_url: https://store.steampowered.com/app/282140/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/282140/
        quote: "Vérification Steam Storefront API (AppID 282140) [passe-saisonnier-expirant -> not_observed] sur soma (SOMA) : aucun battle pass expirant payant."
  - id: soma:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans SOMA."
    evidence:
      - source_url: https://store.steampowered.com/app/282140/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/282140/
        quote: "Vérification Steam Storefront API (AppID 282140) [fausse-urgence -> not_observed] sur soma (SOMA) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: soma:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans SOMA."
    evidence:
      - source_url: https://store.steampowered.com/app/282140/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/282140/
        quote: "Vérification Steam Storefront API (AppID 282140) [avantage-competitif-payant -> not_observed] sur soma (SOMA) : équité de progression sans avantage pay-to-win."
  - id: soma:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans SOMA."
    evidence:
      - source_url: https://store.steampowered.com/app/282140/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/282140/
        quote: "Vérification Steam Storefront API (AppID 282140) [systeme-energie -> not_observed] sur soma (SOMA) : temps de jeu illimité sans jauge d'endurance."
  - id: soma:obs-violence-graphique-01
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
      - source_url: https://store.steampowered.com/app/282140/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/282140/
        quote: "Vérification Steam content_descriptors [id=2 Frequent Violence or Gore] sur soma (SOMA) : violence graphique et gore explicites déclarés."
  - id: soma:obs-horreur-01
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
      - source_url: https://store.steampowered.com/app/282140/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/282140/
        quote: "Vérification thématique [horreur -> observed] sur soma (SOMA) : œuvre d'horreur / survival horror ou d'horreur psychologique attestée."
  - id: soma:obs-suicide-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/suicide
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Confronte directement le joueur à des choix explicites de fin de vie volontaire et d'arrêt de conscience."
    evidence:
      - source_url: https://store.steampowered.com/app/282140/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/282140/
        quote: "Vérification thématique [suicide -> observed] sur soma (SOMA) : Confronte directement le joueur à des choix explicites de fin de vie volontaire et d'arrêt de conscience."
---

# SOMA

Jeu de science-fiction angoissant au fond de l'océan explorant la conscience et l'identité humaine.
