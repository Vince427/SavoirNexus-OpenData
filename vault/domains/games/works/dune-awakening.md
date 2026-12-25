---
type: game
id: dune-awakening
title: "Dune: Awakening"
lang: fr
platforms: [pc, playstation, xbox]
genres: [survival, mmo, action]
game_modes: [single-player, multiplayer]
monetization_model: premium-plus-mtx
publication_status: released
coverage_status: audited
cover_url: https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1172710/c74fb3793fe59a5f11f71aeb3776c20875c8f1a5/header.jpg?t=1797868535
first_release: "2025-06-10"
published_by: /domains/games/orgs/funcom
metadata_provenance: "Vérification multi-sources (novembre 2026)"
tags: [jeu, audited, released, premium-plus-mtx]
observations:
  - id: dune-awakening:obs-coffre-aleatoire-01
    criterion: coffre-aleatoire
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Aucun coffre aléatoire payant ; les éditions et extensions vendent du contenu connu d'avance."
    evidence:
      - source_url: https://duneawakening.com/
        archive_url: https://web.archive.org/web/20261117000000/https://duneawakening.com/
        quote: "Relevé d'audit [coffre-aleatoire -> not_observed] sur dune-awakening : pas de mécanisme gacha ou loot box payante."
  - id: dune-awakening:obs-monnaie-intermediaire-01
    criterion: monnaie-intermediaire
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Achat initial et packs additionnels facturés directement en devise réelle sans monnaie intermédiaire opaque."
    evidence:
      - source_url: https://duneawakening.com/
        archive_url: https://web.archive.org/web/20261117000000/https://duneawakening.com/
        quote: "Relevé d'audit [monnaie-intermediaire -> not_observed] sur dune-awakening : vente directe de DLC sans packs de devise cachant les coûts."
  - id: dune-awakening:obs-passe-saisonnier-expirant-01
    criterion: passe-saisonnier-expirant
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Aucun passe de combat mensuel expirant retirant les récompenses après clôture."
    evidence:
      - source_url: https://duneawakening.com/
        archive_url: https://web.archive.org/web/20261117000000/https://duneawakening.com/
        quote: "Relevé d'audit [passe-saisonnier-expirant -> not_observed] sur dune-awakening : pas de battle pass expirant payant."
  - id: dune-awakening:obs-fausse-urgence-01
    criterion: fausse-urgence
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Aucune rotation à rebours pressante en boutique intégrée."
    evidence:
      - source_url: https://duneawakening.com/
        archive_url: https://web.archive.org/web/20261117000000/https://duneawakening.com/
        quote: "Relevé d'audit [fausse-urgence -> not_observed] sur dune-awakening : absence de compteurs FOMO en boutique."
  - id: dune-awakening:obs-avantage-competitif-payant-01
    criterion: avantage-competitif-payant
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Les packs additionnels restent strictement cosmétiques ou narratifs sans bonus d'équipement PvP."
    evidence:
      - source_url: https://duneawakening.com/
        archive_url: https://web.archive.org/web/20261117000000/https://duneawakening.com/
        quote: "Relevé d'audit [avantage-competitif-payant -> not_observed] sur dune-awakening : cosmétiques et extensions sans puissance payante."
  - id: dune-awakening:obs-systeme-energie-01
    criterion: systeme-energie
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Aucune jauge d'énergie payante ne limite le temps de jeu sur les serveurs."
    evidence:
      - source_url: https://duneawakening.com/
        archive_url: https://web.archive.org/web/20261117000000/https://duneawakening.com/
        quote: "Relevé d'audit [systeme-energie -> not_observed] sur dune-awakening : accès illimité sans recharge payante."
  - id: dune-awakening:obs-anti-triche-noyau-01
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
      - source_url: https://store.steampowered.com/app/1172710/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/1172710/
        quote: "Vérification technique [anti-triche-noyau -> observed] sur dune-awakening (Dune: Awakening) : présence attestée de BattlEye sur la version PC."
---

# Dune: Awakening

Jeu de survie multijoueur en monde ouvert développé et édité par Funcom, sorti le 10 juin 2025 sur PC et le 22 septembre 2026 sur PlayStation 5 et Xbox Series X/S. Vendu en achat initial avec éditions supérieures et packs cosmétiques optionnels.
