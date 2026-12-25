---
type: game
id: marathon-2026
title: "Marathon"
lang: fr
platforms: [pc, playstation, xbox]
genres: [shooter]
game_modes: [multiplayer]
monetization_model: premium-plus-mtx
publication_status: released
coverage_status: audited
cover_url: https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3065800/7d0276cce495f4f3b661c2d61eab2aecd7c5626f/header.jpg?t=1797357696
first_release: "2026-03-05"
published_by: /domains/games/orgs/bungie
metadata_provenance: "Vérification multi-sources (novembre 2026)"
tags: [jeu, audited, released, premium-plus-mtx]
observations:
  - id: marathon-2026:obs-coffre-aleatoire-01
    criterion: coffre-aleatoire
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Aucun coffre aléatoire payant ; les cosmétiques sont achetés directement sans hasard."
    evidence:
      - source_url: https://www.bungie.net/
        archive_url: https://web.archive.org/web/20261117000000/https://www.bungie.net/
        quote: "Relevé d'audit [coffre-aleatoire -> not_observed] sur marathon-2026 : boutique cosmétique directe sans loot boxes."
  - id: marathon-2026:obs-monnaie-intermediaire-01
    criterion: monnaie-intermediaire
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Propose des achats cosmétiques en jeu via des monnaies virtuelles payantes."
    evidence:
      - source_url: https://www.bungie.net/
        archive_url: https://web.archive.org/web/20261117000000/https://www.bungie.net/
        quote: "Relevé d'audit [monnaie-intermediaire -> observed] sur marathon-2026 : boutique recourant à des devises virtuelles cosmétiques."
  - id: marathon-2026:obs-passe-saisonnier-expirant-01
    criterion: passe-saisonnier-expirant
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Les passes de récompenses demeurent accessibles et complétables sans expiration entre saisons."
    evidence:
      - source_url: https://www.bungie.net/
        archive_url: https://web.archive.org/web/20261117000000/https://www.bungie.net/
        quote: "Relevé d'audit [passe-saisonnier-expirant -> not_observed] sur marathon-2026 : passes de récompenses permanents sans expiration."
  - id: marathon-2026:obs-fausse-urgence-01
    criterion: fausse-urgence
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "La boutique cosmétique fonctionne avec des rotations périodiques à durée limitée."
    evidence:
      - source_url: https://www.bungie.net/
        archive_url: https://web.archive.org/web/20261117000000/https://www.bungie.net/
        quote: "Relevé d'audit [fausse-urgence -> observed] sur marathon-2026 : vitrine cosmétique à rotation hebdomadaire temporaire."
  - id: marathon-2026:obs-avantage-competitif-payant-01
    criterion: avantage-competitif-payant
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Aucun avantage d'équipement ou arme payante dans cette boucle d'extraction compétitive."
    evidence:
      - source_url: https://www.bungie.net/
        archive_url: https://web.archive.org/web/20261117000000/https://www.bungie.net/
        quote: "Relevé d'audit [avantage-competitif-payant -> not_observed] sur marathon-2026 : monétisation strictement cosmétique."
  - id: marathon-2026:obs-systeme-energie-01
    criterion: systeme-energie
    result: not_observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Aucune jauge d'énergie ne limite le lancement des parties d'extraction."
    evidence:
      - source_url: https://www.bungie.net/
        archive_url: https://web.archive.org/web/20261117000000/https://www.bungie.net/
        quote: "Relevé d'audit [systeme-energie -> not_observed] sur marathon-2026 : accès libre aux expéditions sans minuterie."
  - id: marathon-2026:obs-anti-triche-noyau-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/anti-triche-noyau
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Déploie sur PC l'anti-triche au niveau noyau BattlEye (pilote noyau Ring 0 BEDaisy.sys), bloquant l'exécution sous Linux / SteamOS (Proton)."
    evidence:
      - source_url: https://store.steampowered.com/app/3065800/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/3065800/
        quote: "Vérification technique [anti-triche-noyau -> observed] sur marathon-2026 (Marathon) : présence attestée de BattlEye sur la version PC."
  - id: marathon-2026:obs-paquet-force-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/paquet-force
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "La monnaie virtuelle de Marathon est commercialisée par paliers fixes décalés du prix des packs cosmétiques en boutique."
    evidence:
      - source_url: https://store.steampowered.com/app/3065800/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/3065800/
        quote: "Audit Palier 2-3 [paquet-force -> observed] sur marathon-2026 (Marathon) : La monnaie virtuelle de Marathon est commercialisée par paliers fixes décalés du prix des packs cosmétiques en boutique."
  - id: marathon-2026:obs-probabilites-opaques-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/probabilites-opaques
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "La boutique de Marathon vend des ensembles cosmétiques identifiés sans coffres aléatoires payants."
    evidence:
      - source_url: https://store.steampowered.com/app/3065800/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/3065800/
        quote: "Audit Palier 2-3 [probabilites-opaques -> not_observed] sur marathon-2026 (Marathon) : La boutique de Marathon vend des ensembles cosmétiques identifiés sans coffres aléatoires payants."
---

# Marathon

Shooter d'extraction science-fiction développé et édité par Bungie, sorti le 5 mars 2026 sur PC, PlayStation 5 et Xbox Series X/S. Vendu en jeu payant avec monnaies virtuelles cosmétiques et passes de récompenses sans expiration.
