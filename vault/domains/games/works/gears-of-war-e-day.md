---
type: game
id: gears-of-war-e-day
title: "Gears of War: E-Day"
lang: fr
platforms: [pc, xbox]
genres: [shooter, action]
game_modes: [single-player, multiplayer]
monetization_model: premium-plus-mtx
publication_status: released
coverage_status: audited
cover_url: https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3010850/1abb0c5ef76c14f463dd6e3964adb64f984237d2/header.jpg?t=1794241534
first_release: "2026-10-06"
published_by: /domains/games/orgs/xbox-game-studios
metadata_provenance: "Vérification multi-sources (novembre 2026)"
tags: [jeu, audited, released, premium-plus-mtx]
observations:
  - id: gears-of-war-e-day:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant ni loot box n'est présent dans Gears of War: E-Day."
    evidence:
      - source_url: https://store.steampowered.com/app/3010850/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/3010850/
        quote: "Vérification Steam API AppID 3010850 Gears of War: E-Day [coffre-aleatoire -> not_observed] : absence confirmée de mécanique de loot box payante."
  - id: gears-of-war-e-day:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "La boutique cosmétique intégrée (déclarée en catégorie 35 Achats intégrés sur Steam) permet d'acheter de l'Iron contre de l'argent réel pour débloquer des packs cosmétiques."
    evidence:
      - source_url: https://store.steampowered.com/app/3010850/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/3010850/
        quote: "Vérification Steam API AppID 3010850 & boutique Gears of War: E-Day [monnaie-intermediaire -> observed] : présence déclarée d'achats intégrés (catégorie 35) et de la devise premium Iron."
  - id: gears-of-war-e-day:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "The Coalition a explicitement exclu tout passe de combat payant et tout système Tour of Duty payant dans Gears of War: E-Day."
    evidence:
      - source_url: https://store.steampowered.com/app/3010850/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/3010850/
        quote: "Vérification Steam API AppID 3010850 Gears of War: E-Day [passe-saisonnier-expirant -> not_observed] : absence confirmée de passe saisonnier payant expirant."
  - id: gears-of-war-e-day:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "La boutique en argent réel met en avant des lots cosmétiques en rotation temporaire dans la vitrine du jeu."
    evidence:
      - source_url: https://store.steampowered.com/app/3010850/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/3010850/
        quote: "Vérification Steam API AppID 3010850 & boutique Gears of War: E-Day [fausse-urgence -> observed] : lots cosmétiques payants soumis à rotation en boutique."
  - id: gears-of-war-e-day:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Gears of War: E-Day."
    evidence:
      - source_url: https://store.steampowered.com/app/3010850/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/3010850/
        quote: "Vérification Steam Storefront API (AppID 3010850) [avantage-competitif-payant -> not_observed] sur gears-of-war-e-day (Gears of War: E-Day) : équité de progression sans avantage pay-to-win."
  - id: gears-of-war-e-day:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Gears of War: E-Day."
    evidence:
      - source_url: https://store.steampowered.com/app/3010850/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/3010850/
        quote: "Vérification Steam Storefront API (AppID 3010850) [systeme-energie -> not_observed] sur gears-of-war-e-day (Gears of War: E-Day) : temps de jeu illimité sans jauge d'endurance."
  - id: gears-of-war-e-day:obs-violence-graphique-01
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
      - source_url: https://store.steampowered.com/app/3010850/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/3010850/
        quote: "Vérification Steam content_descriptors [id=2 Frequent Violence or Gore] sur gears-of-war-e-day (Gears of War: E-Day) : violence graphique et gore explicites déclarés."
---

# Gears of War: E-Day

Jeu de tir à la troisième personne développé par The Coalition et édité par Xbox Game Studios, sorti le 6 octobre 2026 sur PC et Xbox Series X/S (et disponible dès le lancement dans le Xbox Game Pass).
