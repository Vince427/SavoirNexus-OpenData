---
type: game
id: amnesia-the-bunker
title: "Amnesia: The Bunker"
lang: fr
platforms: [pc, playstation, xbox]
genres: [horror, survival]
game_modes: [single-player]
monetization_model: premium
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1944430/header.jpg
coverage_status: audited
first_release: 2023-06-06
published_by: /domains/games/orgs/frictional-games
tags: [jeu, premium, horror, survival]
observations:
  - id: amnesia-the-bunker:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Amnesia: The Bunker."
    evidence:
      - source_url: https://store.steampowered.com/app/1944430/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1944430/
        quote: "Vérification Steam Storefront API (AppID 1944430) [coffre-aleatoire -> not_observed] sur amnesia-the-bunker (Amnesia: The Bunker) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: amnesia-the-bunker:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Amnesia: The Bunker."
    evidence:
      - source_url: https://store.steampowered.com/app/1944430/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1944430/
        quote: "Vérification Steam Storefront API (AppID 1944430) [monnaie-intermediaire -> not_observed] sur amnesia-the-bunker (Amnesia: The Bunker) : absence de devise virtuelle payante en paquets."
  - id: amnesia-the-bunker:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Amnesia: The Bunker."
    evidence:
      - source_url: https://store.steampowered.com/app/1944430/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1944430/
        quote: "Vérification Steam Storefront API (AppID 1944430) [passe-saisonnier-expirant -> not_observed] sur amnesia-the-bunker (Amnesia: The Bunker) : aucun battle pass expirant payant."
  - id: amnesia-the-bunker:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Amnesia: The Bunker."
    evidence:
      - source_url: https://store.steampowered.com/app/1944430/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1944430/
        quote: "Vérification Steam Storefront API (AppID 1944430) [fausse-urgence -> not_observed] sur amnesia-the-bunker (Amnesia: The Bunker) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: amnesia-the-bunker:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Amnesia: The Bunker."
    evidence:
      - source_url: https://store.steampowered.com/app/1944430/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1944430/
        quote: "Vérification Steam Storefront API (AppID 1944430) [avantage-competitif-payant -> not_observed] sur amnesia-the-bunker (Amnesia: The Bunker) : équité de progression sans avantage pay-to-win."
  - id: amnesia-the-bunker:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Amnesia: The Bunker."
    evidence:
      - source_url: https://store.steampowered.com/app/1944430/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1944430/
        quote: "Vérification Steam Storefront API (AppID 1944430) [systeme-energie -> not_observed] sur amnesia-the-bunker (Amnesia: The Bunker) : temps de jeu illimité sans jauge d'endurance."
  - id: amnesia-the-bunker:obs-violence-graphique-01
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
      - source_url: https://store.steampowered.com/app/1944430/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1944430/
        quote: "Vérification Steam content_descriptors [id=2 Frequent Violence or Gore] sur amnesia-the-bunker (Amnesia: The Bunker) : violence graphique et gore explicites déclarés."
  - id: amnesia-the-bunker:obs-horreur-01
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
      - source_url: https://store.steampowered.com/app/1944430/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1944430/
        quote: "Vérification thématique [horreur -> observed] sur amnesia-the-bunker (Amnesia: The Bunker) : œuvre d'horreur / survival horror ou d'horreur psychologique attestée."
  - id: amnesia-the-bunker:obs-guerre-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/guerre
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Place un conflit militaire armé, des opérations de guerre ou la représentation réaliste d'un théâtre de guerre au premier plan de l'expérience."
    evidence:
      - source_url: https://store.steampowered.com/app/1944430/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1944430/
        quote: "Vérification thématique [guerre -> observed] sur amnesia-the-bunker (Amnesia: The Bunker) : conflit armé, opérations militaires ou théâtre de guerre au premier plan."
---

# Amnesia: The Bunker

Horreur immersive à la première personne dans un bunker de la Première Guerre mondiale traqué par une bête insaisissable.
