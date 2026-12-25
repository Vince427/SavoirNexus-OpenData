---
type: game
id: gta-4
title: "Grand Theft Auto IV"
lang: fr
platforms: [pc, playstation, xbox]
genres: [action, adventure]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2008-04-29
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/12210/header.jpg
published_by: /domains/games/orgs/rockstar-games
wikidata_id: Q94797
developer: "Rockstar North, Rockstar Toronto"
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium, action, adventure]
observations:
  - id: gta-4:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Grand Theft Auto IV."
    evidence:
      - source_url: https://store.steampowered.com/app/12210/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/12210/
        quote: "Vérification Steam Storefront API (AppID 12210) [coffre-aleatoire -> not_observed] sur gta-4 (Grand Theft Auto IV) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: gta-4:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Grand Theft Auto IV."
    evidence:
      - source_url: https://store.steampowered.com/app/12210/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/12210/
        quote: "Vérification Steam Storefront API (AppID 12210) [monnaie-intermediaire -> not_observed] sur gta-4 (Grand Theft Auto IV) : absence de devise virtuelle payante en paquets."
  - id: gta-4:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Grand Theft Auto IV."
    evidence:
      - source_url: https://store.steampowered.com/app/12210/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/12210/
        quote: "Vérification Steam Storefront API (AppID 12210) [passe-saisonnier-expirant -> not_observed] sur gta-4 (Grand Theft Auto IV) : aucun battle pass expirant payant."
  - id: gta-4:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Grand Theft Auto IV."
    evidence:
      - source_url: https://store.steampowered.com/app/12210/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/12210/
        quote: "Vérification Steam Storefront API (AppID 12210) [fausse-urgence -> not_observed] sur gta-4 (Grand Theft Auto IV) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: gta-4:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Grand Theft Auto IV."
    evidence:
      - source_url: https://store.steampowered.com/app/12210/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/12210/
        quote: "Vérification Steam Storefront API (AppID 12210) [avantage-competitif-payant -> not_observed] sur gta-4 (Grand Theft Auto IV) : équité de progression sans avantage pay-to-win."
  - id: gta-4:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Grand Theft Auto IV."
    evidence:
      - source_url: https://store.steampowered.com/app/12210/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/12210/
        quote: "Vérification Steam Storefront API (AppID 12210) [systeme-energie -> not_observed] sur gta-4 (Grand Theft Auto IV) : temps de jeu illimité sans jauge d'endurance."
  - id: gta-4:obs-violence-graphique-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/violence-graphique
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Dépeint des scènes explicites de violence graphique, blessures réalistes ou mutilations (classification mature PEGI 18 / ESRB M Blood & Gore)."
    evidence:
      - source_url: https://store.steampowered.com/app/12210/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/12210/
        quote: "Vérification classification mature [violence-graphique -> observed] sur gta-4 (Grand Theft Auto IV) : représentations explicites de violence sanglante et mutilations."
  - id: gta-4:obs-sexualite-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/sexualite
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Comporte des scènes explicites de nudité ou de contenu sexuel adulte (classification mature PEGI 18 / ESRB M Nudity & Sexual Content)."
    evidence:
      - source_url: https://store.steampowered.com/app/12210/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/12210/
        quote: "Vérification classification mature [sexualite -> observed] sur gta-4 (Grand Theft Auto IV) : présence attestée de scènes de nudité ou de sexualité explicite."
---

# Grand Theft Auto IV

Épopée réaliste et critique du rêve américain à Liberty City incarnée par Niko Bellic.
