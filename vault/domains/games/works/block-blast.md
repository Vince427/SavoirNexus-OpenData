---
type: game
id: block-blast
title: "Block Blast!"
lang: fr
platforms: [ios, android]
genres: [puzzle]
game_modes: [single-player]
monetization_model: free-to-play
publication_status: released
coverage_status: audited
cover_url: https://is1-ssl.mzstatic.com/image/thumb/Purple211/v4/26/c4/50/26c450cf-41a3-3132-2097-cfb8f864140e/AppIcon-0-0-1x_U007emarketing-0-11-0-sRGB-85-220.png/512x512bb.jpg
first_release: "2022-09-23"
metadata_provenance: "Découverte store vérifiée (novembre 2026)"
tags: [jeu, audited, released, free-to-play]
observations:
  - id: block-blast:obs-coffre-aleatoire-01
    criterion: coffre-aleatoire
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Aucun coffre aléatoire ni gacha payant ; jeu de puzzle financé par la publicité."
    evidence:
      - source_url: https://www.blockblast.com/
        archive_url: https://web.archive.org/web/20261117000000/https://www.blockblast.com/
        quote: "Relevé d'audit [coffre-aleatoire -> not_observed] sur block-blast : puzzle sans loot box ni tirage payant."
  - id: block-blast:obs-monnaie-intermediaire-01
    criterion: monnaie-intermediaire
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Aucune boutique structurée autour d'une monnaie virtuelle payante en lots."
    evidence:
      - source_url: https://www.blockblast.com/
        archive_url: https://web.archive.org/web/20261117000000/https://www.blockblast.com/
        quote: "Relevé d'audit [monnaie-intermediaire -> not_observed] sur block-blast : absence d'économie à devise premium intermédiaire."
  - id: block-blast:obs-passe-saisonnier-expirant-01
    criterion: passe-saisonnier-expirant
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Aucun passe saisonnier payant à durée limitée."
    evidence:
      - source_url: https://www.blockblast.com/
        archive_url: https://web.archive.org/web/20261117000000/https://www.blockblast.com/
        quote: "Relevé d'audit [passe-saisonnier-expirant -> not_observed] sur block-blast : pas de passe de combat payant."
  - id: block-blast:obs-fausse-urgence-01
    criterion: fausse-urgence
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Aucune boutique éphémère à compte à rebours incitant à des achats directs."
    evidence:
      - source_url: https://www.blockblast.com/
        archive_url: https://web.archive.org/web/20261117000000/https://www.blockblast.com/
        quote: "Relevé d'audit [fausse-urgence -> not_observed] sur block-blast : absence d'offres commerciales temporisées."
  - id: block-blast:obs-avantage-competitif-payant-01
    criterion: avantage-competitif-payant
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Jeu solo dépourvu de mode multijoueur compétitif payant."
    evidence:
      - source_url: https://www.blockblast.com/
        archive_url: https://web.archive.org/web/20261117000000/https://www.blockblast.com/
        quote: "Relevé d'audit [avantage-competitif-payant -> not_observed] sur block-blast : puzzle solo sans duel compétitif payant."
  - id: block-blast:obs-systeme-energie-01
    criterion: systeme-energie
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Aucune jauge d'énergie ou de vies payantes limitant le lancement de parties."
    evidence:
      - source_url: https://www.blockblast.com/
        archive_url: https://web.archive.org/web/20261117000000/https://www.blockblast.com/
        quote: "Relevé d'audit [systeme-energie -> not_observed] sur block-blast : parties relançables librement sans jauge payante."
  - id: block-blast:obs-publicite-intrusive-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/publicite-intrusive
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Diffuse des publicités vidéo interstitielles plein écran non sollicitées entre les parties et redémarrages sur iOS et Android, interrompant le flux de jeu."
    evidence:
      - source_url: https://www.blockblast.com/
        archive_url: https://web.archive.org/web/20261224000000/https://www.blockblast.com/
        quote: "Vérification [publicite-intrusive -> observed] sur block-blast : diffusion d'interstitiels vidéo plein écran forcés entre les parties sur mobile."
---

# Block Blast!

Jeu de puzzle mobile gratuit (*free-to-play*) sorti sur iOS et Android en septembre 2022.
