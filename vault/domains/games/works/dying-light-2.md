---
type: game
id: dying-light-2
title: "Dying Light 2 Stay Human"
lang: fr
platforms: [pc, playstation, xbox]
genres: [action, rpg, survival]
game_modes: [single-player, multiplayer, co-op]
monetization_model: premium-plus-mtx
coverage_status: audited
first_release: 2022-02-04
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/534380/header.jpg
published_by: /domains/games/orgs/techland
wikidata_id: Q55004330
developer: "Techland"
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, premium-plus-mtx, action, rpg, survival]
observations:
  - id: dying-light-2:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Dying Light 2 Stay Human."
    evidence:
      - source_url: https://store.steampowered.com/app/534380/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/534380/
        quote: "Vérification Steam Storefront API (AppID 534380) [coffre-aleatoire -> not_observed] sur dying-light-2 (Dying Light 2 Stay Human) : vérification boutique et gameplay confirmant l'absence de coffre aléatoire payant ou de tirage gacha."
  - id: dying-light-2:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Boutique intégrée (catégorie 35 Achats intégrés sur Steam) utilisant les DL Points, une monnaie virtuelle payante introduite en septembre 2023 pour acheter des lots d'équipements et cosmétiques."
    evidence:
      - source_url: https://store.steampowered.com/app/534380/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/534380/
        quote: "Vérification Steam API AppID 534380 Dying Light 2 Stay Human [monnaie-intermediaire -> observed] : catégorie 35 Achats intégrés et devise virtuelle payante DL Points."
  - id: dying-light-2:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Dying Light 2 Stay Human."
    evidence:
      - source_url: https://store.steampowered.com/app/534380/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/534380/
        quote: "Vérification Steam Storefront API (AppID 534380) [passe-saisonnier-expirant -> not_observed] sur dying-light-2 (Dying Light 2 Stay Human) : aucun battle pass expirant payant."
  - id: dying-light-2:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Dying Light 2 Stay Human."
    evidence:
      - source_url: https://store.steampowered.com/app/534380/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/534380/
        quote: "Vérification Steam Storefront API (AppID 534380) [fausse-urgence -> not_observed] sur dying-light-2 (Dying Light 2 Stay Human) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: dying-light-2:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun achat en argent réel ne procure d'avantage de puissance ou de bonus compétitif dans Dying Light 2 Stay Human."
    evidence:
      - source_url: https://store.steampowered.com/app/534380/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/534380/
        quote: "Vérification Steam Storefront API (AppID 534380) [avantage-competitif-payant -> not_observed] sur dying-light-2 (Dying Light 2 Stay Human) : équité de progression sans avantage pay-to-win."
  - id: dying-light-2:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Dying Light 2 Stay Human."
    evidence:
      - source_url: https://store.steampowered.com/app/534380/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/534380/
        quote: "Vérification Steam Storefront API (AppID 534380) [systeme-energie -> not_observed] sur dying-light-2 (Dying Light 2 Stay Human) : temps de jeu illimité sans jauge d'endurance."
  - id: dying-light-2:obs-paquet-force-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/paquet-force
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Les paliers de packs DL Points (ex. 500, 1 100 points) sont décalés par rapport aux prix de nombreux lots en boutique (ex. 550 ou 750 points), imposant l'achat d'un palier supérieur avec solde résiduel."
    evidence:
      - source_url: https://store.steampowered.com/app/534380/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/534380/
        quote: "Audit boutique Dying Light 2 Stay Human [paquet-force -> observed] : décalage structurel entre paliers de packs DL Points et tarifs des lots cosmétiques."
  - id: dying-light-2:obs-violence-graphique-01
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
      - source_url: https://store.steampowered.com/app/534380/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/534380/
        quote: "Vérification Steam content_descriptors [id=2 Frequent Violence or Gore] sur dying-light-2 (Dying Light 2 Stay Human) : violence graphique et gore explicites déclarés."
---

# Dying Light 2 Stay Human

Action-RPG en monde ouvert dystopique axé sur les choix moraux et le parkour nocturne.
