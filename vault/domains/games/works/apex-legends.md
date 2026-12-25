---
type: game
id: apex-legends
title: "Apex Legends"
lang: fr
platforms: [pc, playstation, xbox, nintendo-switch]
genres: [shooter, battle-royale, action]
game_modes: [multiplayer, pvp]
monetization_model: free-to-play
coverage_status: audited
first_release: 2019-02-04
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1172470/header.jpg
published_by: /domains/games/orgs/electronic-arts
wikidata_id: Q61478103
metadata_provenance: "Wikidata (CC0)"
tags: [jeu, free-to-play, shooter, battle-royale, action, coffre-aleatoire, passe-saisonnier-expirant, monnaie-intermediaire]

claims:
  - id: apex-legends:c01
    statement: >
      Les packs Apex contiennent 3 éléments cosmétiques aléatoires avec des
      probabilités de rareté déclarées et un compteur de garantie d'un objet
      héritage tous les 500 packs ouverts.
    pattern: /patterns/coffre-aleatoire
    status: verified
    confidence: proven
    severity: 5
    valid_from: 2019-02-04
    evidence:
      - kind: article
        source_url: https://www.ea.com/games/apex-legends/about/frequently-asked-questions
        archive_url: http://web.archive.org/web/20231115000000/https://www.ea.com/games/apex-legends/about/frequently-asked-questions
        captured: 2023-11-15
        quote: >
          Apex Packs are packs of cosmetic items or crafting currency available
          in Apex Legends. Each pack contains three items.

  - id: apex-legends:c02
    statement: >
      Le passe de combat saisonnier comporte 110 niveaux de récompenses qui ne
      peuvent plus être débloqués une fois la saison en cours achevée.
    pattern: /patterns/passe-saisonnier-expirant
    status: verified
    confidence: proven
    severity: 3
    valid_from: 2019-03-19
    evidence:
      - kind: article
        source_url: https://www.ea.com/games/apex-legends/battle-pass
        archive_url: http://web.archive.org/web/20231115000000/https://www.ea.com/games/apex-legends/battle-pass
        captured: 2023-11-15
        quote: >
          Each Battle Pass offers 110 levels of rewards, expiring at the end of
          the season.

  - id: apex-legends:c03
    statement: >
      L'achat des packs et du passe de combat nécessite une monnaie
      intermédiaire (Apex Coins) vendue par lots forfaitaires en devises réelles.
    pattern: /patterns/monnaie-intermediaire
    status: verified
    confidence: proven
    severity: 3
    valid_from: 2019-02-04
    evidence:
      - kind: article
        source_url: https://www.ea.com/games/apex-legends/about/frequently-asked-questions
        archive_url: http://web.archive.org/web/20231115000000/https://www.ea.com/games/apex-legends/about/frequently-asked-questions
        captured: 2023-11-15
        quote: >
          Apex Coins are an in-game currency that can be purchased with real-world
          currency.
