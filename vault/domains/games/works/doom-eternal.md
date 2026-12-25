---
type: game
id: doom-eternal
title: DOOM Eternal
lang: fr
platforms: [pc]
genres: [action]
game_modes: [single-player, multiplayer, pvp]
monetization_model: premium
coverage_status: audited
first_release: 2020-03-19
cover_url: https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/782330/feaf8293bcd2d078422faa547bc0d707c08f606e/header.jpg?t=1783432602
published_by: /domains/games/orgs/bethesda-softworks
wikidata_id: Q55662649
developer: "id Software"
wikidata_status: verified
metadata_provenance: "Wikidata (CC0) / Steam API"
tags: [jeu, premium, action]
observations:
  - id: doom-eternal:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans DOOM Eternal."
    evidence:
      - source_url: https://store.steampowered.com/app/782330/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/782330/
        quote: "Vérification Steam Storefront API (AppID 782330) [coffre-aleatoire -> not_observed] sur doom-eternal (DOOM Eternal) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: doom-eternal:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans DOOM Eternal."
    evidence:
      - source_url: https://store.steampowered.com/app/782330/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/782330/
        quote: "Vérification Steam Storefront API (AppID 782330) [monnaie-intermediaire -> not_observed] sur doom-eternal (DOOM Eternal) : absence de devise virtuelle payante en paquets."
  - id: doom-eternal:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans DOOM Eternal."
    evidence:
      - source_url: https://store.steampowered.com/app/782330/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/782330/
        quote: "Vérification Steam Storefront API (AppID 782330) [passe-saisonnier-expirant -> not_observed] sur doom-eternal (DOOM Eternal) : aucun battle pass expirant payant."
  - id: doom-eternal:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans DOOM Eternal."
    evidence:
      - source_url: https://store.steampowered.com/app/782330/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/782330/
        quote: "Vérification Steam Storefront API (AppID 782330) [fausse-urgence -> not_observed] sur doom-eternal (DOOM Eternal) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: doom-eternal:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans DOOM Eternal."
    evidence:
      - source_url: https://store.steampowered.com/app/782330/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/782330/
        quote: "Vérification Steam Storefront API (AppID 782330) [avantage-competitif-payant -> not_observed] sur doom-eternal (DOOM Eternal) : équité de progression sans avantage pay-to-win."
  - id: doom-eternal:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans DOOM Eternal."
    evidence:
      - source_url: https://store.steampowered.com/app/782330/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/782330/
        quote: "Vérification Steam Storefront API (AppID 782330) [systeme-energie -> not_observed] sur doom-eternal (DOOM Eternal) : temps de jeu illimité sans jauge d'endurance."
  - id: doom-eternal:obs-violence-graphique-01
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
      - source_url: https://store.steampowered.com/app/782330/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/782330/
        quote: "Vérification Steam content_descriptors [id=2 Frequent Violence or Gore] sur doom-eternal (DOOM Eternal) : violence graphique et gore explicites déclarés."
  - id: doom-eternal:obs-religion-centrale-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/religion-centrale
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Explore directement l'imposture théologique des Maykrs, le jugement infernal et le culte des prêtres de l'Enfer."
    evidence:
      - source_url: https://store.steampowered.com/app/782330/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/782330/
        quote: "Vérification thématique [religion-centrale -> observed] sur doom-eternal (DOOM Eternal) : Explore directement l'imposture théologique des Maykrs, le jugement infernal et le culte des prêtres de l'Enfer."
---

# DOOM Eternal

Les armes de l'enfer ont envahi la Terre. Incarnez le Slayer dans une campagne en solo o vous terrasserez des dmons et arrterez la destruction de l'humanit. La seule chose qui les effraie... c'est vous.
