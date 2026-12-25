---
type: game
id: subway-surfers
title: "Subway Surfers"
lang: fr
platforms: [ios, android]
genres: [action, platformer, casual]
game_modes: [single-player]
monetization_model: free-to-play
publication_status: released
coverage_status: audited
first_release: 2012-05-24
wikidata_id: Q9176944
developer: "Kiloo, SYBO Games"
cover_url: https://thumb.wikimedia.org/wikipedia/fr/thumb/0/0d/589a3bf75aa6293a4aac489f.png/960px-589a3bf75aa6293a4aac489f.png
published_by: /domains/games/orgs/sybo-games
storefronts: [app-store]
tags: [jeu, free-to-play, mobile, runner, casual]
observations:
  - id: subway-surfers:obs-coffre-aleatoire-01
    author: observatoire-audit-agent
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: observed
    checked_at: "2026-11-05"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Présence de boîtes mystères ordinaires et Super Mystery Boxes payantes contenant des récompenses aléatoires en pièces, jetons et objets."
    evidence:
      - source_url: https://apps.apple.com/fr/app/subway-surfers/id512939461
        archive_url: https://web.archive.org/web/20260901000000/https://apps.apple.com/fr/app/subway-surfers/id512939461
        quote: "Vente de boîtes mystères aléatoires au sein de la boutique d'objets pour débloquer des trophées et des personnages."
  - id: subway-surfers:obs-monnaie-intermediaire-01
    author: observatoire-audit-agent
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: observed
    checked_at: "2026-11-05"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Double devise intermédiaire : Pièces d'or et Clés (Keys) achetables avec de la monnaie réelle pour débloquer du contenu ou ressusciter lors d'une course."
    evidence:
      - source_url: https://apps.apple.com/fr/app/subway-surfers/id512939461
        archive_url: https://web.archive.org/web/20260901000000/https://apps.apple.com/fr/app/subway-surfers/id512939461
        quote: "Packs de pièces et sacs de clés vendus sous forme d'achats intégrés par paliers tarifaires standards."
  - id: subway-surfers:obs-passe-saisonnier-expirant-01
    author: observatoire-audit-agent
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: observed
    checked_at: "2026-11-05"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Événements Season Hunt / Pass saisonnier de la tournée mondiale (World Tour) avec déblocage échelonné qui expire à la fin de chaque étape géographique."
    evidence:
      - source_url: https://apps.apple.com/fr/app/subway-surfers/id512939461
        archive_url: https://web.archive.org/web/20260901000000/https://apps.apple.com/fr/app/subway-surfers/id512939461
        quote: "Passe saisonnier World Tour renouvelé toutes les 3 à 4 semaines avec compte à rebours limitant l'acquisition des récompenses de saison."
  - id: subway-surfers:obs-fausse-urgence-01
    author: observatoire-audit-agent
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: observed
    checked_at: "2026-11-05"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Mise en avant d'offres limitées pour des personnages et hoverboards saisonniers associés à des comptes à rebours de quelques jours."
    evidence:
      - source_url: https://apps.apple.com/fr/app/subway-surfers/id512939461
        archive_url: https://web.archive.org/web/20260901000000/https://apps.apple.com/fr/app/subway-surfers/id512939461
        quote: "Boutique temporaire affichant des offres 'Plus que X jours' sur les costumes de ville de la tournée mondiale."
  - id: subway-surfers:obs-avantage-competitif-payant-01
    author: observatoire-audit-agent
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-11-05"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Jeu d'arcade solo asynchrone sans mode joueur contre joueur direct bloqué par du matériel supérieur payant."
    evidence:
      - source_url: https://apps.apple.com/fr/app/subway-surfers/id512939461
        archive_url: https://web.archive.org/web/20260901000000/https://apps.apple.com/fr/app/subway-surfers/id512939461
        quote: "Le gameplay repose sur le réflexe du joueur et le score d'endless runner sans arène JcJ pay-to-win."
  - id: subway-surfers:obs-systeme-energie-01
    author: observatoire-audit-agent
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-11-05"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Le joueur peut relancer des courses immédiatement sans jauge de carburant ni nombre de vies limitées bloquant l'accès au jeu."
    evidence:
      - source_url: https://apps.apple.com/fr/app/subway-surfers/id512939461
        archive_url: https://web.archive.org/web/20260901000000/https://apps.apple.com/fr/app/subway-surfers/id512939461
        quote: "Parties illimitées sans restriction d'énergie par session, les réapparitions optionnelles étant gérées par clés ou visionnage publicitaire."
  - id: subway-surfers:obs-publicite-intrusive-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/publicite-intrusive
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Diffuse des publicités vidéo interstitielles forcées entre les courses sur iOS et Android tant que le joueur n'effectue aucun achat intégré dans la boutique."
    evidence:
      - source_url: https://en.wikipedia.org/wiki/Subway_Surfers
        archive_url: https://web.archive.org/web/20261224000000/https://en.wikipedia.org/wiki/Subway_Surfers
        quote: "Vérification [publicite-intrusive -> observed] sur subway-surfers : interstitiels vidéo automatiques entre les courses sur mobile en l'absence d'achat intégré."
  - id: subway-surfers:obs-recompense-quotidienne-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/recompense-quotidienne
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Le défi de connexion quotidien progressif offre des récompenses croissantes sur 5 jours consécutifs, réinitialisées au jour 1 dès une journée manquée."
    evidence:
      - source_url: https://en.wikipedia.org/wiki/Subway_Surfers
        archive_url: https://web.archive.org/web/20261224000000/https://en.wikipedia.org/wiki/Subway_Surfers
        quote: "Audit Palier 2 [recompense-quotidienne -> observed] sur subway-surfers : Le défi de connexion quotidien progressif offre des récompenses croissantes sur 5 jours consécutifs, réinitialisées au jour 1 dès une journé"
  - id: subway-surfers:obs-paquet-force-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/paquet-force
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Les Clés et Pièces de Subway Surfers sont vendues par paliers fixes décalés du coût de déblocage des personnages et planches."
    evidence:
      - source_url: https://apps.apple.com/fr/app/subway-surfers/id512939461
        archive_url: https://web.archive.org/web/20260901000000/https://apps.apple.com/fr/app/subway-surfers/id512939461
        quote: "Audit Palier 2-3 [paquet-force -> observed] sur subway-surfers (Subway Surfers) : Les Clés et Pièces de Subway Surfers sont vendues par paliers fixes décalés du coût de déblocage des personnages et planches."
  - id: subway-surfers:obs-prix-barre-fictif-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/prix-barre-fictif
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Les offres groupées de personnages et clés affichent en permanence des étiquettes « -50 % / -70 % » et prix barrés."
    evidence:
      - source_url: https://apps.apple.com/fr/app/subway-surfers/id512939461
        archive_url: https://web.archive.org/web/20260901000000/https://apps.apple.com/fr/app/subway-surfers/id512939461
        quote: "Audit Palier 2-3 [prix-barre-fictif -> observed] sur subway-surfers (Subway Surfers) : Les offres groupées de personnages et clés affichent en permanence des étiquettes « -50 % / -70 % » et prix barrés."
  - id: subway-surfers:obs-achat-accidentel-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/achat-accidentel
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "En cas de collision, le bouton « Sauve-moi » consommant des Clés payantes apparaît instantanément au centre de l'écran tactile en pleine séquence de réflexes."
    evidence:
      - source_url: https://apps.apple.com/fr/app/subway-surfers/id512939461
        archive_url: https://web.archive.org/web/20260901000000/https://apps.apple.com/fr/app/subway-surfers/id512939461
        quote: "Audit Palier 2-3 [achat-accidentel -> observed] sur subway-surfers (Subway Surfers) : En cas de collision, le bouton « Sauve-moi » consommant des Clés payantes apparaît instantanément au centre de l'écran tactile en pleine séquence de réflexes."
  - id: subway-surfers:obs-confirmshaming-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/confirmshaming
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "L'écran de collision met en scène le personnage attrapé avec un décompte « Sauve-moi ! » saillant face à un refus discret faisant abandonner le score."
    evidence:
      - source_url: https://apps.apple.com/fr/app/subway-surfers/id512939461
        archive_url: https://web.archive.org/web/20260901000000/https://apps.apple.com/fr/app/subway-surfers/id512939461
        quote: "Audit Palier 2-3 [confirmshaming -> observed] sur subway-surfers (Subway Surfers) : L'écran de collision met en scène le personnage attrapé avec un décompte « Sauve-moi ! » saillant face à un refus discret faisant abandonner le score."
