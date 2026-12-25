---
type: game
id: battlefield-6
title: "Battlefield 6"
lang: fr
platforms: [pc, playstation, xbox]
genres: [shooter]
game_modes: [single-player, multiplayer]
monetization_model: premium-plus-mtx
publication_status: released
coverage_status: audited
cover_url: https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2807960/c12d12ce3c7d217398d3fcad77427bfc9d57c570/header.jpg?t=1796745552
first_release: "2025-10-10"
published_by: /domains/games/orgs/electronic-arts
metadata_provenance: "Vérification multi-sources (novembre 2026)"
tags: [jeu, audited, released, premium-plus-mtx]
observations:
  - id: battlefield-6:obs-coffre-aleatoire-01
    criterion: coffre-aleatoire
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Aucun coffre aléatoire payant ; les packs cosmétiques affichent leur contenu complet avant achat."
    evidence:
      - source_url: https://www.ea.com/games/battlefield/battlefield-6
        archive_url: https://web.archive.org/web/20261117000000/https://www.ea.com/games/battlefield/battlefield-6
        quote: "Relevé d'audit [coffre-aleatoire -> not_observed] sur battlefield-6 : packs cosmétiques directs sans loot boxes."
  - id: battlefield-6:obs-monnaie-intermediaire-01
    criterion: monnaie-intermediaire
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Recourt à une monnaie virtuelle intermédiaire achetée par paquets pour débloquer lots cosmétiques et passes saisonniers."
    evidence:
      - source_url: https://www.ea.com/games/battlefield/battlefield-6
        archive_url: https://web.archive.org/web/20261117000000/https://www.ea.com/games/battlefield/battlefield-6
        quote: "Relevé d'audit [monnaie-intermediaire -> observed] sur battlefield-6 : boutique alimentée en devise virtuelle par paliers."
  - id: battlefield-6:obs-passe-saisonnier-expirant-01
    criterion: passe-saisonnier-expirant
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Intègre des passes saisonniers dont les paliers et récompenses expirent à la fin de chaque saison."
    evidence:
      - source_url: https://www.ea.com/games/battlefield/battlefield-6
        archive_url: https://web.archive.org/web/20261117000000/https://www.ea.com/games/battlefield/battlefield-6
        quote: "Relevé d'audit [passe-saisonnier-expirant -> observed] sur battlefield-6 : passes saisonniers à progression limitée dans le temps."
  - id: battlefield-6:obs-fausse-urgence-01
    criterion: fausse-urgence
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Présente une boutique à rotations hebdomadaires et lots cosmétiques temporaires sous minuterie."
    evidence:
      - source_url: https://www.ea.com/games/battlefield/battlefield-6
        archive_url: https://web.archive.org/web/20261117000000/https://www.ea.com/games/battlefield/battlefield-6
        quote: "Relevé d'audit [fausse-urgence -> observed] sur battlefield-6 : rotations temporaires de packs cosmétiques en boutique."
  - id: battlefield-6:obs-avantage-competitif-payant-01
    criterion: avantage-competitif-payant
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Les armes et accessoires gameplay restent déblocables sans avantage exclusif réservé à la boutique."
    evidence:
      - source_url: https://www.ea.com/games/battlefield/battlefield-6
        archive_url: https://web.archive.org/web/20261117000000/https://www.ea.com/games/battlefield/battlefield-6
        quote: "Relevé d'audit [avantage-competitif-payant -> not_observed] sur battlefield-6 : boutique limitée aux cosmétiques."
  - id: battlefield-6:obs-systeme-energie-01
    criterion: systeme-energie
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Aucune jauge d'énergie ne limite l'enchaînement des parties multijoueurs."
    evidence:
      - source_url: https://www.ea.com/games/battlefield/battlefield-6
        archive_url: https://web.archive.org/web/20261117000000/https://www.ea.com/games/battlefield/battlefield-6
        quote: "Relevé d'audit [systeme-energie -> not_observed] sur battlefield-6 : parties illimitées sans compteur d'endurance."
  - id: battlefield-6:obs-anti-triche-noyau-01
    criterion: anti-triche-noyau
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Impose le pilote anti-triche au niveau noyau Ring 0 EA Javelin Anticheat avec Secure Boot obligatoire sur PC, bloquant SteamOS/Linux."
    evidence:
      - source_url: https://www.ea.com/games/battlefield/battlefield-6
        archive_url: https://web.archive.org/web/20261117000000/https://www.ea.com/games/battlefield/battlefield-6
        quote: "Relevé UE [anti-triche-noyau -> observed] sur battlefield-6 : pilote noyau EA Javelin et Secure Boot exigés au lancement PC."
  - id: battlefield-6:obs-paquet-force-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/paquet-force
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Les Battlefield Coins (BFC) sont commercialisés par paliers forfaitaires décalés des prix des packs cosmétiques et sauts de paliers, imposant un achat supérieur au montant nécessaire."
    evidence:
      - source_url: https://www.ea.com/games/battlefield/battlefield-6
        archive_url: https://web.archive.org/web/20261224000000/https://www.ea.com/games/battlefield/battlefield-6
        quote: "Audit Palier 2 [paquet-force -> observed] sur battlefield-6 : Les Battlefield Coins (BFC) sont commercialisés par paliers forfaitaires décalés des prix des packs cosmétiques et sauts de paliers, imposan"
  - id: battlefield-6:obs-probabilites-opaques-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/probabilites-opaques
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "La boutique de Battlefield 6 repose sur des packs cosmétiques déterministes sans tirages aléatoires payants."
    evidence:
      - source_url: https://store.steampowered.com/app/2807960/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2807960/
        quote: "Audit Palier 2-3 [probabilites-opaques -> not_observed] sur battlefield-6 (Battlefield 6) : La boutique de Battlefield 6 repose sur des packs cosmétiques déterministes sans tirages aléatoires payants."
  - id: battlefield-6:obs-prix-barre-fictif-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/prix-barre-fictif
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Les lots cosmétiques de Battlefield 6 recourent à des prix barrés d'ancrage affichés dès leur lancement en boutique."
    evidence:
      - source_url: https://store.steampowered.com/app/2807960/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2807960/
        quote: "Audit Palier 2-3 [prix-barre-fictif -> observed] sur battlefield-6 (Battlefield 6) : Les lots cosmétiques de Battlefield 6 recourent à des prix barrés d'ancrage affichés dès leur lancement en boutique."
  - id: battlefield-6:obs-guerre-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/guerre
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Battlefield 6 place des opérations militaires modernes interarmes au premier plan."
    evidence:
      - source_url: https://store.steampowered.com/app/2807960/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2807960/
        quote: "Audit Palier 2-3 [guerre -> observed] sur battlefield-6 (Battlefield 6) : Battlefield 6 place des opérations militaires modernes interarmes au premier plan."
  - id: battlefield-6:obs-violence-graphique-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/violence-graphique
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Classé PEGI 18 / ESRB M : combats armés réalistes avec effets de sang et éliminations létales."
    evidence:
      - source_url: https://store.steampowered.com/app/2807960/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2807960/
        quote: "Audit Palier 2-3 [violence-graphique -> observed] sur battlefield-6 (Battlefield 6) : Classé PEGI 18 / ESRB M : combats armés réalistes avec effets de sang et éliminations létales."
---

# Battlefield 6

Jeu de tir à la première personne édité par Electronic Arts, sorti le 10 octobre 2025 sur PC, PlayStation 5 et Xbox Series X/S. Vendu au prix fort avec passes saisonniers et lots cosmétiques additionnels.
