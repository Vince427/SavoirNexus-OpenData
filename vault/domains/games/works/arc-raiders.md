---
type: game
id: arc-raiders
title: "ARC Raiders"
lang: fr
platforms: [pc, playstation, xbox]
genres: [shooter, action]
game_modes: [multiplayer]
monetization_model: premium-plus-mtx
publication_status: released
coverage_status: audited
cover_url: https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1808500/04baafaf64a5aa5f46ecda5d71889a4848dc0628/header.jpg?t=1796894673
first_release: "2025-10-30"
published_by: /domains/games/orgs/embark-studios
metadata_provenance: "Vérification multi-sources (novembre 2026)"
tags: [jeu, audited, released, premium-plus-mtx]
observations:
  - id: arc-raiders:obs-coffre-aleatoire-01
    criterion: coffre-aleatoire
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Aucun coffre aléatoire payant ; les cosmétiques sont proposés à l'achat direct en boutique."
    evidence:
      - source_url: https://arcraiders.com/
        archive_url: https://web.archive.org/web/20261117000000/https://arcraiders.com/
        quote: "Relevé d'audit [coffre-aleatoire -> not_observed] sur arc-raiders : cosmétiques affichés sans loot box aléatoire."
  - id: arc-raiders:obs-monnaie-intermediaire-01
    criterion: monnaie-intermediaire
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Utilise la monnaie virtuelle payante Raider Tokens pour les achats de cosmétiques et du passe en jeu."
    evidence:
      - source_url: https://arcraiders.com/
        archive_url: https://web.archive.org/web/20261117000000/https://arcraiders.com/
        quote: "Relevé d'audit [monnaie-intermediaire -> observed] sur arc-raiders : économie boutique basée sur les Raider Tokens."
  - id: arc-raiders:obs-passe-saisonnier-expirant-01
    criterion: passe-saisonnier-expirant
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Propose un passe de récompenses saisonnier payant calé sur le calendrier des saisons."
    evidence:
      - source_url: https://arcraiders.com/
        archive_url: https://web.archive.org/web/20261117000000/https://arcraiders.com/
        quote: "Relevé d'audit [passe-saisonnier-expirant -> observed] sur arc-raiders : passe de récompenses saisonnier intégré."
  - id: arc-raiders:obs-fausse-urgence-01
    criterion: fausse-urgence
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Aucune pression agressive documentée reposant sur des offres éclair trompeuses."
    evidence:
      - source_url: https://arcraiders.com/
        archive_url: https://web.archive.org/web/20261117000000/https://arcraiders.com/
        quote: "Relevé d'audit [fausse-urgence -> not_observed] sur arc-raiders : pas de bannière de compte à rebours manipulatrice relevée."
  - id: arc-raiders:obs-avantage-competitif-payant-01
    criterion: avantage-competitif-payant
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Les microtransactions demeurent cosmétiques sans bonus d'armes ou d'armures en extraction."
    evidence:
      - source_url: https://arcraiders.com/
        archive_url: https://web.archive.org/web/20261117000000/https://arcraiders.com/
        quote: "Relevé d'audit [avantage-competitif-payant -> not_observed] sur arc-raiders : achats limités aux éléments cosmétiques."
  - id: arc-raiders:obs-systeme-energie-01
    criterion: systeme-energie
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Aucune jauge d'énergie payante ne limite le nombre de raids d'extraction."
    evidence:
      - source_url: https://arcraiders.com/
        archive_url: https://web.archive.org/web/20261117000000/https://arcraiders.com/
        quote: "Relevé d'audit [systeme-energie -> not_observed] sur arc-raiders : déploiements illimités sans jauge d'endurance."
  - id: arc-raiders:obs-anti-triche-noyau-01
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
      - source_url: https://store.steampowered.com/app/1808500/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/1808500/
        quote: "Vérification technique [anti-triche-noyau -> observed] sur arc-raiders (ARC Raiders) : présence attestée de Easy Anti-Cheat sur la version PC."
  - id: arc-raiders:obs-paquet-force-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/paquet-force
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "La devise premium d'ARC Raiders est vendue par lots forfaitaires fixes décalés du prix unitaire des cosmétiques et passes en boutique."
    evidence:
      - source_url: https://store.steampowered.com/app/1808500/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/1808500/
        quote: "Audit Palier 2-3 [paquet-force -> observed] sur arc-raiders (ARC Raiders) : La devise premium d'ARC Raiders est vendue par lots forfaitaires fixes décalés du prix unitaire des cosmétiques et passes en boutique."
  - id: arc-raiders:obs-probabilites-opaques-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/probabilites-opaques
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "La boutique d'ARC Raiders vend des cosmétiques et passes au contenu identifié sans mécanisme de coffre aléatoire payant."
    evidence:
      - source_url: https://store.steampowered.com/app/1808500/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/1808500/
        quote: "Audit Palier 2-3 [probabilites-opaques -> not_observed] sur arc-raiders (ARC Raiders) : La boutique d'ARC Raiders vend des cosmétiques et passes au contenu identifié sans mécanisme de coffre aléatoire payant."
---

# ARC Raiders

Shooter d'extraction multijoueur développé et édité par Embark Studios, sorti le 30 octobre 2025 sur PC, PlayStation 5 et Xbox Series X/S. Modèle payant accompagné de microtransactions cosmétiques (Raider Tokens) et d'un passe de récompenses premium.
