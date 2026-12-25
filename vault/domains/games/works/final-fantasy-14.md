---
type: game
id: final-fantasy-14
title: "Final Fantasy XIV"
lang: fr
platforms: [pc, playstation, xbox]
genres: [rpg, mmo]
game_modes: [multiplayer, co-op]
monetization_model: subscription
coverage_status: audited
first_release: 2013-08-27
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/39210/header.jpg
published_by: /domains/games/orgs/square-enix
wikidata_id: Q868389
developer: "Square Enix"
metadata_provenance: "Wikidata (CC0)"
aliases:
  - "FFXIV"
  - "FF14"
tags: [jeu, subscription, rpg, mmo]
observations:
  - id: final-fantasy-14:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Final Fantasy XIV."
    evidence:
      - source_url: https://store.steampowered.com/app/39210/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/39210/
        quote: "Vérification Steam Storefront API (AppID 39210) [coffre-aleatoire -> not_observed] sur final-fantasy-14 (Final Fantasy XIV) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: final-fantasy-14:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Final Fantasy XIV."
    evidence:
      - source_url: https://store.steampowered.com/app/39210/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/39210/
        quote: "Vérification Steam Storefront API (AppID 39210) [monnaie-intermediaire -> not_observed] sur final-fantasy-14 (Final Fantasy XIV) : absence de devise virtuelle payante en paquets."
  - id: final-fantasy-14:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Final Fantasy XIV."
    evidence:
      - source_url: https://store.steampowered.com/app/39210/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/39210/
        quote: "Vérification Steam Storefront API (AppID 39210) [passe-saisonnier-expirant -> not_observed] sur final-fantasy-14 (Final Fantasy XIV) : aucun battle pass expirant payant."
  - id: final-fantasy-14:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Final Fantasy XIV."
    evidence:
      - source_url: https://store.steampowered.com/app/39210/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/39210/
        quote: "Vérification Steam Storefront API (AppID 39210) [fausse-urgence -> not_observed] sur final-fantasy-14 (Final Fantasy XIV) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: final-fantasy-14:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Final Fantasy XIV."
    evidence:
      - source_url: https://store.steampowered.com/app/39210/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/39210/
        quote: "Vérification Steam Storefront API (AppID 39210) [avantage-competitif-payant -> not_observed] sur final-fantasy-14 (Final Fantasy XIV) : équité de progression sans avantage pay-to-win."
  - id: final-fantasy-14:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Final Fantasy XIV."
    evidence:
      - source_url: https://store.steampowered.com/app/39210/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/39210/
        quote: "Vérification Steam Storefront API (AppID 39210) [systeme-energie -> not_observed] sur final-fantasy-14 (Final Fantasy XIV) : temps de jeu illimité sans jauge d'endurance."
  - id: final-fantasy-14:obs-resiliation-difficile-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/resiliation-difficile
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "La résiliation de l'abonnement mensuel ne peut s'effectuer dans le jeu et impose de naviguer sur le portail web externe Mog Station à travers plusieurs menus imbriqués et écrans successifs d'avertissement et de confirmation."
    evidence:
      - source_url: https://support.na.square-enix.com/faqarticle.php?id=5382&la=1&kid=68216
        archive_url: https://web.archive.org/web/20261224000000/https://support.na.square-enix.com/faqarticle.php?id=5382&la=1&kid=68216
        quote: "Vérification [resiliation-difficile -> observed] sur final-fantasy-14 : parcours de résiliation déporté sur le portail externe Mog Station avec multiples écrans intermédiaires."
---

# Final Fantasy XIV

MMORPG acclam pour son rcit pique et son univers fantastique dvelopp par Square Enix.
