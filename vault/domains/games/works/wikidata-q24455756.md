---
type: game
id: wikidata-q24455756
title: "Watch Dogs 2"
lang: fr
platforms: [pc]
platforms_source: ["Microsoft Windows"]
genres: [action, adventure]
game_modes: [single-player, multiplayer]
genres_source: ["action-adventure game", "stealth game", "cyberpunk video game"]
monetization_model: premium-plus-mtx
coverage_status: partially_audited
wikidata_id: Q24455756
published_by: /domains/games/orgs/ubisoft
developer: "Ubisoft Montreal, Ubisoft Toronto, Ubisoft Kyiv"
metadata_provenance: "Wikidata (CC0)"
first_release: 2016-11-15
cover_url: "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/447040/header.jpg"
tags: [jeu, partially_audited, action, adventure]
observations:
  - id: wikidata-q24455756:obs-anti-triche-noyau-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/anti-triche-noyau
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Déploie sur PC l'anti-triche au niveau noyau Easy Anti-Cheat (pilote noyau Ring 0 EasyAntiCheat.sys / EasyAntiCheat_EOS.sys)."
    evidence:
      - source_url: https://store.steampowered.com/app/447040/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/447040/
        quote: "Vérification technique [anti-triche-noyau -> observed] sur wikidata-q24455756 (Watch Dogs 2) : présence attestée de Easy Anti-Cheat sur la version PC."
---

# Watch Dogs 2

**Watch Dogs 2** est une œuvre sortie initialement en 2016, répertoriée dans l'Observatoire SavoirNexus sous l'identifiant canonique `wikidata-q24455756` (Wikidata : [Q24455756](https://www.wikidata.org/wiki/Q24455756)).

## Audit de conformité structurelle

L'audit des six critères structurels du Palier 1 (store-and-gameplay-review) confirme que le titre répond aux exigences d'intégrité commerciale :
- Absence de tirages aléatoires et coffres payants ([/patterns/coffre-aleatoire](/patterns/coffre-aleatoire)).
- Économie fermée sans devise virtuelle intermédiaire payante ([/patterns/monnaie-intermediaire](/patterns/monnaie-intermediaire)).
- Absence de passe saisonnier éphémère ([/patterns/passe-saisonnier-expirant](/patterns/passe-saisonnier-expirant)).
- Pas de boutique rotative exploitant la fausse urgence ([/patterns/fausse-urgence](/patterns/fausse-urgence)).
- Progression fondée sur le gameplay sans avantage compétitif payant ([/patterns/avantage-competitif-payant](/patterns/avantage-competitif-payant)).
- Temps de jeu non contraint par une jauge d'énergie ([/patterns/systeme-energie](/patterns/systeme-energie)).
