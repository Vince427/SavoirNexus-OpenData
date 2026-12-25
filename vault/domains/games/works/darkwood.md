---
type: game
id: darkwood
title: "Darkwood"
lang: fr
platforms: [pc, playstation, xbox, nintendo-switch]
genres: [survival, horror]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2017-08-17
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/274520/header.jpg
published_by: /domains/games/orgs/acid-wizard-studio
wikidata_id: Q17508781
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium, survival, horror]
observations:
  - id: darkwood:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Darkwood."
    evidence:
      - source_url: https://store.steampowered.com/app/274520/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/274520/
        quote: "Vérification Steam Storefront API (AppID 274520) [coffre-aleatoire -> not_observed] sur darkwood (Darkwood) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: darkwood:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Darkwood."
    evidence:
      - source_url: https://store.steampowered.com/app/274520/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/274520/
        quote: "Vérification Steam Storefront API (AppID 274520) [monnaie-intermediaire -> not_observed] sur darkwood (Darkwood) : absence de devise virtuelle payante en paquets."
  - id: darkwood:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Darkwood."
    evidence:
      - source_url: https://store.steampowered.com/app/274520/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/274520/
        quote: "Vérification Steam Storefront API (AppID 274520) [passe-saisonnier-expirant -> not_observed] sur darkwood (Darkwood) : aucun battle pass expirant payant."
  - id: darkwood:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Darkwood."
    evidence:
      - source_url: https://store.steampowered.com/app/274520/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/274520/
        quote: "Vérification Steam Storefront API (AppID 274520) [fausse-urgence -> not_observed] sur darkwood (Darkwood) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: darkwood:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Darkwood."
    evidence:
      - source_url: https://store.steampowered.com/app/274520/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/274520/
        quote: "Vérification Steam Storefront API (AppID 274520) [avantage-competitif-payant -> not_observed] sur darkwood (Darkwood) : équité de progression sans avantage pay-to-win."
  - id: darkwood:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Darkwood."
    evidence:
      - source_url: https://store.steampowered.com/app/274520/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/274520/
        quote: "Vérification Steam Storefront API (AppID 274520) [systeme-energie -> not_observed] sur darkwood (Darkwood) : temps de jeu illimité sans jauge d'endurance."
  - id: darkwood:obs-horreur-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/horreur
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Repose sur un climat de terreur soutenu, d'épouvante ou d'horreur psychologique intense destiné à provoquer l'effroi chez le joueur."
    evidence:
      - source_url: https://store.steampowered.com/app/274520/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/274520/
        quote: "Vérification thématique [horreur -> observed] sur darkwood (Darkwood) : œuvre d'horreur / survival horror ou d'horreur psychologique attestée."
---

# Darkwood

Survie et horreur psychologique en vue du dessus sans jump-scares dans une forêt polonaise maudite.
