---
type: game
id: rimworld
title: "RimWorld"
lang: fr
platforms: [pc, playstation, xbox]
genres: [simulation, strategy]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2018-10-17
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/294100/header.jpg
published_by: /domains/games/orgs/ludeon-studios
wikidata_id: Q19581568
developer: "Ludeon Studios"
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium, simulation, strategy]
observations:
  - id: rimworld:obs-coffre-aleatoire-01
    author: audit-indies-batch1
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-indies-batch1-gameplay-audit.md
    statement: "Les récompenses de quêtes et le commerce avec les caravanes dépendent de la simulation et du conteur IA (Cassandra, Phoebe, Randy). Zéro tirage de coffre payant."
    evidence:
      - source_url: https://store.steampowered.com/app/294100/RimWorld/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/294100/RimWorld/
        quote: "Audit structurel [coffre-aleatoire] sur rimworld : achat unique premium sans caisses de butin aléatoires ni tirages payants."
  - id: rimworld:obs-monnaie-intermediaire-01
    author: audit-indies-batch1
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-indies-batch1-gameplay-audit.md
    statement: "L'argent (silver) est une marchandise matérielle stockable dans les réserves de la colonie, échangée au poids contre d'autres biens. Aucun achat intégré."
    evidence:
      - source_url: https://store.steampowered.com/app/294100/RimWorld/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/294100/RimWorld/
        quote: "Audit structurel [monnaie-intermediaire] sur rimworld : économie strictement interne au gameplay sans vente de devises virtuelles."
  - id: rimworld:obs-passe-saisonnier-expirant-01
    author: audit-indies-batch1
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-indies-batch1-gameplay-audit.md
    statement: "Les extensions majeures (Royalty, Ideology, Biotech, Anomaly) sont des modules de jeu traditionnels permanents. Zéro passe saisonnier."
    evidence:
      - source_url: https://store.steampowered.com/app/294100/RimWorld/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/294100/RimWorld/
        quote: "Audit structurel [passe-saisonnier-expirant] sur rimworld : contenu intégralement pérenne sans passe saisonnier expirant."
  - id: rimworld:obs-fausse-urgence-01
    author: audit-indies-batch1
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-indies-batch1-gameplay-audit.md
    statement: "Aucune boutique cosmétique ou artifice promotionnel éphémère."
    evidence:
      - source_url: https://store.steampowered.com/app/294100/RimWorld/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/294100/RimWorld/
        quote: "Audit structurel [fausse-urgence] sur rimworld : absence de boutique éphémère ou de compte à rebours promotionnel."
  - id: rimworld:obs-avantage-competitif-payant-01
    author: audit-indies-batch1
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-indies-batch1-gameplay-audit.md
    statement: "Simulation solo intégrale ; prise en charge native et gratuite du modding Steam Workshop."
    evidence:
      - source_url: https://store.steampowered.com/app/294100/RimWorld/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/294100/RimWorld/
        quote: "Audit structurel [avantage-competitif-payant] sur rimworld : progression fondée uniquement sur le jeu sans avantage achetable."
  - id: rimworld:obs-systeme-energie-01
    author: audit-indies-batch1
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-indies-batch1-gameplay-audit.md
    statement: "Aucune restriction temporelle ou jauge d'endurance imposée au joueur."
    evidence:
      - source_url: https://store.steampowered.com/app/294100/RimWorld/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/294100/RimWorld/
        quote: "Audit structurel [systeme-energie] sur rimworld : accès continu aux parties sans système de vies ou d'énergie payant."

---

# RimWorld

Simulateur de colonie spatiale généré par une IA conteuse d'histoires par Ludeon Studios.
