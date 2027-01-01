---
type: game
id: elden-ring
title: "Elden Ring"
lang: fr
platforms: [pc, playstation, xbox]
genres: [rpg, action]
game_modes: [single-player, multiplayer, co-op]
monetization_model: premium
coverage_status: audited
first_release: 2022-02-25
wikidata_id: Q64826862
developer: "FromSoftware"
wikidata_status: verified
metadata_provenance: "Wikidata (CC0)"
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1245620/header.jpg
published_by: /domains/games/orgs/bandai-namco
server_status: online
delisted_status: available
physical_media_status: complete-on-disc
coop_modes: [online-coop]
observations:
  - id: elden-ring:obs-coffre-aleatoire-01
    author: audit-rpg-solo-batch2
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-rpg-solo-batch2-gameplay-audit.md
    statement: "Aucun coffre à butin payant, aucun tirage de loterie ni gacha."
    evidence:
      - source_url: https://store.steampowered.com/app/1245620/ELDEN_RING/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1245620/ELDEN_RING/
        quote: "Audit structurel [coffre-aleatoire] sur elden-ring : achat unique premium sans caisses de butin aléatoires ni tirages payants."
  - id: elden-ring:obs-monnaie-intermediaire-01
    author: audit-rpg-solo-batch2
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/monnaie-intermediaire
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-rpg-solo-batch2-gameplay-audit.md
    statement: "Les Runes sont la seule monnaie et unité de progression, collectées strictement en jeu lors des affrontements ; aucune possibilité d'achat de Runes par argent réel."
    evidence:
      - source_url: https://store.steampowered.com/app/1245620/ELDEN_RING/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1245620/ELDEN_RING/
        quote: "Audit structurel [monnaie-intermediaire] sur elden-ring : économie strictement interne au gameplay sans vente de devises virtuelles."
  - id: elden-ring:obs-passe-saisonnier-expirant-01
    author: audit-rpg-solo-batch2
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/passe-saisonnier-expirant
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-rpg-solo-batch2-gameplay-audit.md
    statement: "Pas de passe de combat, aucune saisonnalité artificielle imposée ni compteurs d'énergie contraignant le temps de jeu."
    evidence:
      - source_url: https://store.steampowered.com/app/1245620/ELDEN_RING/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1245620/ELDEN_RING/
        quote: "Audit structurel [passe-saisonnier-expirant] sur elden-ring : contenu intégralement pérenne sans passe saisonnier expirant."
  - id: elden-ring:obs-fausse-urgence-01
    author: audit-rpg-solo-batch2
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-rpg-solo-batch2-gameplay-audit.md
    statement: "Pas de passe de combat, aucune saisonnalité artificielle imposée ni compteurs d'énergie contraignant le temps de jeu."
    evidence:
      - source_url: https://store.steampowered.com/app/1245620/ELDEN_RING/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1245620/ELDEN_RING/
        quote: "Audit structurel [fausse-urgence] sur elden-ring : absence de boutique éphémère ou de compte à rebours promotionnel."
  - id: elden-ring:obs-avantage-competitif-payant-01
    author: audit-rpg-solo-batch2
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-rpg-solo-batch2-gameplay-audit.md
    statement: "Aucun équipement, arme ou sortilège ne peut s'acquérir via une boutique réelle."
    evidence:
      - source_url: https://store.steampowered.com/app/1245620/ELDEN_RING/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1245620/ELDEN_RING/
        quote: "Audit structurel [avantage-competitif-payant] sur elden-ring : progression fondée uniquement sur le jeu sans avantage achetable."
  - id: elden-ring:obs-systeme-energie-01
    author: audit-rpg-solo-batch2
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-10-21"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-rpg-solo-batch2-gameplay-audit.md
    statement: "Sessions de jeu illimitées sans jauge d'endurance ni minuterie de rechargement payante."
    evidence:
      - source_url: https://store.steampowered.com/app/1245620/ELDEN_RING/
        archive_url: https://web.archive.org/web/20241015000000/https://store.steampowered.com/app/1245620/ELDEN_RING/
        quote: "Audit structurel [systeme-energie] sur elden-ring : accès continu aux parties sans système de vies ou d'énergie payant."
  - id: elden-ring:obs-anti-triche-noyau-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/anti-triche-noyau
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Déploie sur PC l'anti-triche au niveau noyau Easy Anti-Cheat (pilote noyau Ring 0 EasyAntiCheat.sys / EasyAntiCheat_EOS.sys)."
    evidence:
      - source_url: https://store.steampowered.com/app/1245620/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/1245620/
        quote: "Vérification technique [anti-triche-noyau -> observed] sur elden-ring (Elden Ring) : présence attestée de Easy Anti-Cheat sur la version PC."
  - id: elden-ring:obs-violence-graphique-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/violence-graphique
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Dépeint des scènes explicites de violence sanglante, blessures graves ou démembrements (descripteur de contenu Steam n° 2 : Violence fréquente ou gore)."
    evidence:
      - source_url: https://store.steampowered.com/app/1245620/ELDEN_RING/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1245620/ELDEN_RING/
        quote: "Vérification Steam content_descriptors [id=2 Frequent Violence or Gore] sur elden-ring (Elden Ring) : violence graphique et gore explicites déclarés."
  - id: elden-ring:obs-religion-centrale-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/religion-centrale
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-truth-audit-zero-false-negatives.md
    statement: "Construit toute sa mythologie politique autour du dogme de l'Ordre d'Or, des Deux Doigts, de l'hérésie et du renversement des dieux extérieurs."
    evidence:
      - source_url: https://store.steampowered.com/app/1245620/ELDEN_RING/
        archive_url: https://web.archive.org/web/20261225000000/https://store.steampowered.com/app/1245620/ELDEN_RING/
        quote: "Vérification thématique [religion-centrale -> observed] sur elden-ring (Elden Ring) : Construit toute sa mythologie politique autour du dogme de l'Ordre d'Or, des Deux Doigts, de l'hérésie et du renversement des dieux extérieurs."
---

# Elden Ring

Chef-d'œuvre action-RPG en monde ouvert imaginé par Hidetaka Miyazaki et George R. R. Martin.