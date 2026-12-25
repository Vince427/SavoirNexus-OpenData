---
type: game
id: bayonetta
title: "Bayonetta"
lang: fr
platforms: [pc, playstation, xbox, nintendo-switch]
genres: [hack-and-slash, action]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2009-10-29
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/460790/header.jpg
published_by: /domains/games/orgs/sega
wikidata_id: Q749449
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium, hack-and-slash, action]
observations:
  - id: bayonetta:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Bayonetta."
    evidence:
      - source_url: https://store.steampowered.com/app/460790/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/460790/
        quote: "Vérification Steam Storefront API (AppID 460790) [coffre-aleatoire -> not_observed] sur bayonetta (Bayonetta) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: bayonetta:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Bayonetta."
    evidence:
      - source_url: https://store.steampowered.com/app/460790/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/460790/
        quote: "Vérification Steam Storefront API (AppID 460790) [monnaie-intermediaire -> not_observed] sur bayonetta (Bayonetta) : absence de devise virtuelle payante en paquets."
  - id: bayonetta:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Bayonetta."
    evidence:
      - source_url: https://store.steampowered.com/app/460790/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/460790/
        quote: "Vérification Steam Storefront API (AppID 460790) [passe-saisonnier-expirant -> not_observed] sur bayonetta (Bayonetta) : aucun battle pass expirant payant."
  - id: bayonetta:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Bayonetta."
    evidence:
      - source_url: https://store.steampowered.com/app/460790/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/460790/
        quote: "Vérification Steam Storefront API (AppID 460790) [fausse-urgence -> not_observed] sur bayonetta (Bayonetta) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: bayonetta:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Bayonetta."
    evidence:
      - source_url: https://store.steampowered.com/app/460790/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/460790/
        quote: "Vérification Steam Storefront API (AppID 460790) [avantage-competitif-payant -> not_observed] sur bayonetta (Bayonetta) : équité de progression sans avantage pay-to-win."
  - id: bayonetta:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Bayonetta."
    evidence:
      - source_url: https://store.steampowered.com/app/460790/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/460790/
        quote: "Vérification Steam Storefront API (AppID 460790) [systeme-energie -> not_observed] sur bayonetta (Bayonetta) : temps de jeu illimité sans jauge d'endurance."
  - id: bayonetta:obs-violence-graphique-01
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
      - source_url: https://store.steampowered.com/app/460790/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/460790/
        quote: "Vérification Steam content_descriptors [id=2 Frequent Violence or Gore] sur bayonetta (Bayonetta) : violence graphique et gore explicites déclarés."
  - id: bayonetta:obs-religion-centrale-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/religion-centrale
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Opposant Sorcières de l'Umbra et forces angéliques du Paradiso, son récit s'articule autour d'une cosmologie religieuse et d'un dogme céleste."
    evidence:
      - source_url: https://store.steampowered.com/app/460790/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/460790/
        quote: "Vérification thématique [religion-centrale -> observed] sur bayonetta (Bayonetta) : Opposant Sorcières de l'Umbra et forces angéliques du Paradiso, son récit s'articule autour d'une cosmologie religieuse et d'un dogme céleste."
---

# Bayonetta

Beat'em up flamboyant d'Hideki Kamiya mettant en scène la sorcière de l'Umbra au système de Witch Time magistral.
