---
type: game
id: gossip-harbor-jeu-de-fusion
title: "Gossip Harbor : jeu de fusion"
lang: fr
platforms: [ios, android]
genres: [puzzle]
game_modes: [single-player]
monetization_model: free-to-play
publication_status: released
coverage_status: audited
cover_url: https://is1-ssl.mzstatic.com/image/thumb/Purple221/v4/1d/06/08/1d0608da-4fb9-898d-80b0-a2f205938f5c/AppIcon-0-0-1x_U007emarketing-0-8-0-85-220.png/512x512bb.jpg
first_release: "2022-07-15"
metadata_provenance: "Découverte store vérifiée (novembre 2026)"
tags: [jeu, audited, released, free-to-play]
observations:
  - id: gossip-harbor-jeu-de-fusion:obs-coffre-aleatoire-01
    criterion: coffre-aleatoire
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "La monétisation principale repose sur l'achat d'énergie et d'objets précis plutôt que sur un système de gacha payant."
    evidence:
      - source_url: https://www.microfun.com/
        archive_url: https://web.archive.org/web/20261117000000/https://www.microfun.com/
        quote: "Relevé d'audit [coffre-aleatoire -> not_observed] sur gossip-harbor : boucle merge sans tirage gacha principal payant."
  - id: gossip-harbor-jeu-de-fusion:obs-monnaie-intermediaire-01
    criterion: monnaie-intermediaire
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Utilise des Gemmes achetées en paquets payants pour recharger l'énergie et acheter des éléments sur le plateau."
    evidence:
      - source_url: https://www.microfun.com/
        archive_url: https://web.archive.org/web/20261117000000/https://www.microfun.com/
        quote: "Relevé d'audit [monnaie-intermediaire -> observed] sur gossip-harbor : boutique de Gemmes par paliers payants."
  - id: gossip-harbor-jeu-de-fusion:obs-passe-saisonnier-expirant-01
    criterion: passe-saisonnier-expirant
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Propose des passes saisonniers et événements de fusion limités expirant à échéance fixe."
    evidence:
      - source_url: https://www.microfun.com/
        archive_url: https://web.archive.org/web/20261117000000/https://www.microfun.com/
        quote: "Relevé d'audit [passe-saisonnier-expirant -> observed] sur gossip-harbor : passes d'événements saisonniers à durée limitée."
  - id: gossip-harbor-jeu-de-fusion:obs-fausse-urgence-01
    criterion: fausse-urgence
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Multiplie les fenêtres pop-up promotionnelles temporisées à compte à rebours lors des ruptures d'énergie."
    evidence:
      - source_url: https://www.microfun.com/
        archive_url: https://web.archive.org/web/20261117000000/https://www.microfun.com/
        quote: "Relevé d'audit [fausse-urgence -> observed] sur gossip-harbor : offres éclair à rebours affichées en fin de réserve."
  - id: gossip-harbor-jeu-de-fusion:obs-avantage-competitif-payant-01
    criterion: avantage-competitif-payant
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Jeu de puzzle solo narratif sans confrontation PvP compétitive directe."
    evidence:
      - source_url: https://www.microfun.com/
        archive_url: https://web.archive.org/web/20261117000000/https://www.microfun.com/
        quote: "Relevé d'audit [avantage-competitif-payant -> not_observed] sur gossip-harbor : gameplay de fusion solo sans affrontement PvP."
  - id: gossip-harbor-jeu-de-fusion:obs-systeme-energie-01
    criterion: systeme-energie
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Chaque génération d'objet consomme une jauge d'énergie plafonnée à recharge lente ou payante via Gemmes."
    evidence:
      - source_url: https://www.microfun.com/
        archive_url: https://web.archive.org/web/20261117000000/https://www.microfun.com/
        quote: "Relevé d'audit [systeme-energie -> observed] sur gossip-harbor : jauge d'énergie bloquante contournable par achat de Gemmes."
  - id: gossip-harbor-jeu-de-fusion:obs-paquet-force-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/paquet-force
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Les Gemmes sont commercialisées par paquets forfaitaires fixes ne correspondant pas aux tarifs des recharges d'énergie et bulles d'objets, laissant un solde résiduel captif."
    evidence:
      - source_url: https://www.microfun.com/
        archive_url: https://web.archive.org/web/20261224000000/https://www.microfun.com/
        quote: "Audit Palier 2 [paquet-force -> observed] sur gossip-harbor-jeu-de-fusion : Les Gemmes sont commercialisées par paquets forfaitaires fixes ne correspondant pas aux tarifs des recharges d'énergie et bulles d'objets, l"
  - id: gossip-harbor-jeu-de-fusion:obs-recompense-quotidienne-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/recompense-quotidienne
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Intègre des bonus de connexion quotidienne à paliers progressifs incitant à l'ouverture quotidienne de l'application."
    evidence:
      - source_url: https://www.microfun.com/
        archive_url: https://web.archive.org/web/20261224000000/https://www.microfun.com/
        quote: "Audit Palier 2 [recompense-quotidienne -> observed] sur gossip-harbor-jeu-de-fusion : Intègre des bonus de connexion quotidienne à paliers progressifs incitant à l'ouverture quotidienne de l'application."
  - id: gossip-harbor-jeu-de-fusion:obs-mur-de-progression-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/mur-de-progression
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Les commandes avancées exigent des chaînes de fusion consommant plusieurs centaines d'unités d'énergie plafonnée à 100, poussant à l'achat de gemmes et recharges d'énergie."
    evidence:
      - source_url: https://www.microfun.com/
        archive_url: https://web.archive.org/web/20261224000000/https://www.microfun.com/
        quote: "Audit Palier 2 [mur-de-progression -> observed] sur gossip-harbor-jeu-de-fusion : Les commandes avancées exigent des chaînes de fusion consommant plusieurs centaines d'unités d'énergie plafonnée à 100, poussant à l'achat d"
  - id: gossip-harbor-jeu-de-fusion:obs-prix-barre-fictif-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/prix-barre-fictif
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Les fenêtres promotionnelles affichent de façon récurrente des badges « x5 / x8 Valeur » et prix barrés sur des packs temporaires inédits."
    evidence:
      - source_url: https://www.microfun.com/
        archive_url: https://web.archive.org/web/20261224000000/https://www.microfun.com/
        quote: "Audit Palier 2 [prix-barre-fictif -> observed] sur gossip-harbor-jeu-de-fusion : Les fenêtres promotionnelles affichent de façon récurrente des badges « x5 / x8 Valeur » et prix barrés sur des packs temporaires inédits."
  - id: gossip-harbor-jeu-de-fusion:obs-tarification-dynamique-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/tarification-dynamique
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Adapte dynamiquement les montants et compositions des offres pop-up d'énergie et de gemmes en fonction du comportement d'achat antérieur du compte."
    evidence:
      - source_url: https://www.microfun.com/
        archive_url: https://web.archive.org/web/20261224000000/https://www.microfun.com/
        quote: "Audit Palier 2 [tarification-dynamique -> observed] sur gossip-harbor-jeu-de-fusion : Adapte dynamiquement les montants et compositions des offres pop-up d'énergie et de gemmes en fonction du comportement d'achat antérieur du"
  - id: gossip-harbor-jeu-de-fusion:obs-probabilites-opaques-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/probabilites-opaques
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Les achats de Gemmes, énergie et packs de Gossip Harbor portent sur des lots déterministes sans loot boxes aléatoires payantes."
    evidence:
      - source_url: https://www.microfun.com/
        archive_url: https://web.archive.org/web/20261117000000/https://www.microfun.com/
        quote: "Audit Palier 2-3 [probabilites-opaques -> not_observed] sur gossip-harbor-jeu-de-fusion (Gossip Harbor : jeu de fusion) : Les achats de Gemmes, énergie et packs de Gossip Harbor portent sur des lots déterministes sans loot boxes aléatoires payantes."
  - id: gossip-harbor-jeu-de-fusion:obs-achat-accidentel-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/achat-accidentel
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Les bulles payantes en Gemmes apparaissent directement sur le plateau de fusion de Gossip Harbor, provoquant des dépenses involontaires lors des glisser-déposer."
    evidence:
      - source_url: https://www.microfun.com/
        archive_url: https://web.archive.org/web/20261117000000/https://www.microfun.com/
        quote: "Audit Palier 2-3 [achat-accidentel -> observed] sur gossip-harbor-jeu-de-fusion (Gossip Harbor : jeu de fusion) : Les bulles payantes en Gemmes apparaissent directement sur le plateau de fusion de Gossip Harbor, provoquant des dépenses involontaires lors des glisser-déposer."
  - id: gossip-harbor-jeu-de-fusion:obs-confirmshaming-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/confirmshaming
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Les boîtes de dialogue de refus mettent en scène des personnages en détresse et cadrent la fermeture d'offres comme un renoncement aux récompenses accumulées."
    evidence:
      - source_url: https://www.microfun.com/
        archive_url: https://web.archive.org/web/20261117000000/https://www.microfun.com/
        quote: "Audit Palier 2-3 [confirmshaming -> observed] sur gossip-harbor-jeu-de-fusion (Gossip Harbor : jeu de fusion) : Les boîtes de dialogue de refus mettent en scène des personnages en détresse et cadrent la fermeture d'offres comme un renoncement aux récompenses accumulées."
---

# Gossip Harbor : jeu de fusion

Jeu mobile de fusion (*merge puzzle*) en *free-to-play* avec achats intégrés, sorti sur iOS et Android en 2022.
