---
type: game
id: limbus-company
title: "Limbus Company"
lang: fr
platforms: [pc, ios, android]
genres: [rpg, strategy, gacha]
game_modes: [single-player]
monetization_model: free-to-play
publication_status: released
coverage_status: audited
metadata_provenance: "Steam Store / SavoirNexus"
first_release: 2023-02-26
cover_url: "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1973530/header.jpg"
tags: [jeu, audited, released, rpg, gacha]
observations:
  - id: limbus-company:obs-coffre-aleatoire-01
    criterion: coffre-aleatoire
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-27"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-pr22-scout-discovery-audit.md
    statement: "Système d'invocations aléatoires « Extraction » consommant de la Lunacy ou des tickets pour obtenir Identités et E.G.O."
    evidence:
      - source_url: https://store.steampowered.com/app/1973530
        archive_url: https://web.archive.org/web/20261127000000/https://store.steampowered.com/app/1973530
        quote: "Relevé d'audit [coffre-aleatoire -> observed] sur limbus-company : bannières gacha Extraction pour tirer Identités et E.G.O."
  - id: limbus-company:obs-monnaie-intermediaire-01
    criterion: monnaie-intermediaire
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-27"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-pr22-scout-discovery-audit.md
    statement: "Utilisation de la Lunacy (avec distinction Paid Lunacy / Free Lunacy) achetée contre argent réel pour les tirages, le Limbus Pass et les recharges."
    evidence:
      - source_url: https://store.steampowered.com/app/1973530
        archive_url: https://web.archive.org/web/20261127000000/https://store.steampowered.com/app/1973530
        quote: "Relevé d'audit [monnaie-intermediaire -> observed] sur limbus-company : packs de Paid Lunacy commercialisés sur Steam et mobile."
  - id: limbus-company:obs-passe-saisonnier-expirant-01
    criterion: passe-saisonnier-expirant
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-27"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-pr22-scout-discovery-audit.md
    statement: "Limbus Pass saisonnier composé d'une piste gratuite et d'une piste payante expirant à chaque changement de saison."
    evidence:
      - source_url: https://store.steampowered.com/app/1973530
        archive_url: https://web.archive.org/web/20261127000000/https://store.steampowered.com/app/1973530
        quote: "Relevé d'audit [passe-saisonnier-expirant -> observed] sur limbus-company : passe saisonnier payant débloquant caisses d'Egoshards et E.G.O."
  - id: limbus-company:obs-fausse-urgence-01
    criterion: fausse-urgence
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-27"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-pr22-scout-discovery-audit.md
    statement: "Événements périodiques « Walpurgis Night » à bannières limitées retirées du pool après échéance et inaccessibles à l'échange direct pendant l'événement."
    evidence:
      - source_url: https://store.steampowered.com/app/1973530
        archive_url: https://web.archive.org/web/20261127000000/https://store.steampowered.com/app/1973530
        quote: "Relevé d'audit [fausse-urgence -> observed] sur limbus-company : bannières temporaires Walpurgis Night à fenêtre restreinte."
  - id: limbus-company:obs-avantage-competitif-payant-01
    criterion: avantage-competitif-payant
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-27"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-pr22-scout-discovery-audit.md
    statement: "Expérience strictement solo PvE dépourvue de mode PvP ou de classement compétitif pay-to-win entre joueurs."
    evidence:
      - source_url: https://store.steampowered.com/app/1973530
        archive_url: https://web.archive.org/web/20261127000000/https://store.steampowered.com/app/1973530
        quote: "Relevé d'audit [avantage-competitif-payant -> not_observed] sur limbus-company : RPG tactique exclusivement solo sans duel PvP."
  - id: limbus-company:obs-systeme-energie-01
    criterion: systeme-energie
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-27"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-pr22-scout-discovery-audit.md
    statement: "Jauge d'énergie Enkephalin consommée pour lancer chapitres, Luxcavations et Mirror Dungeons, rechargeable avec de la Lunacy."
    evidence:
      - source_url: https://store.steampowered.com/app/1973530
        archive_url: https://web.archive.org/web/20261127000000/https://store.steampowered.com/app/1973530
        quote: "Relevé d'audit [systeme-energie -> observed] sur limbus-company : jauge Enkephalin à régénération temporelle et recharge en Lunacy."
  - id: limbus-company:obs-connexion-permanente-solo-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/connexion-permanente-solo
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Limbus Company est un RPG tactique strictement solo dont l'accès au scénario et aux combats exige une connexion permanente aux serveurs Project Moon."
    evidence:
      - source_url: https://store.steampowered.com/app/1973530/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/1973530/
        quote: "Vérification [connexion-permanente-solo -> observed] sur limbus-company : RPG strictement solo nécessitant une connexion permanente aux serveurs Project Moon."
  - id: limbus-company:obs-probabilites-opaques-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/probabilites-opaques
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Les bannières d'Extraction publient avant tirage les probabilités exactes de chaque Identité (2,9 % 000) et E.G.O (1,3 %) ainsi que le système d'échange garanti."
    evidence:
      - source_url: https://store.steampowered.com/app/1973530/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/1973530/
        quote: "Audit Palier 2 [probabilites-opaques -> not_observed] sur limbus-company : Les bannières d'Extraction publient avant tirage les probabilités exactes de chaque Identité (2,9 % 000) et E.G.O (1,3 %) ainsi que le systè"
  - id: limbus-company:obs-paquet-force-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/paquet-force
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "La Lunacy payante de Limbus Company est vendue par paliers fixes (130 à 13 000) décalés du coût du passe (1 300) et des tirages multiples (1 300), laissant des reliquats sur les petits paliers."
    evidence:
      - source_url: https://store.steampowered.com/app/1973530
        archive_url: https://web.archive.org/web/20261127000000/https://store.steampowered.com/app/1973530
        quote: "Audit Palier 2-3 [paquet-force -> observed] sur limbus-company (Limbus Company) : La Lunacy payante de Limbus Company est vendue par paliers fixes (130 à 13 000) décalés du coût du passe (1 300) et des tirages multiples (1 300), laissant des reliquats sur les petits paliers."
  - id: limbus-company:obs-recompense-quotidienne-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/recompense-quotidienne
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Calendriers de connexion quotidienne cumulée lors des événements et campagnes de saison, ainsi qu'un pass mensuel à récupération journalière perdue en cas d'absence."
    evidence:
      - source_url: https://store.steampowered.com/app/1973530
        archive_url: https://web.archive.org/web/20261127000000/https://store.steampowered.com/app/1973530
        quote: "Audit Palier 2-3 [recompense-quotidienne -> observed] sur limbus-company (Limbus Company) : Calendriers de connexion quotidienne cumulée lors des événements et campagnes de saison, ainsi qu'un pass mensuel à récupération journalière perdue en cas d'absence."
---

# Limbus Company

RPG tactique gacha free-to-play de Project Moon (PC, iOS, Android) combinant tirages **Extraction**, **Lunacy**, **Limbus Pass**, bannières limitées **Walpurgis Night** et jauge **Enkephalin**, sans mode PvP (audit Palier 1 : 5/6).
