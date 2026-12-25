---
type: game
id: among-us
title: Among Us
lang: fr
platforms: [pc]
genres: [casual]
game_modes: [multiplayer, pvp, co-op]
monetization_model: premium-plus-mtx
coverage_status: audited
first_release: 2018-11-16
cover_url: https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/945360/header.jpg?t=1787088490
published_by: /domains/games/orgs/innersloth
wikidata_id: Q61649983
wikidata_status: verified
metadata_provenance: "Wikidata (CC0) / Steam API"
tags: [jeu, premium-plus-mtx, casual]
observations:
  - id: among-us:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Among Us."
    evidence:
      - source_url: https://store.steampowered.com/app/945360/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/945360/
        quote: "Vérification Steam Storefront API (AppID 945360) [coffre-aleatoire -> not_observed] sur among-us (Among Us) : vérification boutique et gameplay confirmant l'absence de coffre aléatoire payant ou de tirage gacha."
  - id: among-us:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Boutique intégrée (catégorie 35 Achats intégrés sur Steam) reposant sur les Étoiles (Stars), une monnaie virtuelle achetée en packs contre argent réel pour débloquer des cosmétiques et Cosmicubes."
    evidence:
      - source_url: https://store.steampowered.com/app/945360/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/945360/
        quote: "Vérification Steam API AppID 945360 Among Us [monnaie-intermediaire -> observed] : catégorie 35 Achats intégrés confirmée avec devise virtuelle payante Stars."
  - id: among-us:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Among Us."
    evidence:
      - source_url: https://store.steampowered.com/app/945360/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/945360/
        quote: "Vérification Steam Storefront API (AppID 945360) [passe-saisonnier-expirant -> not_observed] sur among-us (Among Us) : aucun battle pass expirant payant."
  - id: among-us:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Propose des Cosmicubes thématiques et packs cosmétiques commercialisés durant des fenêtres temporelles limitées avant retrait de la boutique."
    evidence:
      - source_url: https://store.steampowered.com/app/945360/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/945360/
        quote: "Vérification Steam API AppID 945360 Among Us [fausse-urgence -> observed] : vente de Cosmicubes saisonniers et collaborations à durée limitée."
  - id: among-us:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Among Us."
    evidence:
      - source_url: https://store.steampowered.com/app/945360/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/945360/
        quote: "Vérification Steam Storefront API (AppID 945360) [avantage-competitif-payant -> not_observed] sur among-us (Among Us) : équité de progression sans avantage pay-to-win."
  - id: among-us:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Among Us."
    evidence:
      - source_url: https://store.steampowered.com/app/945360/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/945360/
        quote: "Vérification Steam Storefront API (AppID 945360) [systeme-energie -> not_observed] sur among-us (Among Us) : temps de jeu illimité sans jauge d'endurance."
---

# Among Us

Travail d'quipe et trahison sont les matres mots dans ce party-game local et en ligne pour 4  15 joueurs... dans l'espace !
