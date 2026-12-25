---
type: game
id: valorant
title: "Valorant"
lang: fr
platforms: [pc, playstation, xbox]
genres: [shooter, action]
game_modes: [multiplayer, pvp]
monetization_model: free-to-play
coverage_status: audited
first_release: 2020-06-02
cover_url: https://thumb.wikimedia.org/wikipedia/commons/thumb/f/fc/Valorant_logo_-_pink_color_version.svg/960px-Valorant_logo_-_pink_color_version.svg.png
published_by: /domains/games/orgs/riot-games
wikidata_id: Q86919275
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, free-to-play, shooter, action, fausse-urgence, monnaie-intermediaire]

claims:
  - id: valorant:c01
    statement: >
      Les offres d'armes individuelles sont renouvelées toutes les 24 heures
      sans catalogue permanent complet, créant un sentiment d'urgence d'achat.
    pattern: /patterns/fausse-urgence
    status: verified
    confidence: proven
    severity: 3
    valid_from: 2020-06-02
    evidence:
      - kind: article
        source_url: https://valorant.fandom.com/wiki/Store
        archive_url: http://web.archive.org/web/20230501000000/https://valorant.fandom.com/wiki/Store
        captured: 2023-05-01
        quote: >
          The Offers section features four individual weapon skins that rotate
          every 24 hours.

  - id: valorant:c02
    statement: >
      L'amélioration des effets visuels d'un cosmétique nécessite des points
      Radianite, distincts des Valorant Points utilisés pour l'achat du modèle
      de base.
    pattern: /patterns/monnaie-intermediaire
    status: verified
    confidence: proven
    severity: 3
    valid_from: 2020-06-02
    evidence:
      - kind: article
        source_url: https://support-valorant.riotgames.com/hc/en-us/articles/360045814094
        archive_url: http://web.archive.org/web/20230501000000/https://support-valorant.riotgames.com/hc/en-us/articles/360045814094
        captured: 2023-05-01
        quote: >
          Radianite Points (RP) can be used to evolve certain weapon skins and
          other in-game content.
