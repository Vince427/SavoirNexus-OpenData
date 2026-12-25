---
type: game
id: call-of-duty-mobile
wikidata_id: Q64029241
developer: "TiMi Studio Group"
title: "Call of Duty: Mobile"
lang: fr
platforms: [ios, android, pc]
genres: [shooter, action, battle-royale]
game_modes: [multiplayer, pvp]
monetization_model: free-to-play
publication_status: released
coverage_status: audited
first_release: 2019-10-01
cover_url: https://upload.wikimedia.org/wikipedia/commons/b/b1/Call_of_Duty_Mobile_Logo.png
published_by: /domains/games/orgs/activision
storefronts: [app-store]
aliases:
  - "Call of Duty : Mobile"
tags: [jeu, free-to-play, shooter, mobile, passe-saisonnier, coffre-aleatoire]
observations:
  - id: call-of-duty-mobile:obs-coffre-aleatoire-01
    author: observatoire-audit-agent
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: observed
    checked_at: "2026-11-05"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Présence de caisses d'armes aléatoires (Crates) et de tirages au sort à probabilités progressives (Lucky Draws) payants."
    evidence:
      - source_url: https://apps.apple.com/fr/app/call-of-duty-mobile/id1287282214
        archive_url: https://web.archive.org/web/20260901000000/https://apps.apple.com/fr/app/call-of-duty-mobile/id1287282214
        quote: "Achats intégrés incluant des packs de points CP utilisés pour les tirages de caisses d'armes aléatoires et roulettes Lucky Draw."
  - id: call-of-duty-mobile:obs-monnaie-intermediaire-01
    author: observatoire-audit-agent
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: observed
    checked_at: "2026-11-05"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Utilisation des Call of Duty Points (CP), achetés par paliers tarifaires réels créant un reliquat monétaire pour masquer le coût unitaire des articles."
    evidence:
      - source_url: https://apps.apple.com/fr/app/call-of-duty-mobile/id1287282214
        archive_url: https://web.archive.org/web/20260901000000/https://apps.apple.com/fr/app/call-of-duty-mobile/id1287282214
        quote: "Boutique d'achats intégrés proposant des lots de CP (80 CP à 10 800 CP) pour débloquer passes, armes et cosmétiques."
  - id: call-of-duty-mobile:obs-passe-saisonnier-expirant-01
    author: observatoire-audit-agent
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: observed
    checked_at: "2026-11-05"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Passe de combat mensuel (Battle Pass) à 50 paliers avec expiration à chaque fin de saison, sans report des récompenses non débloquées."
    evidence:
      - source_url: https://apps.apple.com/fr/app/call-of-duty-mobile/id1287282214
        archive_url: https://web.archive.org/web/20260901000000/https://apps.apple.com/fr/app/call-of-duty-mobile/id1287282214
        quote: "Passe de combat premium avec chronomètre saisonnier : les récompenses non complétées avant l'échéance sont définitivement perdues."
  - id: call-of-duty-mobile:obs-fausse-urgence-01
    author: observatoire-audit-agent
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: observed
    checked_at: "2026-11-05"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Boutique in-game articulée autour d'offres éphémères quotidiennes et hebdomadaires dotées de décomptes à rebours visuels."
    evidence:
      - source_url: https://apps.apple.com/fr/app/call-of-duty-mobile/id1287282214
        archive_url: https://web.archive.org/web/20260901000000/https://apps.apple.com/fr/app/call-of-duty-mobile/id1287282214
        quote: "Sections du magasin mobile affichant des mentions 'Offre limitée' associées à des minuteurs pour inciter à l'achat immédiat."
  - id: call-of-duty-mobile:obs-avantage-competitif-payant-01
    author: observatoire-audit-agent
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-11-05"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Les armes et accessoires possèdent les mêmes attributs statistiques de base accessibles gratuitement via la progression de niveau."
    evidence:
      - source_url: https://apps.apple.com/fr/app/call-of-duty-mobile/id1287282214
        archive_url: https://web.archive.org/web/20260901000000/https://apps.apple.com/fr/app/call-of-duty-mobile/id1287282214
        quote: "Les plans d'armes payants proposent des variantes visuelles sans altération disproportionnée des statistiques de combat."
  - id: call-of-duty-mobile:obs-systeme-energie-01
    author: observatoire-audit-agent
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-11-05"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Les parties multijoueur classées, occasionnelles et Battle Royale sont jouables sans limitation de carburant ni recharge d'énergie."
    evidence:
      - source_url: https://apps.apple.com/fr/app/call-of-duty-mobile/id1287282214
        archive_url: https://web.archive.org/web/20260901000000/https://apps.apple.com/fr/app/call-of-duty-mobile/id1287282214
        quote: "Accès illimité aux modes multijoueurs sans restriction d'endurance de compte."
  - id: call-of-duty-mobile:obs-paquet-force-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/paquet-force
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Les Points COD (CP) sur mobile sont vendus par paliers forfaitaires fixes ne correspondant pas au coût cumulatif des tirages chanceux et packs de la boutique."
    evidence:
      - source_url: https://www.callofduty.com/mobile
        archive_url: https://web.archive.org/web/20261224000000/https://www.callofduty.com/mobile
        quote: "Audit Palier 2 [paquet-force -> observed] sur call-of-duty-mobile : Les Points COD (CP) sur mobile sont vendus par paliers forfaitaires fixes ne correspondant pas au coût cumulatif des tirages chanceux et pac"
  - id: call-of-duty-mobile:obs-recompense-quotidienne-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/recompense-quotidienne
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Le calendrier mensuel de connexion quotidienne offre des récompenses croissantes aboutissant à un personnage épique réservé aux joueurs ayant cumulé suffisamment de jours de présence dans le mois."
    evidence:
      - source_url: https://www.callofduty.com/mobile
        archive_url: https://web.archive.org/web/20261224000000/https://www.callofduty.com/mobile
        quote: "Audit Palier 2 [recompense-quotidienne -> observed] sur call-of-duty-mobile : Le calendrier mensuel de connexion quotidienne offre des récompenses croissantes aboutissant à un personnage épique réservé aux joueurs ayan"
  - id: call-of-duty-mobile:obs-prix-barre-fictif-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/prix-barre-fictif
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "La boutique affiche des prix barrés et pourcentages de remise dès la mise en vente de packs d'équipement inédits jamais commercialisés au prix de référence."
    evidence:
      - source_url: https://www.callofduty.com/mobile
        archive_url: https://web.archive.org/web/20261224000000/https://www.callofduty.com/mobile
        quote: "Audit Palier 2 [prix-barre-fictif -> observed] sur call-of-duty-mobile : La boutique affiche des prix barrés et pourcentages de remise dès la mise en vente de packs d'équipement inédits jamais commercialisés au pr"
  - id: call-of-duty-mobile:obs-achat-accidentel-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/achat-accidentel
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Les tirages Lucky Draw en un tapotement et l'empilement de fenêtres promotionnelles à l'ouverture favorisent les dépenses accidentelles en Points CP."
    evidence:
      - source_url: https://apps.apple.com/fr/app/call-of-duty-mobile/id1287282214
        archive_url: https://web.archive.org/web/20260901000000/https://apps.apple.com/fr/app/call-of-duty-mobile/id1287282214
        quote: "Audit Palier 2-3 [achat-accidentel -> observed] sur call-of-duty-mobile (Call of Duty: Mobile) : Les tirages Lucky Draw en un tapotement et l'empilement de fenêtres promotionnelles à l'ouverture favorisent les dépenses accidentelles en Points CP."
  - id: call-of-duty-mobile:obs-confirmshaming-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/confirmshaming
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Les écrans de sortie de tirages limités mettent en avant les remises ou bonus abandonnés avec un fort contraste visuel au profit de l'achat."
    evidence:
      - source_url: https://apps.apple.com/fr/app/call-of-duty-mobile/id1287282214
        archive_url: https://web.archive.org/web/20260901000000/https://apps.apple.com/fr/app/call-of-duty-mobile/id1287282214
        quote: "Audit Palier 2-3 [confirmshaming -> observed] sur call-of-duty-mobile (Call of Duty: Mobile) : Les écrans de sortie de tirages limités mettent en avant les remises ou bonus abandonnés avec un fort contraste visuel au profit de l'achat."
  - id: call-of-duty-mobile:obs-pression-sociale-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/pression-sociale
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Les Guerres de Clans de Call of Duty: Mobile tracent nominativement les points de capture hebdomadaires de chaque membre, sanctionnant l'inactivité sur le classement du clan."
    evidence:
      - source_url: https://apps.apple.com/fr/app/call-of-duty-mobile/id1287282214
        archive_url: https://web.archive.org/web/20260901000000/https://apps.apple.com/fr/app/call-of-duty-mobile/id1287282214
        quote: "Audit Palier 2-3 [pression-sociale -> observed] sur call-of-duty-mobile (Call of Duty: Mobile) : Les Guerres de Clans de Call of Duty: Mobile tracent nominativement les points de capture hebdomadaires de chaque membre, sanctionnant l'inactivité sur le classement du clan."
  - id: call-of-duty-mobile:obs-tarification-dynamique-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/tarification-dynamique
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "La section « Pour vous » de Call of Duty: Mobile personnalise les tirages Lucky Draw et offres de CP disponibles selon le profil de chaque compte."
    evidence:
      - source_url: https://apps.apple.com/fr/app/call-of-duty-mobile/id1287282214
        archive_url: https://web.archive.org/web/20260901000000/https://apps.apple.com/fr/app/call-of-duty-mobile/id1287282214
        quote: "Audit Palier 2-3 [tarification-dynamique -> observed] sur call-of-duty-mobile (Call of Duty: Mobile) : La section « Pour vous » de Call of Duty: Mobile personnalise les tirages Lucky Draw et offres de CP disponibles selon le profil de chaque compte."
  - id: call-of-duty-mobile:obs-guerre-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/guerre
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Combats militaires armés contemporains, séries d'éliminations aériennes et affrontements tactiques."
    evidence:
      - source_url: https://apps.apple.com/fr/app/call-of-duty-mobile/id1287282214
        archive_url: https://web.archive.org/web/20260901000000/https://apps.apple.com/fr/app/call-of-duty-mobile/id1287282214
        quote: "Audit Palier 2-3 [guerre -> observed] sur call-of-duty-mobile (Call of Duty: Mobile) : Combats militaires armés contemporains, séries d'éliminations aériennes et affrontements tactiques."
