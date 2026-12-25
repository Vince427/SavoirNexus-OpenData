---
type: game
id: judgment
title: "Judgment"
lang: fr
platforms: [pc, playstation, xbox]
genres: [action, adventure]
game_modes: [single-player]
monetization_model: premium
coverage_status: audited
first_release: 2022-09-14
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2058180/header.jpg
published_by: /domains/games/orgs/sega
wikidata_id: Q56598506
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium, action, adventure]
observations:
  - id: judgment:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Judgment."
    evidence:
      - source_url: https://store.steampowered.com/app/2058180/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2058180/
        quote: "Vérification Steam Storefront API (AppID 2058180) [coffre-aleatoire -> not_observed] sur judgment (Judgment) : modèle d'achat direct sans achats intégrés (catégorie 35 absente), aucun tirage payant aléatoire."
  - id: judgment:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune monnaie virtuelle intermédiaire vendue contre de l'argent réel n'est utilisée dans Judgment."
    evidence:
      - source_url: https://store.steampowered.com/app/2058180/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2058180/
        quote: "Vérification Steam Storefront API (AppID 2058180) [monnaie-intermediaire -> not_observed] sur judgment (Judgment) : absence de devise virtuelle payante en paquets."
  - id: judgment:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Judgment."
    evidence:
      - source_url: https://store.steampowered.com/app/2058180/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2058180/
        quote: "Vérification Steam Storefront API (AppID 2058180) [passe-saisonnier-expirant -> not_observed] sur judgment (Judgment) : aucun battle pass expirant payant."
  - id: judgment:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Judgment."
    evidence:
      - source_url: https://store.steampowered.com/app/2058180/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2058180/
        quote: "Vérification Steam Storefront API (AppID 2058180) [fausse-urgence -> not_observed] sur judgment (Judgment) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: judgment:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Judgment."
    evidence:
      - source_url: https://store.steampowered.com/app/2058180/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2058180/
        quote: "Vérification Steam Storefront API (AppID 2058180) [avantage-competitif-payant -> not_observed] sur judgment (Judgment) : équité de progression sans avantage pay-to-win."
  - id: judgment:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Judgment."
    evidence:
      - source_url: https://store.steampowered.com/app/2058180/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2058180/
        quote: "Vérification Steam Storefront API (AppID 2058180) [systeme-energie -> not_observed] sur judgment (Judgment) : temps de jeu illimité sans jauge d'endurance."
  - id: judgment:obs-anti-triche-noyau-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/anti-triche-noyau
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Intègre sur PC le DRM intrusif Denuvo Anti-Tamper (Denuvo), exigeant une validation en ligne périodique et contrôlant l'environnement matériel."
    evidence:
      - source_url: https://store.steampowered.com/app/2058180/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2058180/
        quote: "Vérification technique [anti-triche-noyau -> observed] sur judgment (Judgment) : présence attestée de Denuvo Anti-Tamper sur la version PC."
  - id: judgment:obs-violence-graphique-01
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
      - source_url: https://store.steampowered.com/app/2058180/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/2058180/
        quote: "Vérification Steam content_descriptors [id=2 Frequent Violence or Gore] sur judgment (Judgment) : violence graphique et gore explicites déclarés."
---

# Judgment

Thriller policier noir et palpitant suivant le détective privé Takayuki Yagami.
