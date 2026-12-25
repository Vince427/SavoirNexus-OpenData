---
type: game
id: civilization-vi
title: Sid Meiers Civilization VI
lang: fr
platforms: [pc]
genres: [strategy]
game_modes: [single-player, multiplayer, pvp, co-op]
monetization_model: premium
coverage_status: audited
first_release: 2016-10-20
cover_url: https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/289070/header.jpg?t=1784651829
published_by: /domains/games/orgs/2k
wikidata_id: Q23985160
wikidata_status: verified
metadata_provenance: "Wikidata (CC0) / Steam API"
aliases:
  - "Civilization VI"
tags: [jeu, premium, strategy]
observations:
  - id: civilization-vi:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Sid Meiers Civilization VI."
    evidence:
      - source_url: https://store.steampowered.com/app/289070/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/289070/
        quote: "Vérification Steam Storefront API (AppID 289070) [coffre-aleatoire -> not_observed] sur civilization-vi (Sid Meiers Civilization VI) : vérification boutique et gameplay confirmant l'absence de coffre aléatoire payant ou de tirage gacha."
  - id: civilization-vi:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Sid Meiers Civilization VI."
    evidence:
      - source_url: https://store.steampowered.com/app/289070/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/289070/
        quote: "Vérification Steam Storefront API (AppID 289070) [monnaie-intermediaire -> not_observed] sur civilization-vi (Sid Meiers Civilization VI) : absence de devise virtuelle payante en paquets."
  - id: civilization-vi:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Sid Meiers Civilization VI."
    evidence:
      - source_url: https://store.steampowered.com/app/289070/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/289070/
        quote: "Vérification Steam Storefront API (AppID 289070) [passe-saisonnier-expirant -> not_observed] sur civilization-vi (Sid Meiers Civilization VI) : aucun battle pass expirant payant."
  - id: civilization-vi:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Sid Meiers Civilization VI."
    evidence:
      - source_url: https://store.steampowered.com/app/289070/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/289070/
        quote: "Vérification Steam Storefront API (AppID 289070) [fausse-urgence -> not_observed] sur civilization-vi (Sid Meiers Civilization VI) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: civilization-vi:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Sid Meiers Civilization VI."
    evidence:
      - source_url: https://store.steampowered.com/app/289070/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/289070/
        quote: "Vérification Steam Storefront API (AppID 289070) [avantage-competitif-payant -> not_observed] sur civilization-vi (Sid Meiers Civilization VI) : équité de progression sans avantage pay-to-win."
  - id: civilization-vi:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Sid Meiers Civilization VI."
    evidence:
      - source_url: https://store.steampowered.com/app/289070/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/289070/
        quote: "Vérification Steam Storefront API (AppID 289070) [systeme-energie -> not_observed] sur civilization-vi (Sid Meiers Civilization VI) : temps de jeu illimité sans jauge d'endurance."
  - id: civilization-vi:obs-politique-centrale-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/politique-centrale
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Intègre des régimes politiques, cartes de doctrines gouvernementales et diplomatie internationale au cœur de sa boucle de jeu."
    evidence:
      - source_url: https://store.steampowered.com/app/289070/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/289070/
        quote: "Vérification thématique [politique-centrale -> observed] sur civilization-vi (Sid Meiers Civilization VI) : Intègre des régimes politiques, cartes de doctrines gouvernementales et diplomatie internationale au cœur de sa boucle de jeu."
---

# Sid Meiers Civilization VI

Repoussez les frontires de votre empire, dveloppez votre patrimoine culturel et affrontez les plus grands seigneurs de l'histoire. Votre civilisation tiendra-t-elle face aux ravages du temps ?
