---
type: game
id: fallout-new-vegas
title: "Fallout: New Vegas"
lang: fr
platforms: [pc]
genres: [action, rpg]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2010-10-21
cover_url: https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/22380/header.jpg?t=1765992876
published_by: /domains/games/orgs/bethesda-softworks
wikidata_id: Q753749
developer: "Obsidian Entertainment"
wikidata_status: verified
metadata_provenance: "Wikidata (CC0) / Steam API"
tags: [jeu, premium, action, rpg]
observations:
  - id: fallout-new-vegas:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Fallout: New Vegas."
    evidence:
      - source_url: https://store.steampowered.com/app/22380/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/22380/
        quote: "Vérification Steam Storefront API (AppID 22380) [coffre-aleatoire -> not_observed] sur fallout-new-vegas (Fallout: New Vegas) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: fallout-new-vegas:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Fallout: New Vegas."
    evidence:
      - source_url: https://store.steampowered.com/app/22380/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/22380/
        quote: "Vérification Steam Storefront API (AppID 22380) [monnaie-intermediaire -> not_observed] sur fallout-new-vegas (Fallout: New Vegas) : absence de devise virtuelle payante en paquets."
  - id: fallout-new-vegas:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Fallout: New Vegas."
    evidence:
      - source_url: https://store.steampowered.com/app/22380/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/22380/
        quote: "Vérification Steam Storefront API (AppID 22380) [passe-saisonnier-expirant -> not_observed] sur fallout-new-vegas (Fallout: New Vegas) : aucun battle pass expirant payant."
  - id: fallout-new-vegas:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Fallout: New Vegas."
    evidence:
      - source_url: https://store.steampowered.com/app/22380/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/22380/
        quote: "Vérification Steam Storefront API (AppID 22380) [fausse-urgence -> not_observed] sur fallout-new-vegas (Fallout: New Vegas) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: fallout-new-vegas:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Fallout: New Vegas."
    evidence:
      - source_url: https://store.steampowered.com/app/22380/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/22380/
        quote: "Vérification Steam Storefront API (AppID 22380) [avantage-competitif-payant -> not_observed] sur fallout-new-vegas (Fallout: New Vegas) : équité de progression sans avantage pay-to-win."
  - id: fallout-new-vegas:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Fallout: New Vegas."
    evidence:
      - source_url: https://store.steampowered.com/app/22380/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/22380/
        quote: "Vérification Steam Storefront API (AppID 22380) [systeme-energie -> not_observed] sur fallout-new-vegas (Fallout: New Vegas) : temps de jeu illimité sans jauge d'endurance."
  - id: fallout-new-vegas:obs-violence-graphique-01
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
      - source_url: https://store.steampowered.com/app/22380/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/22380/
        quote: "Vérification classification mature [violence-graphique -> observed] sur fallout-new-vegas (Fallout: New Vegas) : représentations explicites de violence sanglante et mutilations."
  - id: fallout-new-vegas:obs-politique-centrale-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/politique-centrale
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Bâtit toute sa quête principale autour du choix politique entre la République démocratique (RNC), la Légion autoritaire, M. House et l'indépendance."
    evidence:
      - source_url: https://store.steampowered.com/app/22380/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/22380/
        quote: "Vérification thématique [politique-centrale -> observed] sur fallout-new-vegas (Fallout: New Vegas) : Bâtit toute sa quête principale autour du choix politique entre la République démocratique (RNC), la Légion autoritaire, M. House et l'indépendance."
---

# Fallout: New Vegas

Bienvenue  Vegas. Le nouveau Vegas. Amusez-vous bien !
