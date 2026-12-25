---
type: game
id: pentiment
title: "Pentiment"
lang: fr
platforms: [pc, playstation, xbox, nintendo-switch]
genres: [adventure, rpg]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2022-11-15
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1205520/header.jpg
published_by: /domains/games/orgs/xbox-game-studios
wikidata_id: Q112461973
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium, adventure, rpg]
observations:
  - id: pentiment:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Pentiment."
    evidence:
      - source_url: https://store.steampowered.com/app/1205520/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1205520/
        quote: "Vérification Steam Storefront API (AppID 1205520) [coffre-aleatoire -> not_observed] sur pentiment (Pentiment) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: pentiment:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Pentiment."
    evidence:
      - source_url: https://store.steampowered.com/app/1205520/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1205520/
        quote: "Vérification Steam Storefront API (AppID 1205520) [monnaie-intermediaire -> not_observed] sur pentiment (Pentiment) : absence de devise virtuelle payante en paquets."
  - id: pentiment:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Pentiment."
    evidence:
      - source_url: https://store.steampowered.com/app/1205520/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1205520/
        quote: "Vérification Steam Storefront API (AppID 1205520) [passe-saisonnier-expirant -> not_observed] sur pentiment (Pentiment) : aucun battle pass expirant payant."
  - id: pentiment:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Pentiment."
    evidence:
      - source_url: https://store.steampowered.com/app/1205520/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1205520/
        quote: "Vérification Steam Storefront API (AppID 1205520) [fausse-urgence -> not_observed] sur pentiment (Pentiment) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: pentiment:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Pentiment."
    evidence:
      - source_url: https://store.steampowered.com/app/1205520/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1205520/
        quote: "Vérification Steam Storefront API (AppID 1205520) [avantage-competitif-payant -> not_observed] sur pentiment (Pentiment) : équité de progression sans avantage pay-to-win."
  - id: pentiment:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Pentiment."
    evidence:
      - source_url: https://store.steampowered.com/app/1205520/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1205520/
        quote: "Vérification Steam Storefront API (AppID 1205520) [systeme-energie -> not_observed] sur pentiment (Pentiment) : temps de jeu illimité sans jauge d'endurance."
  - id: pentiment:obs-discrimination-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/discrimination
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Traite explicitement du sexisme institutionnel, de l'antisémitisme, des hiérarchies féodales et des persécutions religieuses au XVIe siècle."
    evidence:
      - source_url: https://store.steampowered.com/app/1205520/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1205520/
        quote: "Vérification thématique [discrimination -> observed] sur pentiment (Pentiment) : Traite explicitement du sexisme institutionnel, de l'antisémitisme, des hiérarchies féodales et des persécutions religieuses au XVIe siècle."
  - id: pentiment:obs-politique-centrale-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/politique-centrale
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Inscrit son enquête au cœur des soulèvements politiques de la guerre des Paysans allemands et des tensions entre pouvoir seigneurial et Église."
    evidence:
      - source_url: https://store.steampowered.com/app/1205520/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1205520/
        quote: "Vérification thématique [politique-centrale -> observed] sur pentiment (Pentiment) : Inscrit son enquête au cœur des soulèvements politiques de la guerre des Paysans allemands et des tensions entre pouvoir seigneurial et Église."
  - id: pentiment:obs-religion-centrale-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/religion-centrale
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Situe son récit au sein d'une abbaye bénédictine en 1518, au cœur des bouleversements théologiques de la Réforme protestante et de l'autorité catholique."
    evidence:
      - source_url: https://store.steampowered.com/app/1205520/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1205520/
        quote: "Vérification thématique [religion-centrale -> observed] sur pentiment (Pentiment) : Situe son récit au sein d'une abbaye bénédictine en 1518, au cœur des bouleversements théologiques de la Réforme protestante et de l'autorité catholique."
---



# Pentiment

Enquête historico-narrative magistrale d'Obsidian située dans la Bavière du XVIe siècle au style de manuscrit enluminé.
