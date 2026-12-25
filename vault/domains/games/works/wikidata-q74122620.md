---
type: game
id: wikidata-q74122620
title: "Splitgate"
lang: fr
platforms: [pc, playstation, xbox]
genres: [shooter, action]
game_modes: [multiplayer, pvp]
monetization_model: free-to-play
publication_status: released
coverage_status: audited
wikidata_id: Q74122620
developer: "1047 Games"
metadata_provenance: "Wikidata (CC0)"
first_release: 2019-05-24
cover_url: "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/677620/header.jpg"
tags: [jeu, audited, released, shooter]
observations:
  - id: wikidata-q74122620:obs-coffre-aleatoire-01
    criterion: coffre-aleatoire
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-wikidata-2017-2019-batch-audit.md
    statement: "Les Drops aléatoires proviennent des défis gratuits et passes sans vente directe de caisses payantes à l'unité."
    evidence:
      - source_url: https://store.steampowered.com/app/677620/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/677620/
        quote: "Relevé d'audit [coffre-aleatoire -> not_observed] sur wikidata-q74122620 : cosmétiques payants vendus directement sans loot boxes."
  - id: wikidata-q74122620:obs-monnaie-intermediaire-01
    criterion: monnaie-intermediaire
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-wikidata-2017-2019-batch-audit.md
    statement: "Boutique en jeu adossée à la monnaie virtuelle intermédiaire Splitcoins vendue par paquets payants."
    evidence:
      - source_url: https://store.steampowered.com/app/677620/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/677620/
        quote: "Relevé d'audit [monnaie-intermediaire -> observed] sur wikidata-q74122620 : achats d'articles et passes via Splitcoins."
  - id: wikidata-q74122620:obs-passe-saisonnier-expirant-01
    criterion: passe-saisonnier-expirant
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-wikidata-2017-2019-batch-audit.md
    statement: "Battle Pass saisonnier payant avec paliers à durée limitée."
    evidence:
      - source_url: https://store.steampowered.com/app/677620/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/677620/
        quote: "Relevé d'audit [passe-saisonnier-expirant -> observed] sur wikidata-q74122620 : Battle Pass à expiration saisonnière."
  - id: wikidata-q74122620:obs-fausse-urgence-01
    criterion: fausse-urgence
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-wikidata-2017-2019-batch-audit.md
    statement: "Boutique d'objets à rotation quotidienne et hebdomadaire avec comptes à rebours."
    evidence:
      - source_url: https://store.steampowered.com/app/677620/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/677620/
        quote: "Relevé d'audit [fausse-urgence -> observed] sur wikidata-q74122620 : vitrine cosmétique à rotation sous minuterie."
  - id: wikidata-q74122620:obs-avantage-competitif-payant-01
    criterion: avantage-competitif-payant
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-wikidata-2017-2019-batch-audit.md
    statement: "Achats strictement cosmétiques ; toutes les armes sont identiques en arène."
    evidence:
      - source_url: https://store.steampowered.com/app/677620/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/677620/
        quote: "Relevé d'audit [avantage-competitif-payant -> not_observed] sur wikidata-q74122620 : skins d'armes sans bonus statistique."
  - id: wikidata-q74122620:obs-systeme-energie-01
    criterion: systeme-energie
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-wikidata-2017-2019-batch-audit.md
    statement: "Aucune jauge d'énergie ne limite le nombre de matchs."
    evidence:
      - source_url: https://store.steampowered.com/app/677620/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/677620/
        quote: "Relevé d'audit [systeme-energie -> not_observed] sur wikidata-q74122620 : parties classées et rapides illimitées."
  - id: wikidata-q74122620:obs-anti-triche-noyau-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/anti-triche-noyau
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Déploie sur PC l'anti-triche au niveau noyau EQU8 Anti-Cheat (pilote noyau Ring 0 equ8_helper.sys)."
    evidence:
      - source_url: https://store.steampowered.com/app/677620/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/677620/
        quote: "Vérification technique [anti-triche-noyau -> observed] sur wikidata-q74122620 (Splitgate) : présence attestée de EQU8 sur la version PC."
  - id: wikidata-q74122620:obs-paquet-force-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/paquet-force
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Les Splitcoins de Splitgate sont vendus par paliers fixes (500, 1 000, 2 200) décalés du prix des tenues boutique (1 200 à 1 800 Splitcoins)."
    evidence:
      - source_url: https://store.steampowered.com/app/677620/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/677620/
        quote: "Audit Palier 2-3 [paquet-force -> observed] sur wikidata-q74122620 (Splitgate) : Les Splitcoins de Splitgate sont vendus par paliers fixes (500, 1 000, 2 200) décalés du prix des tenues boutique (1 200 à 1 800 Splitcoins)."
  - id: wikidata-q74122620:obs-probabilites-opaques-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/probabilites-opaques
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "La boutique de Splitgate vend des skins d'armes et d'armures identifiés à prix ferme sans coffres aléatoires payants."
    evidence:
      - source_url: https://store.steampowered.com/app/677620/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/677620/
        quote: "Audit Palier 2-3 [probabilites-opaques -> not_observed] sur wikidata-q74122620 (Splitgate) : La boutique de Splitgate vend des skins d'armes et d'armures identifiés à prix ferme sans coffres aléatoires payants."
---

# Splitgate

FPS arène à portails développé par 1047 Games (mai 2019), en *free-to-play* avec Splitcoins, Battle Pass et boutique cosmétique rotative.
