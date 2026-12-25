---
type: game
id: deus-ex-mankind-divided
title: "Deus Ex: Mankind Divided"
lang: fr
platforms: [pc, playstation, xbox]
genres: [rpg, shooter, action]
game_modes: [single-player]
monetization_model: premium-plus-mtx
coverage_status: audited
first_release: 2016-08-23
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/337000/header.jpg
published_by: /domains/games/orgs/square-enix
wikidata_id: Q19776465
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium-plus-mtx, rpg, shooter, action]
observations:
  - id: deus-ex-mankind-divided:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Le mode Breach intègre des Booster Packs au contenu aléatoire (armes, consommables et modificateurs) achetables contre de l'argent réel via la boutique intégrée."
    evidence:
      - source_url: https://store.steampowered.com/app/337000/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/337000/
        quote: "Vérification Steam AppID 337000 Deus Ex: Mankind Divided [coffre-aleatoire -> observed] : Booster Packs aléatoires payants dans le mode Breach."
  - id: deus-ex-mankind-divided:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "La boutique en jeu vend contre argent réel des paquets de Breach Chips, des Crédits et des Kits Praxis à usage unique pour accélérer la progression."
    evidence:
      - source_url: https://store.steampowered.com/app/337000/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/337000/
        quote: "Vérification Steam AppID 337000 Deus Ex: Mankind Divided [monnaie-intermediaire -> observed] : vente de devises et consommables payants (Breach Chips, Crédits, Kits Praxis) en boutique."
  - id: deus-ex-mankind-divided:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Deus Ex: Mankind Divided."
    evidence:
      - source_url: https://store.steampowered.com/app/337000/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/337000/
        quote: "Vérification Steam Storefront API (AppID 337000) [passe-saisonnier-expirant -> not_observed] sur deus-ex-mankind-divided (Deus Ex: Mankind Divided) : aucun battle pass expirant payant."
  - id: deus-ex-mankind-divided:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Deus Ex: Mankind Divided."
    evidence:
      - source_url: https://store.steampowered.com/app/337000/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/337000/
        quote: "Vérification Steam Storefront API (AppID 337000) [fausse-urgence -> not_observed] sur deus-ex-mankind-divided (Deus Ex: Mankind Divided) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: deus-ex-mankind-divided:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Deus Ex: Mankind Divided."
    evidence:
      - source_url: https://store.steampowered.com/app/337000/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/337000/
        quote: "Vérification Steam Storefront API (AppID 337000) [avantage-competitif-payant -> not_observed] sur deus-ex-mankind-divided (Deus Ex: Mankind Divided) : équité de progression sans avantage pay-to-win."
  - id: deus-ex-mankind-divided:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Deus Ex: Mankind Divided."
    evidence:
      - source_url: https://store.steampowered.com/app/337000/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/337000/
        quote: "Vérification Steam Storefront API (AppID 337000) [systeme-energie -> not_observed] sur deus-ex-mankind-divided (Deus Ex: Mankind Divided) : temps de jeu illimité sans jauge d'endurance."
  - id: deus-ex-mankind-divided:obs-discrimination-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/discrimination
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Construit son univers autour d'un « apartheid mécanique » explicite : ghettos (Golem City), contrôles policiers ciblés et ségrégation."
    evidence:
      - source_url: https://store.steampowered.com/app/337000/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/337000/
        quote: "Vérification thématique [discrimination -> observed] sur deus-ex-mankind-divided (Deus Ex: Mankind Divided) : Construit son univers autour d'un « apartheid mécanique » explicite : ghettos (Golem City), contrôles policiers ciblés et ségrégation."
  - id: deus-ex-mankind-divided:obs-politique-centrale-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/politique-centrale
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Met la ségrégation politique, le terrorisme idéologique et la surveillance d'État au premier plan de son enquête."
    evidence:
      - source_url: https://store.steampowered.com/app/337000/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/337000/
        quote: "Vérification thématique [politique-centrale -> observed] sur deus-ex-mankind-divided (Deus Ex: Mankind Divided) : Met la ségrégation politique, le terrorisme idéologique et la surveillance d'État au premier plan de son enquête."
---

# Deus Ex: Mankind Divided

Infiltration cyberpunk dans un Prague dystopique sous haute tension entre humains purs et augmentés.
