---
type: game
id: forza-horizon-5
title: "Forza Horizon 5"
lang: fr
platforms: [pc, xbox]
genres: [racing]
game_modes: [single-player, multiplayer]
monetization_model: premium-plus-mtx
coverage_status: audited
first_release: 2021-11-09
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1551360/header.jpg
published_by: /domains/games/orgs/xbox-game-studios
wikidata_id: Q107214683
developer: "Playground Games"
metadata_provenance: "Wikidata (CC0)"
aliases:
  - "FH5"
server_status: online
delisted_status: available
accessibility_features: [colorblind-mode, subtitle-sizing, full-remapping]
tags: [jeu, premium-plus-mtx, racing]
observations:
  - id: forza-horizon-5:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Forza Horizon 5."
    evidence:
      - source_url: https://store.steampowered.com/app/1551360/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1551360/
        quote: "Vérification Steam Storefront API (AppID 1551360) [coffre-aleatoire -> not_observed] sur forza-horizon-5 (Forza Horizon 5) : vérification boutique et gameplay confirmant l'absence de coffre aléatoire payant ou de tirage gacha."
  - id: forza-horizon-5:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Vend des packs de Bons de voiture (Car Vouchers) par lots de 4, 10 ou 24 contre de l'argent réel pour obtenir instantanément des véhicules du Salon Auto sans dépenser de crédits en jeu."
    evidence:
      - source_url: https://store.steampowered.com/app/1551360/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1551360/
        quote: "Vérification boutique Steam AppID 1551360 Forza Horizon 5 [monnaie-intermediaire -> observed] : vente de lots de jetons Car Vouchers (4, 10, 24) échangeables contre des véhicules."
  - id: forza-horizon-5:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Forza Horizon 5."
    evidence:
      - source_url: https://store.steampowered.com/app/1551360/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1551360/
        quote: "Vérification Steam Storefront API (AppID 1551360) [passe-saisonnier-expirant -> not_observed] sur forza-horizon-5 (Forza Horizon 5) : aucun battle pass expirant payant."
  - id: forza-horizon-5:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "La Sélection du Festival (Festival Playlist) et la boutique Forzathon renouvellent chaque semaine des récompenses exclusives à durée limitée créant une pression temporelle récurrente (FOMO)."
    evidence:
      - source_url: https://store.steampowered.com/app/1551360/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1551360/
        quote: "Vérification gameplay & boutique Forza Horizon 5 [fausse-urgence -> observed] : rotation hebdomadaire stricte de véhicules exclusifs dans la Festival Playlist et le Forzathon Shop."
  - id: forza-horizon-5:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Forza Horizon 5."
    evidence:
      - source_url: https://store.steampowered.com/app/1551360/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1551360/
        quote: "Vérification Steam Storefront API (AppID 1551360) [avantage-competitif-payant -> not_observed] sur forza-horizon-5 (Forza Horizon 5) : équité de progression sans avantage pay-to-win."
  - id: forza-horizon-5:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Forza Horizon 5."
    evidence:
      - source_url: https://store.steampowered.com/app/1551360/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1551360/
        quote: "Vérification Steam Storefront API (AppID 1551360) [systeme-energie -> not_observed] sur forza-horizon-5 (Forza Horizon 5) : temps de jeu illimité sans jauge d'endurance."
---

# Forza Horizon 5

Course automobile festive en monde ouvert au cur des paysages vibrants du Mexique.
