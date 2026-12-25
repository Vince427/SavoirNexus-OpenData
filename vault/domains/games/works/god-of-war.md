---
type: game
id: god-of-war
title: God of War
lang: fr
platforms: [pc]
genres: [action, adventure, rpg]
game_modes: [single-player]
monetization_model: premium
cover_url: https://images.gog-statics.com/373a2f94eb35e1fb653999a3620c78d94f17d9db50191596a61c8a566374e3b7.png
coverage_status: audited
first_release: 2022-01-14
published_by: /domains/games/orgs/playstation-publishing-llc
wikidata_id: Q24576839
wikidata_status: verified
metadata_provenance: "Wikidata (CC0) / Steam API"
tags: [jeu, premium, action, adventure, rpg]
observations:
  - id: god-of-war:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans God of War."
    evidence:
      - source_url: https://store.steampowered.com/app/1593500/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1593500/
        quote: "Vérification Steam Storefront officiel [coffre-aleatoire -> not_observed] sur god-of-war (God of War) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: god-of-war:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans God of War."
    evidence:
      - source_url: https://store.steampowered.com/app/1593500/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1593500/
        quote: "Vérification Steam Storefront officiel [monnaie-intermediaire -> not_observed] sur god-of-war (God of War) : absence de devise virtuelle payante en paquets."
  - id: god-of-war:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans God of War."
    evidence:
      - source_url: https://store.steampowered.com/app/1593500/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1593500/
        quote: "Vérification Steam Storefront officiel [passe-saisonnier-expirant -> not_observed] sur god-of-war (God of War) : aucun battle pass expirant payant."
  - id: god-of-war:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans God of War."
    evidence:
      - source_url: https://store.steampowered.com/app/1593500/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1593500/
        quote: "Vérification Steam Storefront officiel [fausse-urgence -> not_observed] sur god-of-war (God of War) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: god-of-war:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans God of War."
    evidence:
      - source_url: https://store.steampowered.com/app/1593500/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1593500/
        quote: "Vérification Steam Storefront officiel [avantage-competitif-payant -> not_observed] sur god-of-war (God of War) : équité de progression sans avantage pay-to-win."
  - id: god-of-war:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans God of War."
    evidence:
      - source_url: https://store.steampowered.com/app/1593500/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1593500/
        quote: "Vérification Steam Storefront officiel [systeme-energie -> not_observed] sur god-of-war (God of War) : temps de jeu illimité sans jauge d'endurance."
  - id: god-of-war:obs-violence-graphique-01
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
      - source_url: https://store.steampowered.com/app/1593500/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1593500/
        quote: "Vérification classification mature [violence-graphique -> observed] sur god-of-war (God of War) : représentations explicites de violence sanglante et mutilations."
---

# God of War

Sa vengeance contre les dieux de l'Olympe tant bien derrire lui, Kratos vit dsormais comme un simple habitant du royaume des dieux (et des monstres) nordiques. C'est dans ce monde inhospitalier et cruel qu'il doit combattre pour sa survie... et apprendre  son fils  en faire de mme.
