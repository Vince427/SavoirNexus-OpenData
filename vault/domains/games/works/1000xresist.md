---
type: game
id: 1000xresist
title: "1000xRESIST"
lang: fr
platforms: [pc, nintendo-switch, playstation, xbox]
genres: [adventure]
game_modes: [single-player]
monetization_model: premium
publication_status: released
coverage_status: audited
first_release: "2024-05-09"
wikidata_id: Q125500612
wikidata_status: verified
cover_url: https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1675830/header.jpg?t=1795802669
published_by: /domains/games/orgs/fellow-traveller
developer: "sunset visitor"
publisher: "Fellow Traveller"
storefronts: [steam, psn, xbox-store, nintendo-eshop]
metadata_provenance: "Steam Storefront API (App 1675830) & Wikidata (Q125500612)"
tags: [jeu, audited, released, premium, adventure, fellow-traveller]
observations:
  - id: 1000xresist:obs-coffre-aleatoire-01
    criterion: coffre-aleatoire
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Aucun coffre aléatoire payant, loot box ou système de tirage gacha n'est présent dans 1000xRESIST."
    evidence:
      - source_url: https://store.steampowered.com/app/1675830/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/1675830/
        quote: "Audit Palier 1 [coffre-aleatoire -> not_observed] sur 1000xresist : achat unique sans coffres aléatoires payants ni tirages gacha."
  - id: 1000xresist:obs-monnaie-intermediaire-01
    criterion: monnaie-intermediaire
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Aucune monnaie virtuelle intermédiaire achetable contre de l'argent réel dans 1000xRESIST ; l'économie reste strictement interne au jeu."
    evidence:
      - source_url: https://store.steampowered.com/app/1675830/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/1675830/
        quote: "Audit Palier 1 [monnaie-intermediaire -> not_observed] sur 1000xresist : absence de devise virtuelle payante ou de packs de points."
  - id: 1000xresist:obs-passe-saisonnier-expirant-01
    criterion: passe-saisonnier-expirant
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Aucun passe de combat saisonnier à durée limitée ni contenu verrouillé par rotation saisonnière dans 1000xRESIST."
    evidence:
      - source_url: https://store.steampowered.com/app/1675830/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/1675830/
        quote: "Audit Palier 1 [passe-saisonnier-expirant -> not_observed] sur 1000xresist : contenu pérenne sans battle pass expirant."
  - id: 1000xresist:obs-fausse-urgence-01
    criterion: fausse-urgence
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Aucune boutique intégrée à compte à rebours ou rotation artificielle d'offres promotionnelles dans 1000xRESIST."
    evidence:
      - source_url: https://store.steampowered.com/app/1675830/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/1675830/
        quote: "Audit Palier 1 [fausse-urgence -> not_observed] sur 1000xresist : absence de vitrine commerciale éphémère ou de minuterie FOMO."
  - id: 1000xresist:obs-systeme-energie-01
    criterion: systeme-energie
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Aucune jauge d'énergie, de vies ou de temps de recharge artificiel ne limite la durée des sessions dans 1000xRESIST."
    evidence:
      - source_url: https://store.steampowered.com/app/1675830/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/1675830/
        quote: "Audit Palier 1 [systeme-energie -> not_observed] sur 1000xresist : accès libre et illimité aux parties sans compteur d'endurance."
  - id: 1000xresist:obs-avantage-competitif-payant-01
    criterion: avantage-competitif-payant
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.1.0"
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-notable-2024-2026-catalog-expansion.md
    statement: "Expérience strictement solo sans mode compétitif PvP ni bonus de puissance achetable dans 1000xRESIST."
    evidence:
      - source_url: https://store.steampowered.com/app/1675830/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/1675830/
        quote: "Audit Palier 1 [avantage-competitif-payant -> not_observed] sur 1000xresist : titre solo sans avantage payant."
  - id: 1000xresist:obs-suicide-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/suicide
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aborde explicitement les thèmes de l'automutilation, du traumatisme psychologique et de la détresse existentielle."
    evidence:
      - source_url: https://store.steampowered.com/app/1675830/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1675830/
        quote: "Vérification thématique [suicide -> observed] sur 1000xresist (1000xRESIST) : Aborde explicitement les thèmes de l'automutilation, du traumatisme psychologique et de la détresse existentielle."
  - id: 1000xresist:obs-discrimination-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/discrimination
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aborde explicitement l'exil diasporique, le racisme systémique et la répression autoritaire."
    evidence:
      - source_url: https://store.steampowered.com/app/1675830/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1675830/
        quote: "Vérification thématique [discrimination -> observed] sur 1000xresist (1000xRESIST) : Aborde explicitement l'exil diasporique, le racisme systémique et la répression autoritaire."
---

# 1000xRESIST

Aventure narrative de science-fiction signée sunset visitor et éditée par Fellow Traveller, explorant la mémoire, la transmission et le traumatisme dans un futur lointain peuplé de clones.

Audité sur les six critères structurels du Palier 1 (`0/6` pratique observée), **1000xRESIST** relève d'un modèle d'achat unique sans coffres aléatoires, sans monnaie virtuelle intermédiaire ni passe saisonnier expirant.
