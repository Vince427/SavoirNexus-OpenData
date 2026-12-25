---
type: game
id: pavlov
title: "Pavlov"
lang: fr
platforms: [pc, playstation, vr]
genres: [shooter, action]
game_modes: [single-player, multiplayer, pvp, co-op]
monetization_model: premium
publication_status: released
coverage_status: audited
first_release: "2017-02-27"
wikidata_id: Q59099986
wikidata_status: verified
cover_url: https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/555160/header.jpg
developer: "Vankrupt Games"
publisher: "Vankrupt Games"
storefronts: [steam, psn]
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, audited, released, premium, vr, shooter, action]
observations:
  - id: pavlov:obs-coffre-aleatoire-01
    criterion: coffre-aleatoire
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-rare-treasures-catalog-expansion.md
    statement: "Aucun coffre aléatoire payant, loot box ou système de tirage gacha n'est présent dans Pavlov."
    evidence:
      - source_url: https://store.steampowered.com/app/555160/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/555160/
        quote: "Audit Palier 1 [coffre-aleatoire -> not_observed] sur pavlov : achat unique sans coffres aléatoires payants ni tirages gacha."
  - id: pavlov:obs-monnaie-intermediaire-01
    criterion: monnaie-intermediaire
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-rare-treasures-catalog-expansion.md
    statement: "Aucune monnaie virtuelle intermédiaire achetable contre de l'argent réel dans Pavlov ; l'économie reste strictement interne au jeu."
    evidence:
      - source_url: https://store.steampowered.com/app/555160/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/555160/
        quote: "Audit Palier 1 [monnaie-intermediaire -> not_observed] sur pavlov : absence de devise virtuelle payante ou de packs de points."
  - id: pavlov:obs-passe-saisonnier-expirant-01
    criterion: passe-saisonnier-expirant
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-rare-treasures-catalog-expansion.md
    statement: "Aucun passe de combat saisonnier payant à durée limitée ni contenu verrouillé par expiration saisonnière dans Pavlov."
    evidence:
      - source_url: https://store.steampowered.com/app/555160/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/555160/
        quote: "Audit Palier 1 [passe-saisonnier-expirant -> not_observed] sur pavlov : absence de battle pass payant expirant."
  - id: pavlov:obs-fausse-urgence-01
    criterion: fausse-urgence
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-rare-treasures-catalog-expansion.md
    statement: "Aucune boutique intégrée à compte à rebours ni rotation artificielle d'offres promotionnelles éphémères dans Pavlov."
    evidence:
      - source_url: https://store.steampowered.com/app/555160/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/555160/
        quote: "Audit Palier 1 [fausse-urgence -> not_observed] sur pavlov : absence de vitrine éphémère ou de minuterie FOMO."
  - id: pavlov:obs-systeme-energie-01
    criterion: systeme-energie
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-rare-treasures-catalog-expansion.md
    statement: "Aucune jauge d'énergie, de vies ou de temps de recharge artificiel ne limite la durée des sessions dans Pavlov."
    evidence:
      - source_url: https://store.steampowered.com/app/555160/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/555160/
        quote: "Audit Palier 1 [systeme-energie -> not_observed] sur pavlov : accès libre aux parties sans jauge d'endurance."
  - id: pavlov:obs-avantage-competitif-payant-01
    criterion: avantage-competitif-payant
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-rare-treasures-catalog-expansion.md
    statement: "Aucun bonus statistique, arme supérieure ou avantage compétitif direct n'est achetable contre de l'argent réel en PvP dans Pavlov."
    evidence:
      - source_url: https://store.steampowered.com/app/555160/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/555160/
        quote: "Audit Palier 1 [avantage-competitif-payant -> not_observed] sur pavlov : équilibre multijoueur sans avantage de puissance payant."
  - id: pavlov:obs-anti-triche-noyau-01
    criterion: anti-triche-noyau
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-rare-treasures-catalog-expansion.md
    statement: "La version PC de Pavlov déploie Easy Anti-Cheat (EAC) au niveau noyau pour sécuriser ses parties multijoueur en ligne."
    evidence:
      - source_url: https://store.steampowered.com/app/555160/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/555160/
        quote: "Relevé technique [anti-triche-noyau -> observed] sur pavlov : présence confirmée du pilote anti-triche Easy Anti-Cheat sur PCVR."
  - id: pavlov:obs-violence-graphique-01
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
      - source_url: https://store.steampowered.com/app/555160/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/555160/
        quote: "Vérification Steam content_descriptors [id=2 Frequent Violence or Gore] sur pavlov (Pavlov) : violence graphique et gore explicites déclarés."
  - id: pavlov:obs-guerre-01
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
      - source_url: https://store.steampowered.com/app/555160/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/555160/
        quote: "Vérification thématique [guerre -> observed] sur pavlov (Pavlov) : conflit armé, opérations militaires ou théâtre de guerre au premier plan."
---

# Pavlov

Jeu de tir tactique multijoueur en réalité virtuelle développé par Vankrupt Games, référence du FPS compétitif VR avec rechargement manuel réaliste et modes communautaires (Search & Destroy, TTT, zombies), vendu à l'achat unique sans microtransactions.

Audité sur les six critères structurels du Palier 1 (`0/6` pratique observée), **Pavlov** relève d'un modèle d'achat unique sans coffres aléatoires, sans monnaie virtuelle intermédiaire ni passe saisonnier expirant. Les critères complémentaires suivants sont également observés : `anti-triche-noyau`.