observations:
  - id: apex-legends:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-10-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Aucune jauge d'énergie ni restriction du nombre de parties jouables."
    evidence:
      - source_url: https://www.ea.com/games/apex-legends/about/frequently-asked-questions
        archive_url: https://web.archive.org/web/20241015000000/https://www.ea.com/games/apex-legends/about/frequently-asked-questions
        quote: "Relevé d'audit Lot 4 [systeme-energie -> not_observed] sur apex-legends : Aucune jauge d'énergie ni restriction du nombre de parties jouables."
  - id: apex-legends:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-10-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Les achats en boutique sont exclusivement cosmétiques ; toutes les Légendes sont déblocables via les Jetons gagnés en jouant."
    evidence:
      - source_url: https://www.ea.com/games/apex-legends/about/frequently-asked-questions
        archive_url: https://web.archive.org/web/20241015000000/https://www.ea.com/games/apex-legends/about/frequently-asked-questions
        quote: "Relevé d'audit Lot 4 [avantage-competitif-payant -> not_observed] sur apex-legends : Les achats en boutique sont exclusivement cosmétiques ; toutes les Légendes sont déblocables via les Jetons gagnés en jouant."
  - id: apex-legends:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: observed
    checked_at: "2026-10-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "La boutique en jeu renouvelle ses offres cosmétiques et événements de collection selon un calendrier limité sous compte à rebours."
    evidence:
      - source_url: https://www.ea.com/games/apex-legends/about/frequently-asked-questions
        archive_url: https://web.archive.org/web/20241015000000/https://www.ea.com/games/apex-legends/about/frequently-asked-questions
        quote: "Relevé d'audit Lot 4 [fausse-urgence -> observed] sur apex-legends : La boutique en jeu renouvelle ses offres cosmétiques et événements de collection selon un calendrier limité sous compte à rebours."
  - id: apex-legends:obs-paquet-force-01
    author: savoirnexus-audit
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/paquet-force
    result: observed
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-global-laws-palier2-audit.md
    statement: "Les Pièces Apex sont vendues par lots forfaitaires (500, 1 000, 2 150, 4 350, 6 700, 11 500 Pièces) décalés du prix des skins légendaires (1 800 Pièces), des packs d'événement (700 Pièces) et du passe de combat (950 Pièces), laissant systématiquement un solde résiduel."
    evidence:
      - source_url: https://www.ea.com/games/apex-legends/about/frequently-asked-questions
        archive_url: https://web.archive.org/web/20261110221110/https://www.ea.com/games/apex-legends/about/frequently-asked-questions
        quote: "Audit Palier 2 [paquet-force -> observed] sur apex-legends : paliers forfaitaires de Pièces Apex (500 à 11 500) incommensurables avec les skins (1 800) et packs d'événement (700)."
  - id: apex-legends:obs-probabilites-opaques-01
    author: savoirnexus-audit
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/probabilites-opaques
    result: not_observed
    checked_at: "2026-12-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-global-laws-palier2-audit.md
    statement: "EA publie dans la FAQ officielle d'Apex Legends les probabilités chiffrées des Packs Apex (100 % Rare+, 24,8 % Épique+, 7,4 % Légendaire et 0,045 % pour les Éclats Héritage, mis à jour à la suite de la législation sud-coréenne) ainsi que la garantie à 500 packs."
    evidence:
      - source_url: https://www.ea.com/games/apex-legends/about/frequently-asked-questions
        archive_url: https://web.archive.org/web/20261110221110/https://www.ea.com/games/apex-legends/about/frequently-asked-questions
        quote: "Audit Palier 2 [probabilites-opaques -> not_observed] sur apex-legends : divulgation officielle des taux des Packs Apex (7,4 % Légendaire, 0,045 % Éclats Héritage) et garantie à 500 packs."
  - id: apex-legends:obs-anti-triche-noyau-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/anti-triche-noyau
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Déploie sur PC l'anti-triche au niveau noyau Easy Anti-Cheat (pilote noyau Ring 0 EasyAntiCheat.sys / EasyAntiCheat_EOS.sys), bloquant l'exécution sous Linux / SteamOS (Proton)."
    evidence:
      - source_url: https://store.steampowered.com/app/1172470/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/1172470/
        quote: "Vérification technique [anti-triche-noyau -> observed] sur apex-legends (Apex Legends) : présence attestée de Easy Anti-Cheat sur la version PC."
  - id: apex-legends:obs-prix-barre-fictif-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/prix-barre-fictif
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "La boutique d'Apex Legends commercialise de façon récurrente des lots inédits affichant dès leur sortie un prix barré (-25 % à -33 %) qui n'a jamais été pratiqué séparément."
    evidence:
      - source_url: https://store.steampowered.com/app/1172470/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/1172470/
        quote: "Audit Palier 2-3 [prix-barre-fictif -> observed] sur apex-legends (Apex Legends) : La boutique d'Apex Legends commercialise de façon récurrente des lots inédits affichant dès leur sortie un prix barré (-25 % à -33 %) qui n'a jamais été pratiqué séparément."
  - id: apex-legends:obs-achat-accidentel-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/achat-accidentel
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "L'achat d'articles en boutique et le saut de paliers du Passe de combat en Pièces Apex reposent sur une commande directe exposée aux appuis accidentels à la manette."
    evidence:
      - source_url: https://store.steampowered.com/app/1172470/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/1172470/
        quote: "Audit Palier 2-3 [achat-accidentel -> observed] sur apex-legends (Apex Legends) : L'achat d'articles en boutique et le saut de paliers du Passe de combat en Pièces Apex reposent sur une commande directe exposée aux appuis accidentels à la manette."
  - id: apex-legends:obs-pression-sociale-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/pression-sociale
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Les journaux d'activité de Club, les paliers classés d'escouade et la visibilité des badges/Héritages entretiennent une pression sociale de groupe."
    evidence:
      - source_url: https://store.steampowered.com/app/1172470/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/1172470/
        quote: "Audit Palier 2-3 [pression-sociale -> observed] sur apex-legends (Apex Legends) : Les journaux d'activité de Club, les paliers classés d'escouade et la visibilité des badges/Héritages entretiennent une pression sociale de groupe."
  - id: apex-legends:obs-tarification-dynamique-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/tarification-dynamique
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "La boutique Hot Drops propose des remises individualisées générées algorithmiquement selon les Légendes les plus jouées par chaque compte."
    evidence:
      - source_url: https://store.steampowered.com/app/1172470/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/1172470/
        quote: "Audit Palier 2-3 [tarification-dynamique -> observed] sur apex-legends (Apex Legends) : La boutique Hot Drops propose des remises individualisées générées algorithmiquement selon les Légendes les plus jouées par chaque compte."
---

# Apex Legends

Battle royale héroïque en vue à la première personne développé par Respawn Entertainment.
