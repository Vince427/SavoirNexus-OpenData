---
type: game
id: persona-3-reload
title: "Persona 3 Reload"
lang: fr
platforms: [pc, playstation, xbox]
genres: [rpg]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2024-02-02
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2161700/header.jpg
published_by: /domains/games/orgs/sega
wikidata_id: Q119294958
developer: "Atlus, P-Studio"
metadata_provenance: "Wikidata (CC0)"
aliases:
  - "P3R"
tags: [jeu, premium, rpg]
observations:
  - id: persona-3-reload:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Persona 3 Reload."
    evidence:
      - source_url: https://store.steampowered.com/app/2161700/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2161700/
        quote: "Vérification Steam Storefront API (AppID 2161700) [coffre-aleatoire -> not_observed] sur persona-3-reload (Persona 3 Reload) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: persona-3-reload:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Persona 3 Reload."
    evidence:
      - source_url: https://store.steampowered.com/app/2161700/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2161700/
        quote: "Vérification Steam Storefront API (AppID 2161700) [monnaie-intermediaire -> not_observed] sur persona-3-reload (Persona 3 Reload) : absence de devise virtuelle payante en paquets."
  - id: persona-3-reload:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Persona 3 Reload."
    evidence:
      - source_url: https://store.steampowered.com/app/2161700/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2161700/
        quote: "Vérification Steam Storefront API (AppID 2161700) [passe-saisonnier-expirant -> not_observed] sur persona-3-reload (Persona 3 Reload) : aucun battle pass expirant payant."
  - id: persona-3-reload:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Persona 3 Reload."
    evidence:
      - source_url: https://store.steampowered.com/app/2161700/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2161700/
        quote: "Vérification Steam Storefront API (AppID 2161700) [fausse-urgence -> not_observed] sur persona-3-reload (Persona 3 Reload) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: persona-3-reload:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Persona 3 Reload."
    evidence:
      - source_url: https://store.steampowered.com/app/2161700/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2161700/
        quote: "Vérification Steam Storefront API (AppID 2161700) [avantage-competitif-payant -> not_observed] sur persona-3-reload (Persona 3 Reload) : équité de progression sans avantage pay-to-win."
  - id: persona-3-reload:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Persona 3 Reload."
    evidence:
      - source_url: https://store.steampowered.com/app/2161700/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2161700/
        quote: "Vérification Steam Storefront API (AppID 2161700) [systeme-energie -> not_observed] sur persona-3-reload (Persona 3 Reload) : temps de jeu illimité sans jauge d'endurance."
  - id: persona-3-reload:obs-anti-triche-noyau-01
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
      - source_url: https://store.steampowered.com/app/2161700/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2161700/
        quote: "Vérification technique [anti-triche-noyau -> observed] sur persona-3-reload (Persona 3 Reload) : présence attestée de Denuvo Anti-Tamper sur la version PC."
  - id: persona-3-reload:obs-suicide-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/suicide
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Place la confrontation à la mort, au désespoir suicidaire et le geste symbolique de l'Evoker au cœur de son récit et de son imagerie."
    evidence:
      - source_url: https://store.steampowered.com/app/2161700/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2161700/
        quote: "Vérification thématique [suicide -> observed] sur persona-3-reload (Persona 3 Reload) : Place la confrontation à la mort, au désespoir suicidaire et le geste symbolique de l'Evoker au cœur de son récit et de son imagerie."
---

# Persona 3 Reload

Remake moderne du RPG initiateur de la formule culte d'Atlus explorant l'Heure Sombre.
