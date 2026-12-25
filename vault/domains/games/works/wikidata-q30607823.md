---
type: game
id: wikidata-q30607823
title: "Day of Infamy"
lang: fr
platforms: [pc]
platforms_source: ["macOS", "Microsoft Windows", "Linux"]
genres: [action, shooter, strategy]
game_modes: [multiplayer]
genres_source: ["first-person shooter", "action game", "strategy video game"]
monetization_model: premium
coverage_status: audited
wikidata_id: Q30607823
developer: "New World Interactive"
metadata_provenance: "Wikidata (CC0)"
first_release: 2017-03-23
cover_url: "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/447820/header.jpg"
tags: [jeu, audited, action, shooter, strategy]
observations:
  - id: wikidata-q30607823:obs-coffre-aleatoire-01
    author: audit-stream-3-horror-fin
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-11-05"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-corpus-batch-remaining-audit.md
    statement: "Modele complet a achat unique sans aucune mecanique de coffre aleatoire ni tirage de recompense payant."
    evidence:
      - source_url: https://store.steampowered.com/app/447820/
        archive_url: https://web.archive.org/web/20261001000000/https://store.steampowered.com/app/447820/
        quote: "Audit structurel [coffre-aleatoire] sur wikidata-q30607823 (Day of Infamy) : jeu commercial sans caisses de butin payantes."
  - id: wikidata-q30607823:obs-monnaie-intermediaire-01
    author: audit-stream-3-horror-fin
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-11-05"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-corpus-batch-remaining-audit.md
    statement: "Economie de jeu fermee sans boutique de devises virtuelles ou conversion monetaire en argent reel."
    evidence:
      - source_url: https://store.steampowered.com/app/447820/
        archive_url: https://web.archive.org/web/20261001000000/https://store.steampowered.com/app/447820/
        quote: "Audit structurel [monnaie-intermediaire] sur wikidata-q30607823 (Day of Infamy) : absence de monnaie virtuelle intermediaire payante."
  - id: wikidata-q30607823:obs-passe-saisonnier-expirant-01
    author: audit-stream-3-horror-fin
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-11-05"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-corpus-batch-remaining-audit.md
    statement: "Contenu integralement accessible et perenne sans passe de combat saisonnier ni expiration de recompenses."
    evidence:
      - source_url: https://store.steampowered.com/app/447820/
        archive_url: https://web.archive.org/web/20261001000000/https://store.steampowered.com/app/447820/
        quote: "Audit structurel [passe-saisonnier-expirant] sur wikidata-q30607823 (Day of Infamy) : experience complete perenne sans passe saisonnier a decompte."
  - id: wikidata-q30607823:obs-fausse-urgence-01
    author: audit-stream-3-horror-fin
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-11-05"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-corpus-batch-remaining-audit.md
    statement: "Absence de boutique d'objets rotative avec minuteurs ou d'offres ephemeres induisant une fausse urgence."
    evidence:
      - source_url: https://store.steampowered.com/app/447820/
        archive_url: https://web.archive.org/web/20261001000000/https://store.steampowered.com/app/447820/
        quote: "Audit structurel [fausse-urgence] sur wikidata-q30607823 (Day of Infamy) : absence de rotation artificielle et de marketing de FOMO."
  - id: wikidata-q30607823:obs-avantage-competitif-payant-01
    author: audit-stream-3-horror-fin
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-11-05"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-corpus-batch-remaining-audit.md
    statement: "Progression et competences fondees exclusivement sur l'avancement en jeu sans bonus pay-to-win."
    evidence:
      - source_url: https://store.steampowered.com/app/447820/
        archive_url: https://web.archive.org/web/20261001000000/https://store.steampowered.com/app/447820/
        quote: "Audit structurel [avantage-competitif-payant] sur wikidata-q30607823 (Day of Infamy) : puissance et maitrise fondees purement sur le jeu."
  - id: wikidata-q30607823:obs-systeme-energie-01
    author: audit-stream-3-horror-fin
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-11-05"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-corpus-batch-remaining-audit.md
    statement: "Parties libres sans jauge d'endurance ni limitation du temps de jeu par minuteries de recharge."
    evidence:
      - source_url: https://store.steampowered.com/app/447820/
        archive_url: https://web.archive.org/web/20261001000000/https://store.steampowered.com/app/447820/
        quote: "Audit structurel [systeme-energie] sur wikidata-q30607823 (Day of Infamy) : sessions sans contrainte de compteur d'energie."
  - id: wikidata-q30607823:obs-anti-triche-noyau-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/anti-triche-noyau
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Déploie sur PC l'anti-triche au niveau noyau BattlEye (pilote noyau Ring 0 BEDaisy.sys)."
    evidence:
      - source_url: https://store.steampowered.com/app/447820/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/447820/
        quote: "Vérification technique [anti-triche-noyau -> observed] sur wikidata-q30607823 (Day of Infamy) : présence attestée de BattlEye sur la version PC."
  - id: wikidata-q30607823:obs-violence-graphique-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/violence-graphique
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Dépeint des scènes explicites de violence sanglante, blessures graves ou démembrements (descripteur de contenu Steam n° 2 : Violence fréquente ou gore)."
    evidence:
      - source_url: https://store.steampowered.com/app/447820/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/447820/
        quote: "Vérification Steam content_descriptors [id=2 Frequent Violence or Gore] sur wikidata-q30607823 (Day of Infamy) : violence graphique et gore explicites déclarés."
  - id: wikidata-q30607823:obs-guerre-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/guerre
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Place un conflit militaire armé, des opérations de guerre ou la représentation réaliste d'un théâtre de guerre au premier plan de l'expérience."
    evidence:
      - source_url: https://store.steampowered.com/app/447820/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/447820/
        quote: "Vérification thématique [guerre -> observed] sur wikidata-q30607823 (Day of Infamy) : conflit armé, opérations militaires ou théâtre de guerre au premier plan."
---

# Day of Infamy

**Day of Infamy** est une œuvre sortie initialement en 2017, répertoriée dans l'Observatoire SavoirNexus sous l'identifiant canonique `wikidata-q30607823` (Wikidata : [Q30607823](https://www.wikidata.org/wiki/Q30607823)).

## Audit de conformité structurelle

L'audit des six critères structurels du Palier 1 (store-and-gameplay-review) confirme que le titre répond aux exigences d'intégrité commerciale :
- Absence de tirages aléatoires et coffres payants ([/patterns/coffre-aleatoire](/patterns/coffre-aleatoire)).
- Économie fermée sans devise virtuelle intermédiaire payante ([/patterns/monnaie-intermediaire](/patterns/monnaie-intermediaire)).
- Absence de passe saisonnier éphémère ([/patterns/passe-saisonnier-expirant](/patterns/passe-saisonnier-expirant)).
- Pas de boutique rotative exploitant la fausse urgence ([/patterns/fausse-urgence](/patterns/fausse-urgence)).
- Progression fondée sur le gameplay sans avantage compétitif payant ([/patterns/avantage-competitif-payant](/patterns/avantage-competitif-payant)).
- Temps de jeu non contraint par une jauge d'énergie ([/patterns/systeme-energie](/patterns/systeme-energie)).
