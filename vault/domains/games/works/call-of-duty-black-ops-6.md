---
type: game
id: call-of-duty-black-ops-6
title: "Call of Duty: Black Ops 6"
lang: fr
platforms: [pc, playstation, xbox]
genres: [shooter, action]
game_modes: [single-player, multiplayer, co-op]
monetization_model: premium-plus-mtx
coverage_status: audited
first_release: 2024-10-25
cover_url: https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2933620/header.jpg
published_by: /domains/games/orgs/activision
wikidata_id: Q125962931
developer: "Treyarch, Raven Software"
metadata_provenance: "Wikidata (CC0)"
aliases:
  - "BO6"
tags: [jeu, premium-plus-mtx, shooter, action, guerre, violence-graphique, monnaie-intermediaire, passe-saisonnier-expirant]

claims:
  - id: call-of-duty-black-ops-6:c01
    statement: >
      La campagne et le multijoueur mettent en scène des opérations militaires et un conflit armé
      d'espionnage international au début des années 1990 (guerre du Golfe).
    pattern: /patterns/guerre
    status: verified
    confidence: proven
    severity: 4
    valid_from: 2024-10-25
    evidence:
      - kind: article
        source_url: https://www.esrb.org/ratings/40149/call-of-duty-black-ops-6/
        archive_url: http://web.archive.org/web/20241025000000/https://www.esrb.org/ratings/40149/call-of-duty-black-ops-6/
        captured: 2024-10-25
        quote: >
          Players engage in combat missions in a military/spy thriller setting, using firearms and explosives.

  - id: call-of-duty-black-ops-6:c02
    statement: >
      Les combats comportent des tirs sanglants, du démembrement et des éliminations violentes au corps à corps.
    pattern: /patterns/violence-graphique
    status: verified
    confidence: proven
    severity: 4
    valid_from: 2024-10-25
    evidence:
      - kind: article
        source_url: https://www.esrb.org/ratings/40149/call-of-duty-black-ops-6/
        archive_url: http://web.archive.org/web/20241025000000/https://www.esrb.org/ratings/40149/call-of-duty-black-ops-6/
        captured: 2024-10-25
        quote: >
          Large blood-splatter effects occur as characters are shot; decapitation and dismemberment occur frequently.

  - id: call-of-duty-black-ops-6:c03
    statement: >
      L'accès aux objets cosmétiques et passes de combat s'effectue via des Points COD (CP) vendus contre de l'argent réel.
    pattern: /patterns/monnaie-intermediaire
    status: verified
    confidence: proven
    severity: 3
    valid_from: 2024-10-25
    evidence:
      - kind: article
        source_url: https://support.activision.com/articles/call-of-duty-points
        archive_url: http://web.archive.org/web/20241025000000/https://support.activision.com/articles/call-of-duty-points
        captured: 2024-10-25
        quote: >
          Call of Duty Points (CP) are the optional in-game currency you can use to obtain content in Black Ops 6.

  - id: call-of-duty-black-ops-6:c04
    statement: >
      Le passe de combat fonctionne par saisons avec des récompenses expirant à chaque nouvelle saison.
    pattern: /patterns/passe-saisonnier-expirant
    status: verified
    confidence: proven
    severity: 3
    valid_from: 2024-11-14
    evidence:
      - kind: article
        source_url: https://www.callofduty.com/blog/2024/11/call-of-duty-black-ops-6-season-01-announcement
        archive_url: http://web.archive.org/web/20241114000000/https://www.callofduty.com/blog/2024/11/call-of-duty-black-ops-6-season-01-announcement
        captured: 2024-11-14
        quote: >
          Battle Pass progression and unlockable rewards reset at the end of the season.
