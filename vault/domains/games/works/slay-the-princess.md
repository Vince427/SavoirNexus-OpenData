---
type: game
id: slay-the-princess
title: "Slay the Princess"
lang: fr
platforms: [pc, playstation, xbox, nintendo-switch]
genres: [adventure]
game_modes: [single-player]
monetization_model: premium
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1989270/header.jpg
coverage_status: audited
first_release: 2023-10-23
published_by: /domains/games/orgs/serenity-forge
tags: [jeu, premium, adventure]
observations:
  - id: slay-the-princess:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Slay the Princess."
    evidence:
      - source_url: https://store.steampowered.com/app/1989270/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1989270/
        quote: "Vérification Steam Storefront API (AppID 1989270) [coffre-aleatoire -> not_observed] sur slay-the-princess (Slay the Princess) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: slay-the-princess:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Slay the Princess."
    evidence:
      - source_url: https://store.steampowered.com/app/1989270/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1989270/
        quote: "Vérification Steam Storefront API (AppID 1989270) [monnaie-intermediaire -> not_observed] sur slay-the-princess (Slay the Princess) : absence de devise virtuelle payante en paquets."
  - id: slay-the-princess:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Slay the Princess."
    evidence:
      - source_url: https://store.steampowered.com/app/1989270/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1989270/
        quote: "Vérification Steam Storefront API (AppID 1989270) [passe-saisonnier-expirant -> not_observed] sur slay-the-princess (Slay the Princess) : aucun battle pass expirant payant."
  - id: slay-the-princess:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Slay the Princess."
    evidence:
      - source_url: https://store.steampowered.com/app/1989270/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1989270/
        quote: "Vérification Steam Storefront API (AppID 1989270) [fausse-urgence -> not_observed] sur slay-the-princess (Slay the Princess) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: slay-the-princess:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Slay the Princess."
    evidence:
      - source_url: https://store.steampowered.com/app/1989270/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1989270/
        quote: "Vérification Steam Storefront API (AppID 1989270) [avantage-competitif-payant -> not_observed] sur slay-the-princess (Slay the Princess) : équité de progression sans avantage pay-to-win."
  - id: slay-the-princess:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Slay the Princess."
    evidence:
      - source_url: https://store.steampowered.com/app/1989270/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1989270/
        quote: "Vérification Steam Storefront API (AppID 1989270) [systeme-energie -> not_observed] sur slay-the-princess (Slay the Princess) : temps de jeu illimité sans jauge d'endurance."
  - id: slay-the-princess:obs-violence-graphique-01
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
      - source_url: https://store.steampowered.com/app/1989270/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1989270/
        quote: "Vérification Steam content_descriptors [id=2 Frequent Violence or Gore] sur slay-the-princess (Slay the Princess) : violence graphique et gore explicites déclarés."
  - id: slay-the-princess:obs-horreur-01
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
      - source_url: https://store.steampowered.com/app/1989270/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1989270/
        quote: "Vérification thématique [horreur -> observed] sur slay-the-princess (Slay the Princess) : œuvre d'horreur / survival horror ou d'horreur psychologique attestée."
  - id: slay-the-princess:obs-suicide-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/suicide
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Comporte plusieurs scènes explicites d'automutilation et de suicide selon les choix du joueur."
    evidence:
      - source_url: https://store.steampowered.com/app/1989270/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1989270/
        quote: "Vérification thématique [suicide -> observed] sur slay-the-princess (Slay the Princess) : Comporte plusieurs scènes explicites d'automutilation et de suicide selon les choix du joueur."
---



# Slay the Princess

Roman visuel d'horreur psychologique à embranchements où vous devez abattre une princesse énigmatique pour sauver le monde.
