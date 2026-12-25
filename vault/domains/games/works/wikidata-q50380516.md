---
type: game
id: wikidata-q50380516
title: "Artifact"
lang: fr
platforms: [pc]
platforms_source: ["macOS", "Microsoft Windows", "Linux"]
genres: [card-game]
game_modes: [multiplayer]
genres_source: ["collectible card video game"]
monetization_model: premium-plus-mtx
coverage_status: audited
wikidata_id: Q50380516
published_by: /domains/games/orgs/valve
developer: "Valve Corporation"
metadata_provenance: "Wikidata (CC0)"
first_release: 2018-11-29
cover_url: "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/583950/header.jpg"
tags: [jeu, audited, card-game]
observations:
  - id: wikidata-q50380516:obs-coffre-aleatoire-01
    author: audit-stream-4-indie-b2
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: observed
    checked_at: "2026-11-05"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-corpus-batch-500-part2-audit.md
    statement: "Presence confirmee de mecaniques de recompenses aleatoires (loot boxes, tirages gacha ou packs de cartes) : Jeu de cartes de Valve vendu 20 $ mais obligeant à acheter des boosters de cartes aléatoires (Card Packs à 2 $), des tickets d'événements compétitifs payants (Event Tickets) ou des cartes à l'unité sur le marché Steam pour être compétitif."
    evidence:
      - source_url: https://store.steampowered.com/app/583950/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/583950/
        quote: "Verification contradictoire [coffre-aleatoire] sur wikidata-q50380516 (Artifact) [OBSERVED] : Jeu de cartes de Valve vendu 20 $ mais obligeant à acheter des boosters de cartes aléatoires (Card Packs à 2 $), des tickets d'événements compétitifs payants (Event Tickets) ou des cartes à l'unité sur le marché Steam pour être compétitif."
  - id: wikidata-q50380516:obs-monnaie-intermediaire-01
    author: audit-stream-4-indie-b2
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-11-05"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-corpus-batch-500-part2-audit.md
    statement: "Absence de devise virtuelle intermediaire payante dissociee de la valeur monetaire reelle sur ce titre (modele a achat (premium))."
    evidence:
      - source_url: https://store.steampowered.com/app/583950/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/583950/
        quote: "Verification contradictoire [monnaie-intermediaire] sur wikidata-q50380516 (Artifact) [NOT_OBSERVED] : critere monnaie-intermediaire non observe (modele a achat (premium))."
  - id: wikidata-q50380516:obs-passe-saisonnier-expirant-01
    author: audit-stream-4-indie-b2
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-11-05"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-corpus-batch-500-part2-audit.md
    statement: "Absence de passe de combat ou passe saisonnier payant a expiration temporelle sur ce titre (modele a achat (premium))."
    evidence:
      - source_url: https://store.steampowered.com/app/583950/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/583950/
        quote: "Verification contradictoire [passe-saisonnier-expirant] sur wikidata-q50380516 (Artifact) [NOT_OBSERVED] : critere passe-saisonnier-expirant non observe (modele a achat (premium))."
  - id: wikidata-q50380516:obs-fausse-urgence-01
    author: audit-stream-4-indie-b2
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-11-05"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-corpus-batch-500-part2-audit.md
    statement: "Absence de boutique rotative a compte a rebours ou d'offres ephemeres induisant une fausse urgence sur ce titre (modele a achat (premium))."
    evidence:
      - source_url: https://store.steampowered.com/app/583950/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/583950/
        quote: "Verification contradictoire [fausse-urgence] sur wikidata-q50380516 (Artifact) [NOT_OBSERVED] : critere fausse-urgence non observe (modele a achat (premium))."
  - id: wikidata-q50380516:obs-avantage-competitif-payant-01
    author: audit-stream-4-indie-b2
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: observed
    checked_at: "2026-11-05"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-corpus-batch-500-part2-audit.md
    statement: "Presence confirmee d'achats en argent reel conferant un avantage direct de puissance, d'equipement ou d'acceleration : Jeu de cartes de Valve vendu 20 $ mais obligeant à acheter des boosters de cartes aléatoires (Card Packs à 2 $), des tickets d'événements compétitifs payants (Event Tickets) ou des cartes à l'unité sur le marché Steam pour être compétitif."
    evidence:
      - source_url: https://store.steampowered.com/app/583950/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/583950/
        quote: "Verification contradictoire [avantage-competitif-payant] sur wikidata-q50380516 (Artifact) [OBSERVED] : Jeu de cartes de Valve vendu 20 $ mais obligeant à acheter des boosters de cartes aléatoires (Card Packs à 2 $), des tickets d'événements compétitifs payants (Event Tickets) ou des cartes à l'unité sur le marché Steam pour être compétitif."
  - id: wikidata-q50380516:obs-systeme-energie-01
    author: audit-stream-4-indie-b2
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-11-05"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-corpus-batch-500-part2-audit.md
    statement: "Sessions de jeu libres sans jauge d'endurance ni compteur d'energie rechargeable par microtransaction (modele a achat (premium))."
    evidence:
      - source_url: https://store.steampowered.com/app/583950/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/583950/
        quote: "Verification contradictoire [systeme-energie] sur wikidata-q50380516 (Artifact) [NOT_OBSERVED] : critere systeme-energie non observe (modele a achat (premium))."
---

# Artifact

**Artifact** est une œuvre sortie initialement en 2018, répertoriée dans l'Observatoire SavoirNexus sous l'identifiant canonique `wikidata-q50380516` (Wikidata : [Q50380516](https://www.wikidata.org/wiki/Q50380516)).

## Audit de conformité structurelle

L'audit contradictoire des six critères structurels du Palier 1 (`store-and-gameplay-review`, modèle **premium**) met en évidence **2 pratique(s) observée(s)** sur 6 :
- **[OBSERVÉ]** Coffres aléatoires / Tirages Gacha ([/patterns/coffre-aleatoire](/patterns/coffre-aleatoire)) : mécanique identifiée et documentée sur ce titre.
- **[NON OBSERVÉ]** Monnaie virtuelle intermédiaire payante ([/patterns/monnaie-intermediaire](/patterns/monnaie-intermediaire)) : aucune occurrence de cette pratique sur ce titre.
- **[NON OBSERVÉ]** Passe saisonnier expirant (Battle Pass) ([/patterns/passe-saisonnier-expirant](/patterns/passe-saisonnier-expirant)) : aucune occurrence de cette pratique sur ce titre.
- **[NON OBSERVÉ]** Fausse urgence / Boutique rotative (FOMO) ([/patterns/fausse-urgence](/patterns/fausse-urgence)) : aucune occurrence de cette pratique sur ce titre.
- **[OBSERVÉ]** Avantage compétitif ou d'accélération payant ([/patterns/avantage-competitif-payant](/patterns/avantage-competitif-payant)) : mécanique identifiée et documentée sur ce titre.
- **[NON OBSERVÉ]** Système d'énergie / Jauge d'endurance ([/patterns/systeme-energie](/patterns/systeme-energie)) : aucune occurrence de cette pratique sur ce titre.

### Synthèse factuelle de la monétisation

Jeu de cartes de Valve vendu 20 $ mais obligeant à acheter des boosters de cartes aléatoires (Card Packs à 2 $), des tickets d'événements compétitifs payants (Event Tickets) ou des cartes à l'unité sur le marché Steam pour être compétitif.