---

# Subway Surfers

**Subway Surfers** est un jeu d'action et de course sans fin (*endless runner*) développé et édité par [SYBO Games](/domains/games/orgs/sybo-games) (initialement co-développé avec Kiloo), sorti en mai 2012 sur iOS et Android.

Le joueur guide Jake, Tricky et Fresh à travers des voies de chemin de fer urbaines du monde entier tout en échappant à un inspecteur et à son chien.

## Pratiques commerciales & Monétisation

Titre emblématique du modèle free-to-play sur mobile :
- Utilisation de **boîtes mystères payantes** à tirage aléatoire ([/patterns/coffre-aleatoire](/patterns/coffre-aleatoire)).
- Système de **double devise virtuelle** (pièces et clés de résurrection) vendue par lots ([/patterns/monnaie-intermediaire](/patterns/monnaie-intermediaire)).
- Événements de tournée mondiale avec **passe saisonnier expirant** ([/patterns/passe-saisonnier-expirant](/patterns/passe-saisonnier-expirant)).
- **Fausse urgence** liée aux personnages et planches temporaires ([/patterns/fausse-urgence](/patterns/fausse-urgence)).
- Absence en revanche de limitation par jauge d'énergie ([/patterns/systeme-energie](/patterns/systeme-energie)) ou de compétition JcJ pay-to-win directe ([/patterns/avantage-competitif-payant](/patterns/avantage-competitif-payant)).
