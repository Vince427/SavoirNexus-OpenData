---
type: game
id: destiny-2
title: "Destiny 2"
lang: fr
platforms: [pc, playstation, xbox]
genres: [shooter, rpg, mmo]
game_modes: [multiplayer, co-op, pvp]
monetization_model: free-to-play
coverage_status: audited
first_release: 2017-09-06
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1085660/header.jpg
published_by: /domains/games/orgs/bungie
wikidata_id: Q29045915
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, free-to-play, shooter, rpg, mmo, passe-saisonnier-expirant, monnaie-intermediaire]

claims:
  - id: destiny-2:c01
    statement: >
      Les passes saisonniers (ou épisodes) comportent 100 paliers de
      récompenses dont la progression n'est plus accessible une fois l'événement
      saisonnier clos.
    pattern: /patterns/passe-saisonnier-expirant
    status: verified
    confidence: proven
    severity: 3
    valid_from: 2019-10-01
    evidence:
      - kind: article
        source_url: https://www.bungie.net/7/en/Seasons
        archive_url: http://web.archive.org/web/20231001000000/https://www.bungie.net/7/en/Seasons
        captured: 2023-10-01
        quote: >
          Season Pass rewards must be earned before the season concludes.

  - id: destiny-2:c02
    statement: >
      L'achat de cosmétiques à la boutique Everversum s'effectue au moyen
      d'Argentum (Silver), monnaie achetable par paliers tarifaires prédéfinis.
    pattern: /patterns/monnaie-intermediaire
    status: verified
    confidence: proven
    severity: 3
    valid_from: 2017-09-06
    evidence:
      - kind: article
        source_url: https://help.bungie.net/hc/en-us/articles/360049498251
        archive_url: http://web.archive.org/web/20231001000000/https://help.bungie.net/hc/en-us/articles/360049498251
        captured: 2023-10-01
        quote: >
          Silver is an in-game currency that can be spent in the Eververse store.
observations:
  - id: destiny-2:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-10-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Sessions de jeu illimitées sans système d'énergie payant."
    evidence:
      - source_url: https://store.steampowered.com/app/1085660/Destiny_2/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1085660/Destiny_2/
        quote: "Relevé d'audit Lot 4 [systeme-energie -> not_observed] sur destiny-2 : Sessions de jeu illimitées sans système d'énergie payant."
  - id: destiny-2:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-10-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Les Engrammes brillants ne sont plus vendus contre de l'Argentum ; la boutique Everversum vend des ornements identifiés."
    evidence:
      - source_url: https://store.steampowered.com/app/1085660/Destiny_2/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1085660/Destiny_2/
        quote: "Relevé d'audit Lot 4 [coffre-aleatoire -> not_observed] sur destiny-2 : Les Engrammes brillants ne sont plus vendus contre de l'Argentum ; la boutique Everversum vend des ornements identifiés."
  - id: destiny-2:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-10-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Les achats en Argentum dans la boutique Everversum sont cosmétiques."
    evidence:
      - source_url: https://store.steampowered.com/app/1085660/Destiny_2/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1085660/Destiny_2/
        quote: "Relevé d'audit Lot 4 [avantage-competitif-payant -> not_observed] sur destiny-2 : Les achats en Argentum dans la boutique Everversum sont cosmétiques."
  - id: destiny-2:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: observed
    checked_at: "2026-10-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Rotation hebdomadaire du catalogue mis en avant dans la boutique Everversum."
    evidence:
      - source_url: https://store.steampowered.com/app/1085660/Destiny_2/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1085660/Destiny_2/
        quote: "Relevé d'audit Lot 4 [fausse-urgence -> observed] sur destiny-2 : Rotation hebdomadaire du catalogue mis en avant dans la boutique Everversum."
  - id: destiny-2:obs-paquet-force-01
    author: savoirnexus-audit
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/paquet-force
    result: observed
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-global-laws-palier2-audit.md
    statement: "Les lots d'Argentum (500, 1 000+100, 2 000+300, 5 000+1 000) ne correspondent pas au tarif de 1 200 Argentum des passes saisonniers (introduit en mai 2023) ni aux ensembles Everversum à 1 500 ou 2 000 Argentum, obligeant l'achat d'un palier supérieur avec solde résiduel captif."
    evidence:
      - source_url: https://www.bungie.net/7/en/Destiny
        archive_url: https://web.archive.org/web/20261219174957/https://www.bungie.net/7/en/Destiny
        quote: "Audit Palier 2 [paquet-force -> observed] sur destiny-2 : paliers d'achat d'Argentum (500 à 6 000) décalés du prix de 1 200 Argentum des saisons et 1 500 Argentum des ensembles Everversum."
  - id: destiny-2:obs-probabilites-opaques-01
    author: savoirnexus-audit
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/probabilites-opaques
    result: not_observed
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-global-laws-palier2-audit.md
    statement: "La boutique Everversum commercialise des ornements et cosmétiques identifiés à prix ferme sans coffre aléatoire payant."
    evidence:
      - source_url: https://www.bungie.net/7/en/Destiny
        archive_url: https://web.archive.org/web/20261219174957/https://www.bungie.net/7/en/Destiny
        quote: "Audit Palier 2 [probabilites-opaques -> not_observed] sur destiny-2 : achats cosmétiques déterministes dans la boutique Everversum sans tirage payant."
  - id: destiny-2:obs-anti-triche-noyau-01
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
      - source_url: https://store.steampowered.com/app/1085660/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/1085660/
        quote: "Vérification technique [anti-triche-noyau -> observed] sur destiny-2 (Destiny 2) : présence attestée de BattlEye sur la version PC."
  - id: destiny-2:obs-connexion-permanente-solo-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/connexion-permanente-solo
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Destiny 2 exige une connexion permanente aux serveurs Bungie y compris pour les campagnes solo ; plusieurs campagnes solo payantes (La Guerre rouge, Renégats) ont en outre été définitivement retirées du jeu (Content Vault)."
    evidence:
      - source_url: https://store.steampowered.com/app/1085660/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/1085660/
        quote: "Vérification [connexion-permanente-solo -> observed] sur destiny-2 : campagnes solo liées aux serveurs Bungie et retrait définitif de campagnes achetées via le Content Vault."
  - id: destiny-2:obs-prix-barre-fictif-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/prix-barre-fictif
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "La boutique Eververse propose des lots saisonniers et d'archives affichant un prix barré d'ancrage dès leur disponibilité."
    evidence:
      - source_url: https://store.steampowered.com/app/1085660/Destiny_2/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1085660/Destiny_2/
        quote: "Audit Palier 2-3 [prix-barre-fictif -> observed] sur destiny-2 (Destiny 2) : La boutique Eververse propose des lots saisonniers et d'archives affichant un prix barré d'ancrage dès leur disponibilité."
  - id: destiny-2:obs-pression-sociale-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/pression-sociale
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Les engrammes et l'XP hebdomadaires de clan ainsi que les créneaux de raids à 6 joueurs rendent visible l'inactivité des membres dans la liste de clan."
    evidence:
      - source_url: https://store.steampowered.com/app/1085660/Destiny_2/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1085660/Destiny_2/
        quote: "Audit Palier 2-3 [pression-sociale -> observed] sur destiny-2 (Destiny 2) : Les engrammes et l'XP hebdomadaires de clan ainsi que les créneaux de raids à 6 joueurs rendent visible l'inactivité des membres dans la liste de clan."
---

# Destiny 2

Jeu de tir à la première personne et MMO d'action cosmique développé par Bungie.
