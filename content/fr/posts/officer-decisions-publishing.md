---
title: Publication des décisions administratives d’une collectivité
seo:
  slug: officer-decisions-publishing
  description: Un service en périphérie de réseau pour rédiger, approuver et publier les décisions des agents d’une collectivité, livré par un seul ingénieur avec des agents IA en 3,5 mois.
date: 2026-08-01
---

**Publication des décisions administratives d’une collectivité :**

[[toc]]

## Résumé

Une collectivité locale londonienne doit publier les décisions prises par ses agents, avec un compte rendu écrit légal complet. Son site de démocratie locale reposait sur un logiciel de gestion des instances hérité.

En tant que Responsable technique et Architecte — seul ingénieur, travaillant avec des agents de codage IA — j’ai conçu et livré la première section de son remplaçant : des décisions rédigées et approuvées dans Microsoft 365, puis publiées pour les habitants sur une plateforme serverless en périphérie de réseau.

---

## Problème

La publication reposait sur un produit hébergé par le fournisseur, complété par des documents Word, des e-mails et une relecture manuelle. La collectivité voulait réduire cette dépendance sans perdre les preuves d’approbation, la traçabilité ni le registre public.

Chaque décision publiée devait comporter un compte rendu écrit légal complet, et rien des circuits d’approbation internes — e-mails, noms des approbateurs, commentaires, liens internes — ne devait apparaître dans la version publique.

---

## Solution

**En bref**

- **Rôle :** Responsable technique et Architecte, seul ingénieur avec des agents de codage IA
- **Durée :** environ 3,5 mois, 2026
- **Équipe :** 1 ingénieur et des agents IA ; partenaires Power Platform et infrastructure
- **Secteur :** Collectivité locale
- **Stack :** TypeScript, Hono, Cloudflare Workers, D1, R2, SharePoint et Power Automate, GOV.UK Frontend, GitHub Actions, OpenTofu

**Volumétrie et échelle**

- Conçu pour 300 décisions par an, avec une marge jusqu’à 720 sans refonte
- 500 requêtes par heure en pic, environ 15 000 par mois (estimations)
- Pages en moins de 500 ms au p95 (objectif) : 24 à 97 ms mesurées en tests de charge locaux sur 10 000 décisions et 2 000 PDF
- Test de pic à 500 utilisateurs virtuels avec 0 % d’erreurs ; l’API de lecture a tenu 322 ms au p95 à environ 1 200 fois la charge de pointe
- Objectif de disponibilité de 99,9 % par mois ; reprise en moins de 8 heures, perte de données inférieure à 24 heures

Conception de l’architecture sous forme de dossier de conception relisible — 14 décisions d’architecture, 2 contrats d’API, un modèle de menaces et des runbooks — rédigé par des agents architectes IA orchestrés et arbitré par moi.

Séparation de la lecture et de l’écriture en services distincts : le lecteur n’est accessible qu’en interne, l’ingestion uniquement depuis le réseau de la collectivité avec une clé, et les données restent dans l’UE.

Compte rendu écrit légal rendu obligatoire à l’ingestion, avec rejet des enregistrements incomplets, et liste blanche publique pour que les données d’approbation internes n’atteignent jamais les habitants.

Qualité et sécurité automatisées : environ 320 tests avec 98 à 100 % de couverture de lignes, tests de contrat d’API, parcours navigateur avec contrôles d’accessibilité, analyse statique et des dépendances, et nomenclature logicielle.

Proposition d’une migration section par section pour que les autres rubriques héritées basculent une à une sur la même adresse web.

## Résultat

Première mise en production en décembre 2026, après 79 pull requests fusionnées en environ 3,5 mois par un seul ingénieur travaillant avec des agents IA.

**Expérience utilisateur :** 4 parcours — rédacteur, relecteur, recherche et fiche de décision avec téléchargement du PDF pour les habitants ; modèles GOV.UK, aucune connexion requise pour les habitants, objectif WCAG 2.2 AA avec zéro violation d’accessibilité automatisée.

**Impact métier :** Un coût d’exploitation d’environ 69 $ par an pour la plateforme, sans nouvelle dépense Azure ; la première étape du retrait d’un fournisseur historique ; un modèle réutilisable pour les autres services de démocratie locale. Économie par rapport au contrat existant : TBC.

---