---
type: game
id: persona-4-golden
title: Persona 4 Golden
lang: fr
platforms: [pc]
genres: [rpg]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2020-06-13
cover_url: https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1113000/header.jpg?t=1763530422
published_by: /domains/games/orgs/sega
wikidata_id: Q63228434
wikidata_status: verified
metadata_provenance: "Wikidata (CC0) / Steam API"
tags: [jeu, premium, rpg]
observations:
  - id: persona-4-golden:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Persona 4 Golden."
    evidence:
      - source_url: https://store.steampowered.com/app/1113000/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1113000/
        quote: "Vérification Steam Storefront API (AppID 1113000) [coffre-aleatoire -> not_observed] sur persona-4-golden (Persona 4 Golden) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: persona-4-golden:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Persona 4 Golden."
    evidence:
      - source_url: https://store.steampowered.com/app/1113000/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1113000/
        quote: "Vérification Steam Storefront API (AppID 1113000) [monnaie-intermediaire -> not_observed] sur persona-4-golden (Persona 4 Golden) : absence de devise virtuelle payante en paquets."
  - id: persona-4-golden:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Persona 4 Golden."
    evidence:
      - source_url: https://store.steampowered.com/app/1113000/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1113000/
        quote: "Vérification Steam Storefront API (AppID 1113000) [passe-saisonnier-expirant -> not_observed] sur persona-4-golden (Persona 4 Golden) : aucun battle pass expirant payant."
  - id: persona-4-golden:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Persona 4 Golden."
    evidence:
      - source_url: https://store.steampowered.com/app/1113000/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1113000/
        quote: "Vérification Steam Storefront API (AppID 1113000) [fausse-urgence -> not_observed] sur persona-4-golden (Persona 4 Golden) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: persona-4-golden:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Persona 4 Golden."
    evidence:
      - source_url: https://store.steampowered.com/app/1113000/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1113000/
        quote: "Vérification Steam Storefront API (AppID 1113000) [avantage-competitif-payant -> not_observed] sur persona-4-golden (Persona 4 Golden) : équité de progression sans avantage pay-to-win."
  - id: persona-4-golden:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Persona 4 Golden."
    evidence:
      - source_url: https://store.steampowered.com/app/1113000/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1113000/
        quote: "Vérification Steam Storefront API (AppID 1113000) [systeme-energie -> not_observed] sur persona-4-golden (Persona 4 Golden) : temps de jeu illimité sans jauge d'endurance."
  - id: persona-4-golden:obs-anti-triche-noyau-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/anti-triche-noyau
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Intègre sur PC le DRM intrusif Denuvo Anti-Tamper (Denuvo Anti-tamper), exigeant une validation en ligne périodique et contrôlant l'environnement matériel."
    evidence:
      - source_url: https://store.steampowered.com/app/1113000/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/1113000/
        quote: "Vérification technique [anti-triche-noyau -> observed] sur persona-4-golden (Persona 4 Golden) : présence attestée de Denuvo Anti-Tamper sur la version PC."
---

# Persona 4 Golden

Dans cette histoire de passage  l'ge adulte, le hros et ses amis vivent une grande aventure dclenche par une srie de meurtres.
