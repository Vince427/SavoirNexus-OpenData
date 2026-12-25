---
type: game
id: wikidata-q581039
title: "Star Citizen"
lang: fr
platforms: [pc]
genres: [mmo, shooter, simulation]
game_modes: [multiplayer, mmo]
monetization_model: premium-plus-mtx
publication_status: early-access
coverage_status: audited
wikidata_id: Q581039
developer: "Cloud Imperium Games"
metadata_provenance: "Wikidata (CC0)"
first_release: 2013-08-29
cover_url: https://upload.wikimedia.org/wikipedia/en/9/91/Star_Citizen_logo.png
tags: [jeu, audited, early-access, mmo, shooter, simulation]
observations:
  - id: wikidata-q581039:obs-coffre-aleatoire-01
    criterion: coffre-aleatoire
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-wikidata-nodate-batch-audit.md
    statement: "Les vaisseaux, véhicules et équipements du Pledge Store RSI sont achetés individuellement et connus d'avance plutôt que par loot boxes aléatoires payantes."
    evidence:
      - source_url: https://robertsspaceindustries.com/star-citizen
        archive_url: https://web.archive.org/web/20261224000000/https://robertsspaceindustries.com/star-citizen
        quote: "Relevé d'audit [coffre-aleatoire -> not_observed] sur wikidata-q581039 : ventes directes de vaisseaux sur le Pledge Store sans tirage aléatoire."
  - id: wikidata-q581039:obs-monnaie-intermediaire-01
    criterion: monnaie-intermediaire
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-wikidata-nodate-batch-audit.md
    statement: "Commercialise des packs de devise virtuelle en jeu (UEC) et utilise des Store Credits pour la conversion des vaisseaux en boutique."
    evidence:
      - source_url: https://robertsspaceindustries.com/star-citizen
        archive_url: https://web.archive.org/web/20261224000000/https://robertsspaceindustries.com/star-citizen
        quote: "Relevé d'audit [monnaie-intermediaire -> observed] sur wikidata-q581039 : vente de lots de devise UEC et système de Store Credits."
  - id: wikidata-q581039:obs-passe-saisonnier-expirant-01
    criterion: passe-saisonnier-expirant
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-wikidata-nodate-batch-audit.md
    statement: "Aucun passe de combat saisonnier expirant à paliers chronométrés."
    evidence:
      - source_url: https://robertsspaceindustries.com/star-citizen
        archive_url: https://web.archive.org/web/20261224000000/https://robertsspaceindustries.com/star-citizen
        quote: "Relevé d'audit [passe-saisonnier-expirant -> not_observed] sur wikidata-q581039 : absence de passe saisonnier expirant."
  - id: wikidata-q581039:obs-fausse-urgence-01
    criterion: fausse-urgence
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-wikidata-nodate-batch-audit.md
    statement: "Ventes événementielles limitées dans le temps (IAE, Invictus) et vaisseaux capitaux à stock volontairement contingenté (« hull-limited ») créant une pénurie artificielle."
    evidence:
      - source_url: https://robertsspaceindustries.com/star-citizen
        archive_url: https://web.archive.org/web/20261224000000/https://robertsspaceindustries.com/star-citizen
        quote: "Relevé d'audit [fausse-urgence -> observed] sur wikidata-q581039 : fenêtres de vente temporaires et stocks numérisés contingentés."
  - id: wikidata-q581039:obs-avantage-competitif-payant-01
    criterion: avantage-competitif-payant
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-wikidata-nodate-batch-audit.md
    statement: "Permet d'acheter en argent réel des vaisseaux de combat lourds, cargos et capitaux ainsi que des UEC procurant un avantage immédiat en jeu persistant."
    evidence:
      - source_url: https://robertsspaceindustries.com/star-citizen
        archive_url: https://web.archive.org/web/20261224000000/https://robertsspaceindustries.com/star-citizen
        quote: "Relevé d'audit [avantage-competitif-payant -> observed] sur wikidata-q581039 : acquisition payante directe de vaisseaux et UEC sur le Pledge Store."
  - id: wikidata-q581039:obs-systeme-energie-01
    criterion: systeme-energie
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-wikidata-nodate-batch-audit.md
    statement: "Aucune jauge d'énergie payante ne limite le temps de connexion ou le nombre de missions."
    evidence:
      - source_url: https://robertsspaceindustries.com/star-citizen
        archive_url: https://web.archive.org/web/20261224000000/https://robertsspaceindustries.com/star-citizen
        quote: "Relevé d'audit [systeme-energie -> not_observed] sur wikidata-q581039 : sessions libres sans compteur d'endurance."
  - id: wikidata-q581039:obs-anti-triche-noyau-01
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
      - source_url: https://areweanticheatyet.com/game/star-citizen
        archive_url: https://web.archive.org/web/20261224000000/https://areweanticheatyet.com/game/star-citizen
        quote: "Vérification technique [anti-triche-noyau -> observed] sur wikidata-q581039 (Star Citizen) : présence attestée de Easy Anti-Cheat sur la version PC."
---

# Star Citizen

Simulateur spatial MMO développé par Cloud Imperium Games en accès anticipé alpha continu depuis août 2013, financé par le Pledge Store RSI (vente de vaisseaux et crédits UEC).
