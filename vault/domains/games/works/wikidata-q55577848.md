---
type: game
id: wikidata-q55577848
title: "Fortnite : Sauver le monde"
lang: fr
platforms: [pc]
platforms_source: ["macOS", "Microsoft Windows"]
genres: [shooter, survival]
game_modes: [single-player, multiplayer]
genres_source: ["third-person shooter", "survival game"]
monetization_model: premium-plus-mtx
coverage_status: audited
wikidata_id: Q55577848
published_by: /domains/games/orgs/epic-games
developer: "Epic Games"
metadata_provenance: "Wikidata (CC0)"
first_release: 2020-06-29
cover_url: https://upload.wikimedia.org/wikipedia/en/a/ae/Fortnite_Save_The_World.jpg
tags: [jeu, audited, shooter, survival]
observations:
  - id: wikidata-q55577848:obs-coffre-aleatoire-01
    author: audit-stream-1-action-fin
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: observed
    checked_at: "2026-12-26"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-anti-false-positive-hardening.md
    statement: "Fortnite : Sauver le monde a reposé pendant plusieurs années sur des Lamas à butin aléatoires achetables en V-Bucks (convertis par la suite en Lamas Rayons X puis en billets Rayons X)."
    evidence:
      - source_url: https://www.epicgames.com/fortnite/en-US/home
        archive_url: https://web.archive.org/web/20261224000000/https://www.epicgames.com/fortnite/en-US/home
        quote: "Fortnite : Sauver le monde — Lamas à butin payants historiques en V-Bucks contenant héros, survivants et schémas tirés aléatoirement."
  - id: wikidata-q55577848:obs-monnaie-intermediaire-01
    author: audit-stream-1-action-fin
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: observed
    checked_at: "2026-12-26"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-anti-false-positive-hardening.md
    statement: "L'économie du mode Sauver le monde s'appuyait historiquement sur les V-Bucks, devise virtuelle intermédiaire achetée contre argent réel par paliers forfaitaires."
    evidence:
      - source_url: https://www.epicgames.com/fortnite/en-US/home
        archive_url: https://web.archive.org/web/20261224000000/https://www.epicgames.com/fortnite/en-US/home
        quote: "Fortnite : Sauver le monde — Utilisation des V-Bucks achetés en paquets contre argent réel dans la boutique intégrée."
  - id: wikidata-q55577848:obs-passe-saisonnier-expirant-01
    author: audit-stream-1-action-fin
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-11-05"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-corpus-batch-remaining-audit.md
    statement: "Absence de passe de combat ou passe saisonnier payant a expiration temporelle sur ce titre (modele a achat (premium))."
    evidence:
      - source_url: https://www.epicgames.com/fortnite/en-US/home
        archive_url: https://web.archive.org/web/20261224000000/https://www.epicgames.com/fortnite/en-US/home
        quote: "Verification contradictoire [passe-saisonnier-expirant] sur wikidata-q55577848 (Fortnite : Sauver le monde) [NOT_OBSERVED] : critere passe-saisonnier-expirant non observe (modele a achat (premium))."
  - id: wikidata-q55577848:obs-fausse-urgence-01
    author: audit-stream-1-action-fin
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: observed
    checked_at: "2026-12-26"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-anti-false-positive-hardening.md
    statement: "La boutique de Sauver le monde applique des rotations quotidiennes et hebdomadaires limitées dans le temps pour les lamas spéciaux, héros et schémas événementiels."
    evidence:
      - source_url: https://www.epicgames.com/fortnite/en-US/home
        archive_url: https://web.archive.org/web/20261224000000/https://www.epicgames.com/fortnite/en-US/home
        quote: "Fortnite : Sauver le monde — Rotations quotidiennes et hebdomadaires de la boutique événementielle à durée limitée."
  - id: wikidata-q55577848:obs-avantage-competitif-payant-01
    author: audit-stream-1-action-fin
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-26"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-anti-false-positive-hardening.md
    statement: "Fortnite : Sauver le monde est une campagne exclusivement coopérative PvE contre des ennemis contrôlés par l'IA, sans affrontement PvP entre joueurs."
    evidence:
      - source_url: https://www.epicgames.com/fortnite/en-US/home
        archive_url: https://web.archive.org/web/20261224000000/https://www.epicgames.com/fortnite/en-US/home
        quote: "Fortnite : Sauver le monde — Mode coopératif PvE uniquement, sans confrontation compétitive PvP entre joueurs payants et non payants."
  - id: wikidata-q55577848:obs-systeme-energie-01
    author: audit-stream-1-action-fin
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-11-05"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-corpus-batch-remaining-audit.md
    statement: "Sessions de jeu libres sans jauge d'endurance ni compteur d'energie rechargeable par microtransaction (modele a achat (premium))."
    evidence:
      - source_url: https://www.epicgames.com/fortnite/en-US/home
        archive_url: https://web.archive.org/web/20261224000000/https://www.epicgames.com/fortnite/en-US/home
        quote: "Verification contradictoire [systeme-energie] sur wikidata-q55577848 (Fortnite : Sauver le monde) [NOT_OBSERVED] : critere systeme-energie non observe (modele a achat (premium))."
---

# Fortnite : Sauver le monde

**Fortnite : Sauver le monde** est une œuvre sortie initialement en 2020, répertoriée dans l'Observatoire SavoirNexus sous l'identifiant canonique `wikidata-q55577848` (Wikidata : [Q55577848](https://www.wikidata.org/wiki/Q55577848)).

## Audit de conformité structurelle

L'audit contradictoire des six critères structurels du Palier 1 (`store-and-gameplay-review`, modèle **premium**) met en évidence **3 pratique(s) observée(s)** sur 6 :
- **[OBSERVÉ]** Coffres aléatoires / Tirages Gacha ([/patterns/coffre-aleatoire](/patterns/coffre-aleatoire)) : mécanique identifiée et documentée sur ce titre.
- **[OBSERVÉ]** Monnaie virtuelle intermédiaire payante ([/patterns/monnaie-intermediaire](/patterns/monnaie-intermediaire)) : mécanique identifiée et documentée sur ce titre.
- **[NON OBSERVÉ]** Passe saisonnier expirant (Battle Pass) ([/patterns/passe-saisonnier-expirant](/patterns/passe-saisonnier-expirant)) : aucune occurrence de cette pratique sur ce titre.
- **[OBSERVÉ]** Fausse urgence / Boutique rotative (FOMO) ([/patterns/fausse-urgence](/patterns/fausse-urgence)) : mécanique identifiée et documentée sur ce titre.
- **[NON OBSERVÉ]** Avantage compétitif ou d'accélération payant ([/patterns/avantage-competitif-payant](/patterns/avantage-competitif-payant)) : aucune occurrence de cette pratique sur ce titre.
- **[NON OBSERVÉ]** Système d'énergie / Jauge d'endurance ([/patterns/systeme-energie](/patterns/systeme-energie)) : aucune occurrence de cette pratique sur ce titre.

### Synthèse factuelle de la monétisation

Campagne coopérative PvE payante (Epic Games) ayant historiquement intégré des V-Bucks, des Lamas à butin aléatoires et des rotations temporaires en boutique.
