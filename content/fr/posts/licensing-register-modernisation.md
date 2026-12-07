---
title: Modernisation d’un registre public des licences
seo:
  slug: licensing-register-modernisation
  description: Remplacer le registre des licences en fin de vie d’une collectivité par un service public rapide et accessible, hébergé en périphérie de réseau.
date: 2026-04-01
---

**Modernisation d’un registre public des licences :**

[[toc]]

## Résumé

Une collectivité locale londonienne a l’obligation légale de publier en ligne ses licences d’établissement et les demandes en cours. Habitants, entreprises, police et agents consultent le registre pour vérifier les licences, leurs conditions et les demandes ouvertes aux observations.

En tant que Responsable technique et Architecte de solution, j’ai conçu et développé son remplaçant : un service public rapide et accessible sur une plateforme serverless en périphérie de réseau, alimenté chaque nuit par les données de licences de la collectivité.

---

## Problème

Le registre reposait sur un module de gestion de contenu en fin de vie, voué à disparaître. Il contenait environ 30 500 enregistrements dans une table unique de 29 champs, sans design responsive, sans filtres et sans API.

Les pages étaient lentes — 1,4 s avant le premier octet, 14 scripts bloquants et 1,5 Mo de balises — et les données sources présentaient des lacunes : 26 % des demandes faisaient référence à des licences inexistantes.

---

## Solution

**En bref**

- **Rôle :** Responsable technique et Architecte de solution, développeur principal
- **Durée :** 7 mois, 2026 (avril–novembre)
- **Équipe :** développeur principal travaillant avec des agents de codage IA ; partenaires données, plateforme, cybersécurité et design
- **Secteur :** Collectivité locale
- **Stack :** Next.js, React, TypeScript, Cloudflare Workers, D1, R2, Azure Container Apps Jobs, GitHub Actions, GOV.UK Frontend

**Volumétrie et échelle**

- Environ 30 500 enregistrements publics : 28 048 demandes et 2 507 licences
- 122 193 lignes chargées chaque nuit, basculées en production en une seule étape atomique
- Dimensionné pour 7 800 pages vues par jour et 10 fois plus (78 000), avec un pic à 4,3 requêtes par seconde
- Pages en moins de 0,5 s au p95 (objectif) : 335 ms mesurées sur l’environnement de test déployé, API à 34 ms au p95
- Un cache de pages en périphérie divise par 15,6 les lectures en base en période de pic

Conception de l’architecture, puis refonte en cours de projet : d’une architecture à conteneurs avec lien direct vers la base à une approche edge-first — les requêtes publiques n’atteignent jamais les systèmes internes et le coût d’exploitation a baissé.

Développement d’un chargement nocturne qui n’importe que les champs autorisés, met en quarantaine les lignes invalides, journalise chaque exécution et bascule les données de façon atomique.

Refonte de la recherche avec indexation plein texte et filtres par statut, type et quartier, et des fiches détaillées lisibles — un seul tableau d’horaires au lieu de 14 lignes.

Sécurisation en périphérie avec règles de pare-feu et limitation de débit ; les sondes de scanners représentaient environ 36 % des requêtes.

Livraison avec des agents de codage IA encadrés par des contrôles qualité stricts : environ 1 180 tests unitaires, 105 tests navigateur, tests de contrat d’API, et analyses de sécurité statiques, de dépendances et dynamiques en CI.

## Résultat

Livré en environ 80 pull requests sur 7 mois. Les chargements nocturnes tournent en production depuis novembre 2026 ; l’ouverture au public suivra la validation sécurité finale et la bascule du nom de domaine.

**Expérience utilisateur :** Des pages responsives et accessibles selon les modèles GOV.UK (objectif WCAG 2.2 AA), une recherche et des filtres là où il n’y en avait pas, des fiches en langage clair et un accès direct pour commenter les demandes — 75 à 138 Ko de HTML par page au lieu de mégaoctets de scripts.

**Impact métier :** Fin de la dépendance à une plateforme en fin de vie ; coût d’exploitation estimé à environ 13 £ par mois et par environnement, contre 30 à 140 £ pour la première conception ; seules les données autorisées quittent les systèmes internes ; conçu pour s’étendre à d’autres registres de la collectivité comme le stationnement, l’urbanisme et le contrôle des constructions.

---