observations:
  - id: valorant:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-10-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Aucune caisse de butin aléatoire ; les skins d'armes achetés en boutique sont toujours identifiés."
    evidence:
      - source_url: https://playvalorant.com/fr-fr/
        archive_url: https://web.archive.org/web/20241015000000/https://playvalorant.com/fr-fr/
        quote: "Relevé d'audit Lot 4 [coffre-aleatoire -> not_observed] sur valorant : Aucune caisse de butin aléatoire ; les skins d'armes achetés en boutique sont toujours identifiés."
  - id: valorant:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-10-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Les skins d'armes sont strictement cosmétiques et ne modifient ni les dégâts ni la précision en match compétitif."
    evidence:
      - source_url: https://playvalorant.com/fr-fr/
        archive_url: https://web.archive.org/web/20241015000000/https://playvalorant.com/fr-fr/
        quote: "Relevé d'audit Lot 4 [avantage-competitif-payant -> not_observed] sur valorant : Les skins d'armes sont strictement cosmétiques et ne modifient ni les dégâts ni la précision en match compétitif."
  - id: valorant:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-10-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Aucune limite du nombre de parties compétitives ou non classées."
    evidence:
      - source_url: https://playvalorant.com/fr-fr/
        archive_url: https://web.archive.org/web/20241015000000/https://playvalorant.com/fr-fr/
        quote: "Relevé d'audit Lot 4 [systeme-energie -> not_observed] sur valorant : Aucune limite du nombre de parties compétitives ou non classées."
  - id: valorant:obs-passe-saisonnier-expirant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: observed
    checked_at: "2026-10-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Passe de combat par Acte dont les paliers non atteints expirent à la clôture de l'Acte."
    evidence:
      - source_url: https://playvalorant.com/fr-fr/
        archive_url: https://web.archive.org/web/20241015000000/https://playvalorant.com/fr-fr/
        quote: "Relevé d'audit Lot 4 [passe-saisonnier-expirant -> observed] sur valorant : Passe de combat par Acte dont les paliers non atteints expirent à la clôture de l'Acte."
  - id: valorant:obs-anti-triche-noyau-01
    criterion: anti-triche-noyau
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Exige le pilote noyau Ring 0 Riot Vanguard (vgk.sys) chargé dès le démarrage de Windows et actif en arrière-plan hors partie, bloquant Linux et Steam Deck."
    evidence:
      - source_url: https://playvalorant.com/fr-fr/
        archive_url: https://web.archive.org/web/20261117000000/https://playvalorant.com/fr-fr/
        quote: "Relevé UE [anti-triche-noyau -> observed] sur valorant : installation obligatoire du pilote noyau Ring 0 Riot Vanguard (vgk.sys) persistant au démarrage."
  - id: valorant:obs-paquet-force-01
    author: savoirnexus-audit
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/paquet-force
    result: observed
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-global-laws-palier2-audit.md
    statement: "Les Valorant Points (VP) sont vendus par paliers forfaitaires (475, 1 000, 2 050, 3 650, 5 350, 11 000 VP) décalés des prix des skins d'armes (875, 1 275, 1 775, 2 175 ou 2 475 VP), imposant l'achat d'un surplus et laissant un solde résiduel captif — pratique visée par l'action coordonnée européenne du réseau CPC (septembre 2026)."
    evidence:
      - source_url: https://playvalorant.com/en-us/
        archive_url: https://web.archive.org/web/20261221190950/https://playvalorant.com/en-us/
        quote: "Audit Palier 2 [paquet-force -> observed] sur valorant : incommensurabilité entre paliers d'achat de Valorant Points (475 à 11 000 VP) et prix des skins (875 à 2 475 VP) laissant un reliquat captif."
  - id: valorant:obs-probabilites-opaques-01
    author: savoirnexus-audit
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/probabilites-opaques
    result: not_observed
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-global-laws-palier2-audit.md
    statement: "Aucun tirage aléatoire payant n'est commercialisé dans la boutique Valorant ; chaque skin de la boutique quotidienne ou du Marché nocturne est clairement identifié avant achat."
    evidence:
      - source_url: https://playvalorant.com/en-us/
        archive_url: https://web.archive.org/web/20261221190950/https://playvalorant.com/en-us/
        quote: "Audit Palier 2 [probabilites-opaques -> not_observed] sur valorant : boutique cosmétique à contenu déterministe sans mécanisme aléatoire payant."
  - id: valorant:obs-prix-barre-fictif-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/prix-barre-fictif
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Les collections d'armes de Valorant débutent dès le jour de sortie avec un prix global barré et la mention « Gratuit » sur l'arme de mêlée pour ancrer la valeur du pack."
    evidence:
      - source_url: https://playvalorant.com/fr-fr/
        archive_url: https://web.archive.org/web/20241015000000/https://playvalorant.com/fr-fr/
        quote: "Audit Palier 2-3 [prix-barre-fictif -> observed] sur valorant (Valorant) : Les collections d'armes de Valorant débutent dès le jour de sortie avec un prix global barré et la mention « Gratuit » sur l'arme de mêlée pour ancrer la valeur du pack."
  - id: valorant:obs-pression-sociale-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/pression-sociale
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Le mode compétitif Premier impose des créneaux horaires d'équipe fixes et le partage visible de skins d'armes en partie alimente la pression cosmétique de groupe."
    evidence:
      - source_url: https://playvalorant.com/fr-fr/
        archive_url: https://web.archive.org/web/20241015000000/https://playvalorant.com/fr-fr/
        quote: "Audit Palier 2-3 [pression-sociale -> observed] sur valorant (Valorant) : Le mode compétitif Premier impose des créneaux horaires d'équipe fixes et le partage visible de skins d'armes en partie alimente la pression cosmétique de groupe."
  - id: valorant:obs-tarification-dynamique-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/tarification-dynamique
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Le Marché nocturne (Night Market) génère des remises aléatoires individualisées variant d'un compte à l'autre au même moment en fonction des skins déjà détenus."
    evidence:
      - source_url: https://playvalorant.com/fr-fr/
        archive_url: https://web.archive.org/web/20241015000000/https://playvalorant.com/fr-fr/
        quote: "Audit Palier 2-3 [tarification-dynamique -> observed] sur valorant (Valorant) : Le Marché nocturne (Night Market) génère des remises aléatoires individualisées variant d'un compte à l'autre au même moment en fonction des skins déjà détenus."
---

# Valorant

Jeu de tir tactique à la première personne avec agents et capacités édité par Riot Games.