observations:
  - id: call-of-duty-black-ops-6:obs-systeme-energie-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/systeme-energie
    result: not_observed
    checked_at: "2026-10-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Accès illimité aux parties multijoueur, Zombies et campagne solo."
    evidence:
      - source_url: https://www.callofduty.com/blackops6
        archive_url: https://web.archive.org/web/20241015000000/https://www.callofduty.com/blackops6
        quote: "Relevé d'audit Lot 4 [systeme-energie -> not_observed] sur call-of-duty-black-ops-6 : Accès illimité aux parties multijoueur, Zombies et campagne solo."
  - id: call-of-duty-black-ops-6:obs-coffre-aleatoire-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/coffre-aleatoire
    result: not_observed
    checked_at: "2026-10-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Aucune caisse de butin aléatoire payante ; la boutique propose des packs d'opérateurs au contenu fixe affiché."
    evidence:
      - source_url: https://www.callofduty.com/blackops6
        archive_url: https://web.archive.org/web/20241015000000/https://www.callofduty.com/blackops6
        quote: "Relevé d'audit Lot 4 [coffre-aleatoire -> not_observed] sur call-of-duty-black-ops-6 : Aucune caisse de butin aléatoire payante ; la boutique propose des packs d'opérateurs au contenu fixe affiché."
  - id: call-of-duty-black-ops-6:obs-avantage-competitif-payant-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/avantage-competitif-payant
    result: not_observed
    checked_at: "2026-10-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Les nouvelles armes sont accessibles sur les paliers gratuits ou défis d'armurerie ; les packs payants sont cosmétiques."
    evidence:
      - source_url: https://www.callofduty.com/blackops6
        archive_url: https://web.archive.org/web/20241015000000/https://www.callofduty.com/blackops6
        quote: "Relevé d'audit Lot 4 [avantage-competitif-payant -> not_observed] sur call-of-duty-black-ops-6 : Les nouvelles armes sont accessibles sur les paliers gratuits ou défis d'armurerie ; les packs payants sont cosmétiques."
  - id: call-of-duty-black-ops-6:obs-fausse-urgence-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/fausse-urgence
    result: observed
    checked_at: "2026-10-24"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-10-live-service-batch4-gameplay-audit.md
    statement: "Rotation temporaire des packs cosmétiques dans la boutique en ligne."
    evidence:
      - source_url: https://www.callofduty.com/blackops6
        archive_url: https://web.archive.org/web/20241015000000/https://www.callofduty.com/blackops6
        quote: "Relevé d'audit Lot 4 [fausse-urgence -> observed] sur call-of-duty-black-ops-6 : Rotation temporaire des packs cosmétiques dans la boutique en ligne."
  - id: call-of-duty-black-ops-6:obs-anti-triche-noyau-01
    criterion: anti-triche-noyau
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Déploie le pilote anti-triche au niveau noyau Ring 0 RICOCHET Anti-Cheat (randgrid.sys) obligatoire sur PC pour lancer le jeu."
    evidence:
      - source_url: https://www.callofduty.com/blackops6
        archive_url: https://web.archive.org/web/20261117000000/https://www.callofduty.com/blackops6
        quote: "Relevé UE [anti-triche-noyau -> observed] sur call-of-duty-black-ops-6 : pilote noyau RICOCHET Anti-Cheat exigé sur PC."
  - id: call-of-duty-black-ops-6:obs-connexion-permanente-solo-01
    criterion: connexion-permanente-solo
    result: observed
    status: verified
    author: savoirnexus-audit
    ontology_version: "1.0.0"
    checked_at: "2026-11-18"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-11-cataloged-and-eu-criteria-audit.md
    statement: "Exige une connexion Internet permanente dans tous les modes, y compris la campagne scénarisée solo, en raison du streaming continu de textures."
    evidence:
      - source_url: https://www.callofduty.com/blackops6
        archive_url: https://web.archive.org/web/20261117000000/https://www.callofduty.com/blackops6
        quote: "Relevé UE [connexion-permanente-solo -> observed] sur call-of-duty-black-ops-6 : connexion Internet continue requise y compris pour la campagne solo."
  - id: call-of-duty-black-ops-6:obs-paquet-force-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/paquet-force
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-ultra-rare-patterns-audit.md
    statement: "Les Points COD (CP) sont vendus par paliers fixes (200, 500, 1 100, 2 400, 5 000) décalés de nombreux packs boutique (1 400, 1 800 ou 3 000 CP), imposant l'achat d'un surplus."
    evidence:
      - source_url: https://store.steampowered.com/app/2933620/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2933620/
        quote: "Audit Palier 2 [paquet-force -> observed] sur call-of-duty-black-ops-6 : Les Points COD (CP) sont vendus par paliers fixes (200, 500, 1 100, 2 400, 5 000) décalés de nombreux packs boutique (1 400, 1 800 ou 3 000"
  - id: call-of-duty-black-ops-6:obs-probabilites-opaques-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/probabilites-opaques
    result: not_observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "La boutique de Call of Duty: Black Ops 6 vend des packs d'opérateurs et d'armes au contenu intégralement visible avant achat, sans coffres aléatoires."
    evidence:
      - source_url: https://store.steampowered.com/app/2933620/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2933620/
        quote: "Audit Palier 2-3 [probabilites-opaques -> not_observed] sur call-of-duty-black-ops-6 (Call of Duty: Black Ops 6) : La boutique de Call of Duty: Black Ops 6 vend des packs d'opérateurs et d'armes au contenu intégralement visible avant achat, sans coffres aléatoires."
  - id: call-of-duty-black-ops-6:obs-prix-barre-fictif-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/prix-barre-fictif
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Les lots et packs Pro/BlackCell affichent des valeurs estimées supérieures en Points CP servant d'ancrage tarifaire dès leur mise en ligne."
    evidence:
      - source_url: https://store.steampowered.com/app/2933620/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2933620/
        quote: "Audit Palier 2-3 [prix-barre-fictif -> observed] sur call-of-duty-black-ops-6 (Call of Duty: Black Ops 6) : Les lots et packs Pro/BlackCell affichent des valeurs estimées supérieures en Points CP servant d'ancrage tarifaire dès leur mise en ligne."
  - id: call-of-duty-black-ops-6:obs-achat-accidentel-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/achat-accidentel
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Les écrans d'accueil, de Passe de combat et d'armurerie placent les boutons d'achat de packs et sauts de paliers en CP directement à côté des actions courantes d'équipement."
    evidence:
      - source_url: https://store.steampowered.com/app/2933620/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2933620/
        quote: "Audit Palier 2-3 [achat-accidentel -> observed] sur call-of-duty-black-ops-6 (Call of Duty: Black Ops 6) : Les écrans d'accueil, de Passe de combat et d'armurerie placent les boutons d'achat de packs et sauts de paliers en CP directement à côté des actions courantes d'équipement."
  - id: call-of-duty-black-ops-6:obs-pression-sociale-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/pression-sociale
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Les récompenses d'escouade, le jeu classé en équipe et l'exposition en salon des packs BlackCell entretiennent une pression de groupe."
    evidence:
      - source_url: https://store.steampowered.com/app/2933620/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2933620/
        quote: "Audit Palier 2-3 [pression-sociale -> observed] sur call-of-duty-black-ops-6 (Call of Duty: Black Ops 6) : Les récompenses d'escouade, le jeu classé en équipe et l'exposition en salon des packs BlackCell entretiennent une pression de groupe."
  - id: call-of-duty-black-ops-6:obs-tarification-dynamique-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/tarification-dynamique
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "L'onglet « Pour vous » de la boutique personnalise les bundles mis en avant selon les armes et opérateurs utilisés par le joueur."
    evidence:
      - source_url: https://store.steampowered.com/app/2933620/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2933620/
        quote: "Audit Palier 2-3 [tarification-dynamique -> observed] sur call-of-duty-black-ops-6 (Call of Duty: Black Ops 6) : L'onglet « Pour vous » de la boutique personnalise les bundles mis en avant selon les armes et opérateurs utilisés par le joueur."
  - id: call-of-duty-black-ops-6:obs-guerre-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/guerre
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Opérations militaires contemporaines, combats armés et théâtre de guerre au premier plan de la campagne et du multijoueur."
    evidence:
      - source_url: https://store.steampowered.com/app/2933620/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2933620/
        quote: "Audit Palier 2-3 [guerre -> observed] sur call-of-duty-black-ops-6 (Call of Duty: Black Ops 6) : Opérations militaires contemporaines, combats armés et théâtre de guerre au premier plan de la campagne et du multijoueur."
  - id: call-of-duty-black-ops-6:obs-violence-graphique-01
    author: savoirnexus-editorial
    status: verified
    ontology_version: "1.1.0"
    criterion: /patterns/violence-graphique
    result: observed
    checked_at: "2026-12-25"
    method: store-and-gameplay-review
    audit_trail: docs/audits/2026-12-palier2-3-deep-monetization-audit.md
    statement: "Classé PEGI 18 / ESRB M (Blood and Gore) : tirs sanglants, exécutions rapprochées et démembrements par explosifs."
    evidence:
      - source_url: https://store.steampowered.com/app/2933620/
        archive_url: https://web.archive.org/web/20261224000000/https://store.steampowered.com/app/2933620/
        quote: "Audit Palier 2-3 [violence-graphique -> observed] sur call-of-duty-black-ops-6 (Call of Duty: Black Ops 6) : Classé PEGI 18 / ESRB M (Blood and Gore) : tirs sanglants, exécutions rapprochées et démembrements par explosifs."
---

# Call of Duty: Black Ops 6

Thriller d'espionnage intense des années 90 développé par Treyarch et Raven Software.
