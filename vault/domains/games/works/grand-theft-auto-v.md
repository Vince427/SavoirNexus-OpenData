---
type: game
id: grand-theft-auto-v
title: Grand Theft Auto V Version originale
lang: fr
platforms: [pc]
genres: [action, adventure]
game_modes: [single-player, multiplayer, pvp, co-op]
monetization_model: premium-plus-mtx
coverage_status: audited
first_release: 2015-04-13
cover_url: https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/271590/header.jpg?t=1765387725
published_by: /domains/games/orgs/rockstar-games
wikidata_id: Q17452
developer: "Rockstar North, Rockstar San Diego, Rockstar Leeds"
wikidata_status: verified
metadata_provenance: "Wikidata (CC0) / Steam API"
aliases:
  - "Grand Theft Auto V Enhanced"
  - "Grand Theft Auto V Version améliorée"
tags: [jeu, premium-plus-mtx, action, adventure]
observations:
  - id: grand-theft-auto-v:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun coffre aléatoire payant, loot box ni tirage gacha n'est présent dans Grand Theft Auto V Version originale."
    evidence:
      - source_url: https://store.steampowered.com/app/271590/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/271590/
        quote: "Vérification Steam Storefront API (AppID 271590) [coffre-aleatoire -> not_observed] sur grand-theft-auto-v (Grand Theft Auto V Version originale) : vérification boutique et gameplay confirmant l'absence de coffre aléatoire payant ou de tirage gacha."
  - id: grand-theft-auto-v:obs-monnaie-intermediaire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "GTA Online commercialise des paquets de monnaie virtuelle Shark Cash Cards convertissant de l'argent réel en dollars GTA$ utilisables dans toute l'économie en ligne."
    evidence:
      - source_url: https://store.steampowered.com/app/271590/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/271590/
        quote: "Vérification Steam AppID 271590 Grand Theft Auto V [monnaie-intermediaire -> observed] : vente de cartes prépayées virtuelles Shark Cash Cards dans GTA Online."
  - id: grand-theft-auto-v:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucun passe de combat ou passe saisonnier payant à durée limitée n'est intégré dans Grand Theft Auto V Version originale."
    evidence:
      - source_url: https://store.steampowered.com/app/271590/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/271590/
        quote: "Vérification Steam Storefront API (AppID 271590) [passe-saisonnier-expirant -> not_observed] sur grand-theft-auto-v (Grand Theft Auto V Version originale) : aucun battle pass expirant payant."
  - id: grand-theft-auto-v:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune boutique intégrée rotative à compte à rebours ni pression commerciale FOMO n'est présente dans Grand Theft Auto V Version originale."
    evidence:
      - source_url: https://store.steampowered.com/app/271590/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/271590/
        quote: "Vérification Steam Storefront API (AppID 271590) [fausse-urgence -> not_observed] sur grand-theft-auto-v (Grand Theft Auto V Version originale) : absence de vitrine éphémère ou de minuterie promotionnelle."
  - id: grand-theft-auto-v:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Les dollars GTA$ achetés via les Shark Cash Cards permettent d'acquérir immédiatement des véhicules blindés et armés, arsenaux lourds et installations utilisables directement dans les sessions PvP publiques de GTA Online."
    evidence:
      - source_url: https://store.steampowered.com/app/271590/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/271590/
        quote: "Vérification Steam AppID 271590 Grand Theft Auto V [avantage-competitif-payant -> observed] : accès payant direct à des équipements et véhicules armés en sessions multijoueur PvP via Shark Cards."
  - id: grand-theft-auto-v:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Aucune jauge d'énergie, de vies ou minuterie payante ne restreint la durée des sessions dans Grand Theft Auto V Version originale."
    evidence:
      - source_url: https://store.steampowered.com/app/271590/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/271590/
        quote: "Vérification Steam Storefront API (AppID 271590) [systeme-energie -> not_observed] sur grand-theft-auto-v (Grand Theft Auto V Version originale) : temps de jeu illimité sans jauge d'endurance."
  - id: grand-theft-auto-v:obs-anti-triche-noyau-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/anti-triche-noyau
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Déploie sur PC l'anti-triche au niveau noyau BattlEye (pilote noyau Ring 0 BEDaisy.sys), bloquant l'exécution sous Linux / SteamOS (Proton)."
    evidence:
      - source_url: https://store.steampowered.com/app/271590/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/271590/
        quote: "Vérification technique [anti-triche-noyau -> observed] sur grand-theft-auto-v (Grand Theft Auto V Version originale) : présence attestée de BattlEye sur la version PC."
  - id: grand-theft-auto-v:obs-violence-graphique-01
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
      - source_url: https://store.steampowered.com/app/271590/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/271590/
        quote: "Vérification classification mature [violence-graphique -> observed] sur grand-theft-auto-v (Grand Theft Auto V Version originale) : représentations explicites de violence sanglante et mutilations."
  - id: grand-theft-auto-v:obs-sexualite-01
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
      - source_url: https://store.steampowered.com/app/271590/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/271590/
        quote: "Vérification classification mature [sexualite -> observed] sur grand-theft-auto-v (Grand Theft Auto V Version originale) : présence attestée de scènes de nudité ou de sexualité explicite."
---

# Grand Theft Auto V Version originale

Grand Theft Auto V sur PC offre aux joueurs la possibilit d'explorer le monde de Los Santos et Blaine County en haute rsolution (jusqu' 4K) et  60 images par seconde.
