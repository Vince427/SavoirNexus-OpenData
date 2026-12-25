---
type: game
id: days-gone
title: Days Gone
lang: fr
platforms: [pc]
genres: [action, adventure]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2021-05-17
cover_url: https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1259420/header.jpg?t=1750947718
published_by: /domains/games/orgs/playstation-publishing-llc
wikidata_id: Q24576841
wikidata_status: verified
metadata_provenance: "Wikidata (CC0) / Steam API"
tags: [jeu, premium, action, adventure]
observations:
  - id: days-gone:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Days Gone."
    evidence:
      - source_url: https://store.steampowered.com/app/1259420/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1259420/
        quote: "Vérification Steam Storefront API (AppID 1259420) [coffre-aleatoire -> not_observed] sur days-gone (Days Gone) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: days-gone:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Days Gone."
    evidence:
      - source_url: https://store.steampowered.com/app/1259420/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1259420/
        quote: "Vérification Steam Storefront API (AppID 1259420) [monnaie-intermediaire -> not_observed] sur days-gone (Days Gone) : absence de devise virtuelle payante en paquets."
  - id: days-gone:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Days Gone."
    evidence:
      - source_url: https://store.steampowered.com/app/1259420/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1259420/
        quote: "Vérification Steam Storefront API (AppID 1259420) [passe-saisonnier-expirant -> not_observed] sur days-gone (Days Gone) : aucun battle pass expirant payant."
  - id: days-gone:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Days Gone."
    evidence:
      - source_url: https://store.steampowered.com/app/1259420/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1259420/
        quote: "Vérification Steam Storefront API (AppID 1259420) [fausse-urgence -> not_observed] sur days-gone (Days Gone) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: days-gone:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Days Gone."
    evidence:
      - source_url: https://store.steampowered.com/app/1259420/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1259420/
        quote: "Vérification Steam Storefront API (AppID 1259420) [avantage-competitif-payant -> not_observed] sur days-gone (Days Gone) : équité de progression sans avantage pay-to-win."
  - id: days-gone:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Days Gone."
    evidence:
      - source_url: https://store.steampowered.com/app/1259420/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1259420/
        quote: "Vérification Steam Storefront API (AppID 1259420) [systeme-energie -> not_observed] sur days-gone (Days Gone) : temps de jeu illimité sans jauge d'endurance."
  - id: days-gone:obs-violence-graphique-01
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
      - source_url: https://store.steampowered.com/app/1259420/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1259420/
        quote: "Vérification Steam content_descriptors [id=2 Frequent Violence or Gore] sur days-gone (Days Gone) : violence graphique et gore explicites déclarés."
---

# Days Gone

Enfourchez votre moto et survivez  l'Amrique post-pandmique. Incarnez Deacon St. John, un drifter et chasseur de primes qui arpente le territoire dvast sur sa moto, combattant pour sa survie et cherchant une raison de vivre dans ce jeu d'action-aventure en monde ouvert.
