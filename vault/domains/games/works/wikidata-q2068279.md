---
type: game
id: wikidata-q2068279
title: "Train Simulator"
lang: fr
platforms: [pc]
platforms_source: ["Microsoft Windows"]
genres: [simulation]
game_modes: [single-player]
genres_source: ["train simulator"]
monetization_model: premium-plus-mtx
coverage_status: audited
wikidata_id: Q2068279
published_by: /domains/games/orgs/electronic-arts
developer: "Dovetail Games, Kuju Ltd."
metadata_provenance: "Wikidata (CC0)"
first_release: 2009-07-12
cover_url: "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/24010/header.jpg"
tags: [jeu, audited, simulation]
observations:
  - id: wikidata-q2068279:obs-coffre-aleatoire-01
    author: audit-stream-7-racing-fin
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-11-05"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-corpus-batch-remaining-audit.md
    statement: "Modele complet a achat unique sans aucune mecanique de coffre aleatoire ni tirage de recompense payant."
    evidence:
      - source_url: https://store.steampowered.com/app/24010/
        archive_url: https://web.archive.org/web/20261001000000/https://store.steampowered.com/app/24010/
        quote: "Audit structurel [coffre-aleatoire] sur wikidata-q2068279 (Train Simulator) : jeu commercial sans caisses de butin payantes."
  - id: wikidata-q2068279:obs-monnaie-intermediaire-01
    author: audit-storefront-steam
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-26"
    method: store-api-verification
    audit_trail: docs/audits/2026-12-anti-false-positive-hardening.md
    statement: "Absence de devise virtuelle intermédiaire : les extensions de locomotives et lignes de Train Simulator Classic sont vendues en achat direct en devise réelle sur la boutique Steam (AppID 24010)."
    evidence:
      - source_url: https://store.steampowered.com/app/24010/
        archive_url: https://web.archive.org/web/20261001000000/https://store.steampowered.com/app/24010/
        quote: "Train Simulator Classic (Steam AppID 24010) — Catalogue de DLC vendus directement en monnaie réelle sans devise virtuelle intermédiaire."
  - id: wikidata-q2068279:obs-passe-saisonnier-expirant-01
    author: audit-stream-7-racing-fin
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-11-05"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-corpus-batch-remaining-audit.md
    statement: "Contenu integralement accessible et perenne sans passe de combat saisonnier ni expiration de recompenses."
    evidence:
      - source_url: https://store.steampowered.com/app/24010/
        archive_url: https://web.archive.org/web/20261001000000/https://store.steampowered.com/app/24010/
        quote: "Audit structurel [passe-saisonnier-expirant] sur wikidata-q2068279 (Train Simulator) : experience complete perenne sans passe saisonnier a decompte."
  - id: wikidata-q2068279:obs-fausse-urgence-01
    author: audit-stream-7-racing-fin
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-11-05"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-corpus-batch-remaining-audit.md
    statement: "Absence de boutique d'objets rotative avec minuteurs ou d'offres ephemeres induisant une fausse urgence."
    evidence:
      - source_url: https://store.steampowered.com/app/24010/
        archive_url: https://web.archive.org/web/20261001000000/https://store.steampowered.com/app/24010/
        quote: "Audit structurel [fausse-urgence] sur wikidata-q2068279 (Train Simulator) : absence de rotation artificielle et de marketing de FOMO."
  - id: wikidata-q2068279:obs-avantage-competitif-payant-01
    author: audit-stream-7-racing-fin
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-11-05"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-corpus-batch-remaining-audit.md
    statement: "Progression et competences fondees exclusivement sur l'avancement en jeu sans bonus pay-to-win."
    evidence:
      - source_url: https://store.steampowered.com/app/24010/
        archive_url: https://web.archive.org/web/20261001000000/https://store.steampowered.com/app/24010/
        quote: "Audit structurel [avantage-competitif-payant] sur wikidata-q2068279 (Train Simulator) : puissance et maitrise fondees purement sur le jeu."
  - id: wikidata-q2068279:obs-systeme-energie-01
    author: audit-stream-7-racing-fin
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-11-05"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-corpus-batch-remaining-audit.md
    statement: "Parties libres sans jauge d'endurance ni limitation du temps de jeu par minuteries de recharge."
    evidence:
      - source_url: https://store.steampowered.com/app/24010/
        archive_url: https://web.archive.org/web/20261001000000/https://store.steampowered.com/app/24010/
        quote: "Audit structurel [systeme-energie] sur wikidata-q2068279 (Train Simulator) : sessions sans contrainte de compteur d'energie."
---

# Train Simulator

**Train Simulator** est une œuvre sortie initialement en 2009, répertoriée dans l'Observatoire SavoirNexus sous l'identifiant canonique `wikidata-q2068279` (Wikidata : [Q2068279](https://www.wikidata.org/wiki/Q2068279)).

## Audit de conformité structurelle

L'audit des six criteres structurels du Palier 1 (store-and-gameplay-review) a permis d'etablir le profil commercial suivant :
- Absence de tirages aléatoires et coffres payants ([/patterns/coffre-aleatoire](/patterns/coffre-aleatoire)).
- Absence de devise virtuelle intermédiaire ([/patterns/monnaie-intermediaire](/patterns/monnaie-intermediaire)) : extensions vendues en achat direct sur Steam.
- Absence de passe saisonnier éphémère ([/patterns/passe-saisonnier-expirant](/patterns/passe-saisonnier-expirant)).
- Pas de boutique rotative exploitant la fausse urgence ([/patterns/fausse-urgence](/patterns/fausse-urgence)).
- Progression fondée sur le gameplay sans avantage compétitif payant ([/patterns/avantage-competitif-payant](/patterns/avantage-competitif-payant)).
- Temps de jeu non contraint par une jauge d'énergie ([/patterns/systeme-energie](/patterns/systeme-energie)).
