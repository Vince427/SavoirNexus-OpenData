---
type: game
id: wikidata-q13609402
title: "Pou"
lang: fr
platforms: [ios, android]
genres: [casual, simulation]
game_modes: [single-player]
monetization_model: free-to-play
publication_status: released
coverage_status: audited
wikidata_id: Q13609402
metadata_provenance: "Wikidata (CC0)"
first_release: 2012-08-05
cover_url: https://thumb.wikimedia.org/wikipedia/commons/thumb/f/fa/Pou_by_Paul_Salameh.svg/960px-Pou_by_Paul_Salameh.svg.png
tags: [jeu, audited, released, casual]
observations:
  - id: wikidata-q13609402:obs-coffre-aleatoire-01
    criterion: coffre-aleatoire
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-27"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-wikidata-2010-2012-batch-audit.md
    statement: "Aucun coffre aléatoire payant ni tirage gacha intégré au jeu."
    evidence:
      - source_url: https://play.google.com/store/apps/details?id=me.pou.app
        archive_url: https://web.archive.org/web/20261224000000/https://play.google.com/store/apps/details?id=me.pou.app
        quote: "Relevé d'audit [coffre-aleatoire -> not_observed] sur wikidata-q13609402 : absence de mécanique de hasard payant à l'ouverture."
  - id: wikidata-q13609402:obs-monnaie-intermediaire-01
    criterion: monnaie-intermediaire
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-27"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-wikidata-2010-2012-batch-audit.md
    statement: "Vente de packs de *Coins* contre argent réel dans la boutique intégrée pour acheter nourriture, tenues, décors et potions."
    evidence:
      - source_url: https://play.google.com/store/apps/details?id=me.pou.app
        archive_url: https://web.archive.org/web/20261224000000/https://play.google.com/store/apps/details?id=me.pou.app
        quote: "Relevé d'audit [monnaie-intermediaire -> observed] sur wikidata-q13609402 : monnaie virtuelle Coins commercialisée en achats intégrés."
  - id: wikidata-q13609402:obs-passe-saisonnier-expirant-01
    criterion: passe-saisonnier-expirant
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-27"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-wikidata-2010-2012-batch-audit.md
    statement: "Aucun passe saisonnier payant à paliers expirant à échéance."
    evidence:
      - source_url: https://play.google.com/store/apps/details?id=me.pou.app
        archive_url: https://web.archive.org/web/20261224000000/https://play.google.com/store/apps/details?id=me.pou.app
        quote: "Relevé d'audit [passe-saisonnier-expirant -> not_observed] sur wikidata-q13609402 : absence de passe de combat périodique à perte sèche."
  - id: wikidata-q13609402:obs-fausse-urgence-01
    criterion: fausse-urgence
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-27"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-wikidata-2010-2012-batch-audit.md
    statement: "Aucune boutique rotative ni compte à rebours promotionnel artificiel en jeu."
    evidence:
      - source_url: https://play.google.com/store/apps/details?id=me.pou.app
        archive_url: https://web.archive.org/web/20261224000000/https://play.google.com/store/apps/details?id=me.pou.app
        quote: "Relevé d'audit [fausse-urgence -> not_observed] sur wikidata-q13609402 : absence d'offres éphémères à minuterie trompeuse."
  - id: wikidata-q13609402:obs-avantage-competitif-payant-01
    criterion: avantage-competitif-payant
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-27"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-wikidata-2010-2012-batch-audit.md
    statement: "Aucun bonus de statistiques ni avantage compétitif payant vendu en supplément."
    evidence:
      - source_url: https://play.google.com/store/apps/details?id=me.pou.app
        archive_url: https://web.archive.org/web/20261224000000/https://play.google.com/store/apps/details?id=me.pou.app
        quote: "Relevé d'audit [avantage-competitif-payant -> not_observed] sur wikidata-q13609402 : équité complète de gameplay sans puissance achetable."
  - id: wikidata-q13609402:obs-systeme-energie-01
    criterion: systeme-energie
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-27"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-wikidata-2010-2012-batch-audit.md
    statement: "Jauge d'énergie interdisant les mini-jeux sous 30 % (« Too Tired! ») jusqu'au sommeil temporisé ou l'usage d'une *Energizer Potion* payée en Coins."
    evidence:
      - source_url: https://play.google.com/store/apps/details?id=me.pou.app
        archive_url: https://web.archive.org/web/20261224000000/https://play.google.com/store/apps/details?id=me.pou.app
        quote: "Relevé d'audit [systeme-energie -> observed] sur wikidata-q13609402 : restriction d'accès aux mini-jeux levée par attente de sommeil ou potion achetée en Coins."
  - id: wikidata-q13609402:obs-publicite-intrusive-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/publicite-intrusive
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Intègre sur Android gratuit des bannières publicitaires permanentes et des interstitiels plein écran non sollicités lors de la navigation entre pièces et mini-jeux."
    evidence:
      - source_url: https://en.wikipedia.org/wiki/Pou_(video_game)
        archive_url: https://web.archive.org/web/20261224000000/https://en.wikipedia.org/wiki/Pou_(video_game)
        quote: "Vérification [publicite-intrusive -> observed] sur Pou : bannières persistantes et interstitiels plein écran sur l'édition gratuite Android."
  - id: wikidata-q13609402:obs-confirmshaming-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/confirmshaming
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Pou affiche une mascotte malade et en pleurs dans les rappels et l'interface pour culpabiliser l'absence de soins ou le refus d'achat de potions."
    evidence:
      - source_url: https://play.google.com/store/apps/details?id=me.pou.app
        archive_url: https://web.archive.org/web/20261224000000/https://play.google.com/store/apps/details?id=me.pou.app
        quote: "Audit Palier 2-3 [confirmshaming -> observed] sur wikidata-q13609402 (Pou) : Pou affiche une mascotte malade et en pleurs dans les rappels et l'interface pour culpabiliser l'absence de soins ou le refus d'achat de potions."
---

# Pou

Animal virtuel mobile de Zakeh proposant des packs de **Coins** en achats intégrés et une jauge d'énergie bloquant les mini-jeux sous 30 % sauf attente de sommeil ou **Energizer Potion** (audit Palier 1 : 2/6).
