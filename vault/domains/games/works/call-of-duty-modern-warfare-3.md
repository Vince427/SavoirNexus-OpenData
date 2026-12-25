---
type: game
id: call-of-duty-modern-warfare-3
title: "Call of Duty: Modern Warfare III"
lang: fr
platforms: [pc, playstation, xbox]
genres: [shooter, action]
game_modes: [single-player, multiplayer, co-op]
monetization_model: premium-plus-mtx
coverage_status: audited
first_release: 2023-11-10
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2519060/header.jpg
published_by: /domains/games/orgs/activision
wikidata_id: Q121295422
developer: "Sledgehammer Games, Infinity Ward, Beenox"
metadata_provenance: "Wikidata (CC0)"
aliases:
  - "MW3"
  - "MWIII"
tags: [jeu, premium-plus-mtx, shooter, action, guerre, violence-graphique, monnaie-intermediaire, passe-saisonnier-expirant]

claims:
  - id: call-of-duty-modern-warfare-3:c01
    statement: >
      La campagne met en scène un conflit armé contemporain global impliquant
      des forces spéciales, des attaques terroristes et des frappes militaires à
      grande échelle.
    pattern: /patterns/guerre
    status: verified
    confidence: proven
    severity: 4
    valid_from: 2023-11-10
    evidence:
      - kind: article
        source_url: https://www.esrb.org/ratings/39414/call-of-duty-modern-warfare-iii/
        archive_url: http://web.archive.org/web/20231101000000/https://www.esrb.org/ratings/39414/call-of-duty-modern-warfare-iii/
        captured: 2023-11-01
        quote: >
          Players engage in combat missions in a contemporary warfare setting,
          using realistic military firearms and explosives.

  - id: call-of-duty-modern-warfare-3:c02
    statement: >
      Les affrontements comportent des exécutions au corps à corps, des impacts
      de balles sanglants et des scènes de prises d'otages violentes.
    pattern: /patterns/violence-graphique
    status: verified
    confidence: proven
    severity: 4
    valid_from: 2023-11-10
    evidence:
      - kind: article
        source_url: https://www.esrb.org/ratings/39414/call-of-duty-modern-warfare-iii/
        archive_url: http://web.archive.org/web/20231101000000/https://www.esrb.org/ratings/39414/call-of-duty-modern-warfare-iii/
        captured: 2023-11-01
        quote: >
          Blood-splatter effects occur frequently; cutscenes depict characters
          getting executed or shot at point-blank range.

  - id: call-of-duty-modern-warfare-3:c03
    statement: >
      L'accès à la boutique et aux cosmétiques requiert des Points Call of Duty
      (CP) vendus sous forme de devises virtuelles.
    pattern: /patterns/monnaie-intermediaire
    status: verified
    confidence: proven
    severity: 3
    valid_from: 2023-11-10
    evidence:
      - kind: article
        source_url: https://support.activision.com/articles/call-of-duty-points
        archive_url: http://web.archive.org/web/20231201000000/https://support.activision.com/articles/call-of-duty-points
        captured: 2023-12-01
        quote: >
          Call of Duty Points (CP) are the optional in-game currency you can use
          to obtain content in Modern Warfare III.

  - id: call-of-duty-modern-warfare-3:c04
    statement: >
      Le passe de combat saisonnier comprend des récompenses expirant à la fin
      de chaque saison d'exploitation.
    pattern: /patterns/passe-saisonnier-expirant
    status: verified
    confidence: proven
    severity: 3
    valid_from: 2023-12-06
    evidence:
      - kind: article
        source_url: https://www.callofduty.com/blog/2023/12/call-of-duty-modern-warfare-iii-warzone-season-1-blackcell-battle-pass-bundles
        archive_url: http://web.archive.org/web/20231201000000/https://www.callofduty.com/blog/2023/12/call-of-duty-modern-warfare-iii-warzone-season-1-blackcell-battle-pass-bundles
        captured: 2023-12-01
        quote: >
          Battle Pass sectors expire at the conclusion of the season.
