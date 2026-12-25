---
type: game
id: darkest-dungeon
title: "Darkest Dungeon"
lang: fr
platforms: [pc, playstation, xbox, nintendo-switch, ios]
genres: [rpg, strategy, roguelike]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2016-01-19
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/262060/header.jpg
published_by: /domains/games/orgs/red-hook-studios
wikidata_id: Q16259048
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium, rpg, strategy, roguelike]
observations:
  - id: darkest-dungeon:obs-coffre-aleatoire-01
    author: audit-indies-batch1
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-indies-batch1-gameplay-audit.md
    statement: "Les coffres verrouillés et curiosités (sarcophages, autels) nécessitent des clés ou objets de provisions (eau bénite, herbes) pour livrer leur butin lors des expéditions. Zéro coffre payant."
    evidence:
      - source_url: https://store.steampowered.com/app/262060/Darkest_Dungeon/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/262060/Darkest_Dungeon/
        quote: "Audit structurel [coffre-aleatoire] sur darkest-dungeon : achat unique premium sans caisses de butin aléatoires ni tirages payants."
  - id: darkest-dungeon:obs-monnaie-intermediaire-01
    author: audit-indies-batch1
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-indies-batch1-gameplay-audit.md
    statement: "L'or et les legs (bustes, portraits, actes, blasons) servent à améliorer les bâtiments du Hameau (Sanitarium, Guilde, Forgeron) et s'acquièrent uniquement au combat. Aucune vente de devises contre de l'argent réel."
    evidence:
      - source_url: https://store.steampowered.com/app/262060/Darkest_Dungeon/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/262060/Darkest_Dungeon/
        quote: "Audit structurel [monnaie-intermediaire] sur darkest-dungeon : économie strictement interne au gameplay sans vente de devises virtuelles."
  - id: darkest-dungeon:obs-passe-saisonnier-expirant-01
    author: audit-indies-batch1
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-indies-batch1-gameplay-audit.md
    statement: "Extensions traditionnelles permanentes (The Crimson Court, The Color of Madness) et DLC multijoueur « The Butcher's Circus » gratuit sans passe de combat."
    evidence:
      - source_url: https://store.steampowered.com/app/262060/Darkest_Dungeon/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/262060/Darkest_Dungeon/
        quote: "Audit structurel [passe-saisonnier-expirant] sur darkest-dungeon : contenu intégralement pérenne sans passe saisonnier expirant."
  - id: darkest-dungeon:obs-fausse-urgence-01
    author: audit-indies-batch1
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-indies-batch1-gameplay-audit.md
    statement: "Les semaines en jeu avancent uniquement lorsqu'une quête est entreprise ; aucune contrainte d'urgence en temps réel."
    evidence:
      - source_url: https://store.steampowered.com/app/262060/Darkest_Dungeon/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/262060/Darkest_Dungeon/
        quote: "Audit structurel [fausse-urgence] sur darkest-dungeon : absence de boutique éphémère ou de compte à rebours promotionnel."
  - id: darkest-dungeon:obs-avantage-competitif-payant-01
    author: audit-indies-batch1
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-indies-batch1-gameplay-audit.md
    statement: "Gestion impitoyable de la folie et du stress sans aucun passe-droit payant pour ressusciter ou soigner instantanément un héros."
    evidence:
      - source_url: https://store.steampowered.com/app/262060/Darkest_Dungeon/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/262060/Darkest_Dungeon/
        quote: "Audit structurel [avantage-competitif-payant] sur darkest-dungeon : progression fondée uniquement sur le jeu sans avantage achetable."
  - id: darkest-dungeon:obs-systeme-energie-01
    author: audit-indies-batch1
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-indies-batch1-gameplay-audit.md
    statement: "La torche en donjon est une mécanique d'ambiance et de prise de risque ; aucune limitation d'accès aux expéditions."
    evidence:
      - source_url: https://store.steampowered.com/app/262060/Darkest_Dungeon/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/262060/Darkest_Dungeon/
        quote: "Audit structurel [systeme-energie] sur darkest-dungeon : accès continu aux parties sans système de vies ou d'énergie payant."

  - id: darkest-dungeon:obs-religion-centrale-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/religion-centrale
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Intègre la foi zélée, la flagellation, l'abbaye et les cultes fanatiques au cœur de sa gestion psychologique et de ses ennemis."
    evidence:
      - source_url: https://store.steampowered.com/app/262060/Darkest_Dungeon/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/262060/Darkest_Dungeon/
        quote: "Vérification thématique [religion-centrale -> observed] sur darkest-dungeon (Darkest Dungeon) : Intègre la foi zélée, la flagellation, l'abbaye et les cultes fanatiques au cœur de sa gestion psychologique et de ses ennemis."
---

# Darkest Dungeon

RPG roguelike gothique impitoyable axé sur le stress psychologique des aventuriers.
