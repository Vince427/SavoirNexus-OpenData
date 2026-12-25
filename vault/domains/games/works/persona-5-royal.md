---
type: game
id: persona-5-royal
title: "Persona 5 Royal"
lang: fr
platforms: [pc, playstation, xbox, nintendo-switch]
genres: [rpg]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2019-10-31
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1687950/header.jpg
published_by: /domains/games/orgs/sega
wikidata_id: Q63385672
developer: "Atlus"
metadata_provenance: "Wikidata (CC0)"
aliases:
  - "P5R"
tags: [jeu, premium, rpg]
observations:
  - id: persona-5-royal:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Persona 5 Royal."
    evidence:
      - source_url: https://store.steampowered.com/app/1687950/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1687950/
        quote: "Vérification Steam Storefront API (AppID 1687950) [coffre-aleatoire -> not_observed] sur persona-5-royal (Persona 5 Royal) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: persona-5-royal:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Persona 5 Royal."
    evidence:
      - source_url: https://store.steampowered.com/app/1687950/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1687950/
        quote: "Vérification Steam Storefront API (AppID 1687950) [monnaie-intermediaire -> not_observed] sur persona-5-royal (Persona 5 Royal) : absence de devise virtuelle payante en paquets."
  - id: persona-5-royal:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Persona 5 Royal."
    evidence:
      - source_url: https://store.steampowered.com/app/1687950/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1687950/
        quote: "Vérification Steam Storefront API (AppID 1687950) [passe-saisonnier-expirant -> not_observed] sur persona-5-royal (Persona 5 Royal) : aucun battle pass expirant payant."
  - id: persona-5-royal:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Persona 5 Royal."
    evidence:
      - source_url: https://store.steampowered.com/app/1687950/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1687950/
        quote: "Vérification Steam Storefront API (AppID 1687950) [fausse-urgence -> not_observed] sur persona-5-royal (Persona 5 Royal) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: persona-5-royal:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Persona 5 Royal."
    evidence:
      - source_url: https://store.steampowered.com/app/1687950/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1687950/
        quote: "Vérification Steam Storefront API (AppID 1687950) [avantage-competitif-payant -> not_observed] sur persona-5-royal (Persona 5 Royal) : équité de progression sans avantage pay-to-win."
  - id: persona-5-royal:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Persona 5 Royal."
    evidence:
      - source_url: https://store.steampowered.com/app/1687950/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1687950/
        quote: "Vérification Steam Storefront API (AppID 1687950) [systeme-energie -> not_observed] sur persona-5-royal (Persona 5 Royal) : temps de jeu illimité sans jauge d'endurance."
  - id: persona-5-royal:obs-anti-triche-noyau-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/anti-triche-noyau
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Intègre sur PC le DRM intrusif Denuvo Anti-Tamper (Denuvo), exigeant une validation en ligne périodique et contrôlant l'environnement matériel."
    evidence:
      - source_url: https://store.steampowered.com/app/1687950/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/1687950/
        quote: "Vérification technique [anti-triche-noyau -> observed] sur persona-5-royal (Persona 5 Royal) : présence attestée de Denuvo Anti-Tamper sur la version PC."
  - id: persona-5-royal:obs-suicide-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/suicide
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Inclut dès l'arc d'ouverture une scène explicite de tentative de suicide d'une lycéenne (Shiho Suzui) provoquée par des abus."
    evidence:
      - source_url: https://store.steampowered.com/app/1687950/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1687950/
        quote: "Vérification thématique [suicide -> observed] sur persona-5-royal (Persona 5 Royal) : Inclut dès l'arc d'ouverture une scène explicite de tentative de suicide d'une lycéenne (Shiho Suzui) provoquée par des abus."
  - id: persona-5-royal:obs-politique-centrale-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/politique-centrale
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Organise sa rébellion contre la corruption politique systémique culminant face à un candidat au poste de Premier ministre."
    evidence:
      - source_url: https://store.steampowered.com/app/1687950/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1687950/
        quote: "Vérification thématique [politique-centrale -> observed] sur persona-5-royal (Persona 5 Royal) : Organise sa rébellion contre la corruption politique systémique culminant face à un candidat au poste de Premier ministre."
---

# Persona 5 Royal

JRPG acclam mariant vie lycenne tokyote et cambriolages mtaphysiques des Voleurs Fantmes.