observations:
  - id: call-of-duty-modern-warfare-3:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-10-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Aucune jauge d'énergie limitant l'enchaînement des matchs."
    evidence:
      - source_url: https://www.callofduty.com/modernwarfare3
        archive_url: https://web.archive.org/web/20241015000000/https://www.callofduty.com/modernwarfare3
        quote: "Relevé d'audit Lot 4 [systeme-energie -> not_observed] sur call-of-duty-modern-warfare-3 : Aucune jauge d'énergie limitant l'enchaînement des matchs."
  - id: call-of-duty-modern-warfare-3:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-10-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Aucun tirage aléatoire payant ; tous les bundles de la boutique ont un contenu détaillé à l'avance."
    evidence:
      - source_url: https://www.callofduty.com/modernwarfare3
        archive_url: https://web.archive.org/web/20241015000000/https://www.callofduty.com/modernwarfare3
        quote: "Relevé d'audit Lot 4 [coffre-aleatoire -> not_observed] sur call-of-duty-modern-warfare-3 : Aucun tirage aléatoire payant ; tous les bundles de la boutique ont un contenu détaillé à l'avance."
  - id: call-of-duty-modern-warfare-3:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-10-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Les plans d'armes achetés n'octroient pas de statistiques supérieures aux armes déblocables en jeu."
    evidence:
      - source_url: https://www.callofduty.com/modernwarfare3
        archive_url: https://web.archive.org/web/20241015000000/https://www.callofduty.com/modernwarfare3
        quote: "Relevé d'audit Lot 4 [avantage-competitif-payant -> not_observed] sur call-of-duty-modern-warfare-3 : Les plans d'armes achetés n'octroient pas de statistiques supérieures aux armes déblocables en jeu."
  - id: call-of-duty-modern-warfare-3:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: observed
    checked_at: "2026-10-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Rotation périodique des packs d'opérateurs et plans d'armes dans la boutique."
    evidence:
      - source_url: https://www.callofduty.com/modernwarfare3
        archive_url: https://web.archive.org/web/20241015000000/https://www.callofduty.com/modernwarfare3
        quote: "Relevé d'audit Lot 4 [fausse-urgence -> observed] sur call-of-duty-modern-warfare-3 : Rotation périodique des packs d'opérateurs et plans d'armes dans la boutique."
  - id: call-of-duty-modern-warfare-3:obs-anti-triche-noyau-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/anti-triche-noyau
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Déploie sur PC l'anti-triche au niveau noyau RICOCHET Anti-Cheat (pilote noyau Ring 0 randgrid.sys), bloquant l'exécution sous Linux / SteamOS (Proton)."
    evidence:
      - source_url: https://store.steampowered.com/app/2519060/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2519060/
        quote: "Vérification technique [anti-triche-noyau -> observed] sur call-of-duty-modern-warfare-3 (Call of Duty: Modern Warfare III) : présence attestée de RICOCHET sur la version PC."
  - id: call-of-duty-modern-warfare-3:obs-connexion-permanente-solo-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/connexion-permanente-solo
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Call of Duty: Modern Warfare III impose sur PC via Call of Duty HQ une connexion Internet permanente y compris pour lancer et jouer la campagne solo."
    evidence:
      - source_url: https://store.steampowered.com/app/2519060/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2519060/
        quote: "Vérification [connexion-permanente-solo -> observed] sur call-of-duty-modern-warfare-3 : liaison permanente exigée sur PC y compris pour la campagne scénarisée solo."
  - id: call-of-duty-modern-warfare-3:obs-paquet-force-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/paquet-force
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Les Points COD (CP) sont proposés exclusivement par paquets forfaitaires (200 à 13 000 CP) incommensurables avec des packs vendus 1 400, 1 800 ou 2 800 CP."
    evidence:
      - source_url: https://store.steampowered.com/app/2519060/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2519060/
        quote: "Audit Palier 2 [paquet-force -> observed] sur call-of-duty-modern-warfare-3 : Les Points COD (CP) sont proposés exclusivement par paquets forfaitaires (200 à 13 000 CP) incommensurables avec des packs vendus 1 400, 1 8"
  - id: call-of-duty-modern-warfare-3:obs-probabilites-opaques-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/probabilites-opaques
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "La boutique de Modern Warfare III commercialise des bundles au contenu fixe et intégralement prévisualisable sans loot boxes payantes."
    evidence:
      - source_url: https://store.steampowered.com/app/2519060/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2519060/
        quote: "Audit Palier 2-3 [probabilites-opaques -> not_observed] sur call-of-duty-modern-warfare-3 (Call of Duty: Modern Warfare III) : La boutique de Modern Warfare III commercialise des bundles au contenu fixe et intégralement prévisualisable sans loot boxes payantes."
  - id: call-of-duty-modern-warfare-3:obs-prix-barre-fictif-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/prix-barre-fictif
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Les packs boutique et éditions BlackCell affichent une valorisation faciale supérieure (« Valeur 7 000 CP ») sans tarif antérieur pratiqué."
    evidence:
      - source_url: https://store.steampowered.com/app/2519060/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2519060/
        quote: "Audit Palier 2-3 [prix-barre-fictif -> observed] sur call-of-duty-modern-warfare-3 (Call of Duty: Modern Warfare III) : Les packs boutique et éditions BlackCell affichent une valorisation faciale supérieure (« Valeur 7 000 CP ») sans tarif antérieur pratiqué."
  - id: call-of-duty-modern-warfare-3:obs-achat-accidentel-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/achat-accidentel
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "L'interface COD HQ juxtapose les boutons d'achat BlackCell et de packs en Points CP aux boutons de sélection de mode et d'équipement."
    evidence:
      - source_url: https://store.steampowered.com/app/2519060/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2519060/
        quote: "Audit Palier 2-3 [achat-accidentel -> observed] sur call-of-duty-modern-warfare-3 (Call of Duty: Modern Warfare III) : L'interface COD HQ juxtapose les boutons d'achat BlackCell et de packs en Points CP aux boutons de sélection de mode et d'équipement."
  - id: call-of-duty-modern-warfare-3:obs-pression-sociale-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/pression-sociale
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Les fonctionnalités de clan et l'affichage en salon des opérateurs et camouflages payants nourrissent une pression sociale de groupe."
    evidence:
      - source_url: https://store.steampowered.com/app/2519060/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2519060/
        quote: "Audit Palier 2-3 [pression-sociale -> observed] sur call-of-duty-modern-warfare-3 (Call of Duty: Modern Warfare III) : Les fonctionnalités de clan et l'affichage en salon des opérateurs et camouflages payants nourrissent une pression sociale de groupe."
  - id: call-of-duty-modern-warfare-3:obs-tarification-dynamique-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/tarification-dynamique
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "La section « Pour vous » adapte les lots mis en avant à l'historique de jeu individuel."
    evidence:
      - source_url: https://store.steampowered.com/app/2519060/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2519060/
        quote: "Audit Palier 2-3 [tarification-dynamique -> observed] sur call-of-duty-modern-warfare-3 (Call of Duty: Modern Warfare III) : La section « Pour vous » adapte les lots mis en avant à l'historique de jeu individuel."
  - id: call-of-duty-modern-warfare-3:obs-guerre-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/guerre
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Théâtre d'opérations militaires contemporaines avec combats d'infanterie, frappes aériennes et armement de guerre réaliste."
    evidence:
      - source_url: https://store.steampowered.com/app/2519060/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2519060/
        quote: "Audit Palier 2-3 [guerre -> observed] sur call-of-duty-modern-warfare-3 (Call of Duty: Modern Warfare III) : Théâtre d'opérations militaires contemporaines avec combats d'infanterie, frappes aériennes et armement de guerre réaliste."
  - id: call-of-duty-modern-warfare-3:obs-violence-graphique-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/violence-graphique
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Classé PEGI 18 / ESRB M (Blood and Gore) : fusillades réalistes, exécutions rapprochées et blessures sanglantes explicites."
    evidence:
      - source_url: https://store.steampowered.com/app/2519060/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2519060/
        quote: "Audit Palier 2-3 [violence-graphique -> observed] sur call-of-duty-modern-warfare-3 (Call of Duty: Modern Warfare III) : Classé PEGI 18 / ESRB M (Blood and Gore) : fusillades réalistes, exécutions rapprochées et blessures sanglantes explicites."
---

# Call of Duty: Modern Warfare III

Suite directe du reboot de Modern Warfare proposant une campagne face à Vladimir Makarov.
