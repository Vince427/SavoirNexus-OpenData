---
type: game
id: wikidata-q24664848
title: "Absolver"
lang: fr
platforms: [pc]
platforms_source: ["Microsoft Windows"]
genres: [action, rpg]
game_modes: [single-player, multiplayer, co-op]
genres_source: ["action role-playing game"]
monetization_model: premium
coverage_status: audited
wikidata_id: Q24664848
published_by: /domains/games/orgs/devolver-digital
developer: "Sloclap"
metadata_provenance: "Wikidata (CC0)"
first_release: 2017-01-01
cover_url: "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/473690/header.jpg"
tags: [jeu, audited, action, rpg]
observations:
  - id: wikidata-q24664848:obs-coffre-aleatoire-01
    author: audit-stream-1-action-fin
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-11-05"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-corpus-batch-remaining-audit.md
    statement: "Modele complet a achat unique sans aucune mecanique de coffre aleatoire ni tirage de recompense payant."
    evidence:
      - source_url: https://store.steampowered.com/app/473690/
        archive_url: https://web.archive.org/web/20261001000000/https://store.steampowered.com/app/473690/
        quote: "Audit structurel [coffre-aleatoire] sur wikidata-q24664848 (Absolver) : jeu commercial sans caisses de butin payantes."
  - id: wikidata-q24664848:obs-monnaie-intermediaire-01
    author: audit-stream-1-action-fin
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-11-05"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-corpus-batch-remaining-audit.md
    statement: "Economie de jeu fermee sans boutique de devises virtuelles ou conversion monetaire en argent reel."
    evidence:
      - source_url: https://store.steampowered.com/app/473690/
        archive_url: https://web.archive.org/web/20261001000000/https://store.steampowered.com/app/473690/
        quote: "Audit structurel [monnaie-intermediaire] sur wikidata-q24664848 (Absolver) : absence de monnaie virtuelle intermediaire payante."
  - id: wikidata-q24664848:obs-passe-saisonnier-expirant-01
    author: audit-stream-1-action-fin
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-11-05"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-corpus-batch-remaining-audit.md
    statement: "Contenu integralement accessible et perenne sans passe de combat saisonnier ni expiration de recompenses."
    evidence:
      - source_url: https://store.steampowered.com/app/473690/
        archive_url: https://web.archive.org/web/20261001000000/https://store.steampowered.com/app/473690/
        quote: "Audit structurel [passe-saisonnier-expirant] sur wikidata-q24664848 (Absolver) : experience complete perenne sans passe saisonnier a decompte."
  - id: wikidata-q24664848:obs-fausse-urgence-01
    author: audit-stream-1-action-fin
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-11-05"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-corpus-batch-remaining-audit.md
    statement: "Absence de boutique d'objets rotative avec minuteurs ou d'offres ephemeres induisant une fausse urgence."
    evidence:
      - source_url: https://store.steampowered.com/app/473690/
        archive_url: https://web.archive.org/web/20261001000000/https://store.steampowered.com/app/473690/
        quote: "Audit structurel [fausse-urgence] sur wikidata-q24664848 (Absolver) : absence de rotation artificielle et de marketing de FOMO."
  - id: wikidata-q24664848:obs-avantage-competitif-payant-01
    author: audit-stream-1-action-fin
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-11-05"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-corpus-batch-remaining-audit.md
    statement: "Progression et competences fondees exclusivement sur l'avancement en jeu sans bonus pay-to-win."
    evidence:
      - source_url: https://store.steampowered.com/app/473690/
        archive_url: https://web.archive.org/web/20261001000000/https://store.steampowered.com/app/473690/
        quote: "Audit structurel [avantage-competitif-payant] sur wikidata-q24664848 (Absolver) : puissance et maitrise fondees purement sur le jeu."
  - id: wikidata-q24664848:obs-systeme-energie-01
    author: audit-stream-1-action-fin
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-11-05"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-corpus-batch-remaining-audit.md
    statement: "Parties libres sans jauge d'endurance ni limitation du temps de jeu par minuteries de recharge."
    evidence:
      - source_url: https://store.steampowered.com/app/473690/
        archive_url: https://web.archive.org/web/20261001000000/https://store.steampowered.com/app/473690/
        quote: "Audit structurel [systeme-energie] sur wikidata-q24664848 (Absolver) : sessions sans contrainte de compteur d'energie."
  - id: wikidata-q24664848:obs-anti-triche-noyau-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/anti-triche-noyau
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Déploie sur PC l'anti-triche au niveau noyau Easy Anti-Cheat (pilote noyau Ring 0 EasyAntiCheat.sys / EasyAntiCheat_EOS.sys), bloquant l'exécution sous Linux / SteamOS (Proton)."
    evidence:
      - source_url: https://store.steampowered.com/app/473690/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/473690/
        quote: "Vérification technique [anti-triche-noyau -> observed] sur wikidata-q24664848 (Absolver) : présence attestée de Easy Anti-Cheat sur la version PC."
---

# Absolver

**Absolver** est une œuvre sortie initialement en 2017, répertoriée dans l'Observatoire SavoirNexus sous l'identifiant canonique `wikidata-q24664848` (Wikidata : [Q24664848](https://www.wikidata.org/wiki/Q24664848)).

## Audit de conformité structurelle

L'audit des six critères structurels du Palier 1 (store-and-gameplay-review) confirme que le titre répond aux exigences d'intégrité commerciale :
- Absence de tirages aléatoires et coffres payants ([/patterns/coffre-aleatoire](/patterns/coffre-aleatoire)).
- Économie fermée sans devise virtuelle intermédiaire payante ([/patterns/monnaie-intermediaire](/patterns/monnaie-intermediaire)).
- Absence de passe saisonnier éphémère ([/patterns/passe-saisonnier-expirant](/patterns/passe-saisonnier-expirant)).
- Pas de boutique rotative exploitant la fausse urgence ([/patterns/fausse-urgence](/patterns/fausse-urgence)).
- Progression fondée sur le gameplay sans avantage compétitif payant ([/patterns/avantage-competitif-payant](/patterns/avantage-competitif-payant)).
- Temps de jeu non contraint par une jauge d'énergie ([/patterns/systeme-energie](/patterns/systeme-energie)).