---

# Call of Duty: Mobile

**Call of Duty: Mobile** est un jeu de tir à la première personne free-to-play développé par TiMi Studio Group et édité par [Activision](/domains/games/orgs/activision), sorti en octobre 2019 sur iOS et Android.

Il regroupe des cartes, modes et armes iconiques des séries *Modern Warfare* et *Black Ops*, ainsi qu'un mode Battle Royale dédié.

## Pratiques commerciales & Monétisation

Le modèle économique repose sur un dispositif complet de service en direct free-to-play sur mobile :
- Des **coffres aléatoires** et tirages de roulette (Lucky Draws) contenant des apparences et opérateurs rares ([/patterns/coffre-aleatoire](/patterns/coffre-aleatoire)).
- Une monnaie virtuelle intermédiaire, les **Call of Duty Points (CP)**, vendue par packs fixes ([/patterns/monnaie-intermediaire](/patterns/monnaie-intermediaire)).
- Un **passe de combat saisonnier mensuel** dont les paliers non débloqués avant le décompte expirent ([/patterns/passe-saisonnier-expirant](/patterns/passe-saisonnier-expirant)).
- Des boutiques rotatives exploitant la **fausse urgence** ([/patterns/fausse-urgence](/patterns/fausse-urgence)).
- En revanche, le gameplay ne bloque pas les lancements de partie par un système d'énergie d'endurance ([/patterns/systeme-energie](/patterns/systeme-energie)) et maintient une parité théorique sur les armes de base ([/patterns/avantage-competitif-payant](/patterns/avantage-competitif-payant)).
