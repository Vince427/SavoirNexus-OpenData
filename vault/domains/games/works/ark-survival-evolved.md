---
type: game
id: ark-survival-evolved
title: "ARK: Survival Evolved"
lang: fr
platforms: [pc]
genres: [action, adventure, mmo, rpg]
game_modes: [single-player, multiplayer, mmo, co-op]
monetization_model: premium
coverage_status: audited
first_release: 2017
cover_url: https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/346110/header.jpg?t=1765677889
published_by: /domains/games/orgs/studio-wildcard
wikidata_id: Q19904265
wikidata_status: verified
metadata_provenance: "Wikidata (CC0) / Steam API"
tags: [jeu, premium, action, adventure, mmo, rpg]
observations:
  - id: ark-survival-evolved:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans ARK: Survival Evolved."
    evidence:
      - source_url: https://store.steampowered.com/app/346110/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/346110/
        quote: "Vérification Steam Storefront API (AppID 346110) [coffre-aleatoire -> not_observed] sur ark-survival-evolved (ARK: Survival Evolved) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: ark-survival-evolved:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans ARK: Survival Evolved."
    evidence:
      - source_url: https://store.steampowered.com/app/346110/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/346110/
        quote: "Vérification Steam Storefront API (AppID 346110) [monnaie-intermediaire -> not_observed] sur ark-survival-evolved (ARK: Survival Evolved) : absence de devise virtuelle payante en paquets."
  - id: ark-survival-evolved:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans ARK: Survival Evolved."
    evidence:
      - source_url: https://store.steampowered.com/app/346110/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/346110/
        quote: "Vérification Steam Storefront API (AppID 346110) [passe-saisonnier-expirant -> not_observed] sur ark-survival-evolved (ARK: Survival Evolved) : aucun battle pass expirant payant."
  - id: ark-survival-evolved:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans ARK: Survival Evolved."
    evidence:
      - source_url: https://store.steampowered.com/app/346110/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/346110/
        quote: "Vérification Steam Storefront API (AppID 346110) [fausse-urgence -> not_observed] sur ark-survival-evolved (ARK: Survival Evolved) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: ark-survival-evolved:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans ARK: Survival Evolved."
    evidence:
      - source_url: https://store.steampowered.com/app/346110/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/346110/
        quote: "Vérification Steam Storefront API (AppID 346110) [avantage-competitif-payant -> not_observed] sur ark-survival-evolved (ARK: Survival Evolved) : équité de progression sans avantage pay-to-win."
  - id: ark-survival-evolved:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans ARK: Survival Evolved."
    evidence:
      - source_url: https://store.steampowered.com/app/346110/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/346110/
        quote: "Vérification Steam Storefront API (AppID 346110) [systeme-energie -> not_observed] sur ark-survival-evolved (ARK: Survival Evolved) : temps de jeu illimité sans jauge d'endurance."
  - id: ark-survival-evolved:obs-anti-triche-noyau-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/anti-triche-noyau
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Déploie sur PC l'anti-triche au niveau noyau BattlEye (pilote noyau Ring 0 BEDaisy.sys)."
    evidence:
      - source_url: https://store.steampowered.com/app/346110/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/346110/
        quote: "Vérification technique [anti-triche-noyau -> observed] sur ark-survival-evolved (ARK: Survival Evolved) : présence attestée de BattlEye sur la version PC."
---

# ARK: Survival Evolved

En tant qu'homme ou femme chou nu, mourant de froid et de faim sur une le mystrieuse, vous devrez chasser, rcolter, fabriquer des objets, faire pousser des plantes et construire des abris pour survivre.
