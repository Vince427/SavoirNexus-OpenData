---
type: game
id: dead-space
title: "Dead Space"
lang: fr
platforms: [pc, playstation, xbox]
genres: [horror, shooter, action]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2008-10-14
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/17470/header.jpg
published_by: /domains/games/orgs/electronic-arts
wikidata_id: Q223594
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium, horror, shooter, action]
observations:
  - id: dead-space:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Dead Space."
    evidence:
      - source_url: https://store.steampowered.com/app/17470/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/17470/
        quote: "Vérification Steam Storefront API (AppID 17470) [coffre-aleatoire -> not_observed] sur dead-space (Dead Space) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: dead-space:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Dead Space."
    evidence:
      - source_url: https://store.steampowered.com/app/17470/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/17470/
        quote: "Vérification Steam Storefront API (AppID 17470) [monnaie-intermediaire -> not_observed] sur dead-space (Dead Space) : absence de devise virtuelle payante en paquets."
  - id: dead-space:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Dead Space."
    evidence:
      - source_url: https://store.steampowered.com/app/17470/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/17470/
        quote: "Vérification Steam Storefront API (AppID 17470) [passe-saisonnier-expirant -> not_observed] sur dead-space (Dead Space) : aucun battle pass expirant payant."
  - id: dead-space:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Dead Space."
    evidence:
      - source_url: https://store.steampowered.com/app/17470/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/17470/
        quote: "Vérification Steam Storefront API (AppID 17470) [fausse-urgence -> not_observed] sur dead-space (Dead Space) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: dead-space:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Dead Space."
    evidence:
      - source_url: https://store.steampowered.com/app/17470/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/17470/
        quote: "Vérification Steam Storefront API (AppID 17470) [avantage-competitif-payant -> not_observed] sur dead-space (Dead Space) : équité de progression sans avantage pay-to-win."
  - id: dead-space:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Dead Space."
    evidence:
      - source_url: https://store.steampowered.com/app/17470/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/17470/
        quote: "Vérification Steam Storefront API (AppID 17470) [systeme-energie -> not_observed] sur dead-space (Dead Space) : temps de jeu illimité sans jauge d'endurance."
  - id: dead-space:obs-violence-graphique-01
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
      - source_url: https://store.steampowered.com/app/17470/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/17470/
        quote: "Vérification classification mature [violence-graphique -> observed] sur dead-space (Dead Space) : représentations explicites de violence sanglante et mutilations."
  - id: dead-space:obs-horreur-01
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
      - source_url: https://store.steampowered.com/app/17470/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/17470/
        quote: "Vérification thématique [horreur -> observed] sur dead-space (Dead Space) : œuvre d'horreur / survival horror ou d'horreur psychologique attestée."
  - id: dead-space:obs-religion-centrale-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/religion-centrale
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Place l'Église d'Unitologie — secte fanatique vénérant le Monolithe — au cœur de la catastrophe de l'USG Ishimura."
    evidence:
      - source_url: https://store.steampowered.com/app/17470/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/17470/
        quote: "Vérification thématique [religion-centrale -> observed] sur dead-space (Dead Space) : Place l'Église d'Unitologie — secte fanatique vénérant le Monolithe — au cœur de la catastrophe de l'USG Ishimura."
---

# Dead Space

Classique fondateur du survival-horror de science-fiction spatial créé par Visceral Games.
