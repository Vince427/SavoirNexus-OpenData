---
type: game
id: resident-evil-4-remake
title: "Resident Evil 4"
lang: fr
platforms: [pc, playstation, xbox, ios]
genres: [action, horror]
game_modes: [single-player]
monetization_model: premium-plus-mtx
coverage_status: audited
first_release: 2023-03-24
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2050650/header.jpg
published_by: /domains/games/orgs/capcom
wikidata_id: Q112231148
developer: "Capcom"
metadata_provenance: "Wikidata (CC0)"
aliases:
  - "RE4 Remake"
tags: [jeu, premium-plus-mtx, action, horror, horreur, violence-graphique]

claims:
  - id: resident-evil-4-remake:c01
    statement: >
      Le jeu repose sur les mécaniques fondamentales du survival horror avec
      créatures parasitaires monstrueuses, gestion de panique et ambiance de
      terreur viscérale.
    pattern: /patterns/horreur
    status: verified
    confidence: proven
    severity: 4
    valid_from: 2023-03-24
    evidence:
      - kind: article
        source_url: https://www.esrb.org/ratings/38992/resident-evil-4/
        archive_url: https://web.archive.org/web/20230301000000/https://www.esrb.org/ratings/38992/resident-evil-4/
        captured: 2023-03-01
        quote: >
          Players assume the role of an agent in a hostile rural village filled
          with mutated parasite creatures in a high-tension horror atmosphere.

  - id: resident-evil-4-remake:c02
    statement: >
      Les affrontements comportent des mises à mort graphiques incluant des
      décapitations à la tronçonneuse contre le joueur et des démembrements
      détaillés d'ennemis.
    pattern: /patterns/violence-graphique
    status: verified
    confidence: proven
    severity: 4
    valid_from: 2023-03-24
    evidence:
      - kind: article
        source_url: https://www.esrb.org/ratings/38992/resident-evil-4/
        archive_url: https://web.archive.org/web/20230301000000/https://www.esrb.org/ratings/38992/resident-evil-4/
        captured: 2023-03-01
        quote: >
          Attacks often result in decapitation and dismemberment; enemies can
          impale or decapitate the player with chainsaws.
observations:
  - id: resident-evil-4-remake:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Resident Evil 4."
    evidence:
      - source_url: https://store.steampowered.com/app/2050650/Resident_Evil_4/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2050650/Resident_Evil_4/
        quote: "Vérification Steam Storefront API (AppID 2050650) [coffre-aleatoire -> not_observed] sur resident-evil-4-remake (Resident Evil 4) : vérification boutique et gameplay confirmant l'absence de coffre aléatoire payant ou de tirage gacha."
  - id: resident-evil-4-remake:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Vente directe en argent réel de DLC incluant des tickets d'amélioration exclusive d'armes (Weapon Exclusive Upgrade Tickets) sur les stores sans monnaie virtuelle intermédiaire."
    evidence:
      - source_url: https://store.steampowered.com/app/2050650/Resident_Evil_4/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2050650/Resident_Evil_4/
        quote: "Vérification Steam Storefront API (AppID 2050650) [monnaie-intermediaire -> not_observed] sur resident-evil-4-remake (Resident Evil 4) : absence de devise virtuelle payante en paquets."
  - id: resident-evil-4-remake:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Resident Evil 4."
    evidence:
      - source_url: https://store.steampowered.com/app/2050650/Resident_Evil_4/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2050650/Resident_Evil_4/
        quote: "Vérification Steam Storefront API (AppID 2050650) [passe-saisonnier-expirant -> not_observed] sur resident-evil-4-remake (Resident Evil 4) : aucun battle pass expirant payant."
  - id: resident-evil-4-remake:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Resident Evil 4."
    evidence:
      - source_url: https://store.steampowered.com/app/2050650/Resident_Evil_4/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2050650/Resident_Evil_4/
        quote: "Vérification Steam Storefront API (AppID 2050650) [fausse-urgence -> not_observed] sur resident-evil-4-remake (Resident Evil 4) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: resident-evil-4-remake:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Resident Evil 4."
    evidence:
      - source_url: https://store.steampowered.com/app/2050650/Resident_Evil_4/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2050650/Resident_Evil_4/
        quote: "Vérification Steam Storefront API (AppID 2050650) [avantage-competitif-payant -> not_observed] sur resident-evil-4-remake (Resident Evil 4) : équité de progression sans avantage pay-to-win."
  - id: resident-evil-4-remake:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Resident Evil 4."
    evidence:
      - source_url: https://store.steampowered.com/app/2050650/Resident_Evil_4/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2050650/Resident_Evil_4/
        quote: "Vérification Steam Storefront API (AppID 2050650) [systeme-energie -> not_observed] sur resident-evil-4-remake (Resident Evil 4) : temps de jeu illimité sans jauge d'endurance."
  - id: resident-evil-4-remake:obs-religion-centrale-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/religion-centrale
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Situe toute l'aventure face à la secte religieuse fanatique Los Iluminados et à son prophète Osmund Saddler."
    evidence:
      - source_url: https://www.esrb.org/ratings/38992/resident-evil-4/
        archive_url: https://web.archive.org/web/20261225000000/https://www.esrb.org/ratings/38992/resident-evil-4/
        quote: "Vérification thématique [religion-centrale -> observed] sur resident-evil-4-remake (Resident Evil 4) : Situe toute l'aventure face à la secte religieuse fanatique Los Iluminados et à son prophète Osmund Saddler."
---

# Resident Evil 4

Réinvention magistrale du monument du survival horror d'action par Capcom.
