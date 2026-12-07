---
title: Paiement des frais d’immigration
seo:
  slug: immigration-fee-payments
date: 2023-01-01
---

**Paiement des frais d’immigration :**

[[toc]]

## Résumé

Un service public britannique traite les demandes en ligne des personnes souhaitant entrer ou rester au Royaume-Uni. Des frais de santé sont calculés et payés dans chaque demande.

En tant que Responsable technique et Architecte de solution, j’ai conçu et livré une nouvelle couche d’intégration pour le calcul, le paiement et la consultation des frais par les agents — avec performance, conformité et résilience à l’échelle nationale.

---

## Problème

L’ancien système de gestion des frais était fragmenté, peu efficace et opéré par un prestataire tiers. Les demandeurs subissaient des retards, des erreurs de paiement et un service inégal.

Les agents n’avaient aucune visibilité en temps réel sur le statut des frais, ce qui ralentissait les vérifications et la résolution des problèmes.

La sortie prévue de l’ancien prestataire représentait un risque important pour la continuité du service et l’intégrité des données.

---

## Solution

**En bref**

- **Rôle :** Responsable technique et Architecte de solution
- **Stack :** microservices événementiels sur AWS (Kubernetes, Java, TypeScript), CI/CD, infrastructure as code
- **Échelle :** des milliers de demandes par jour, demandeurs et agents

J’ai piloté l’architecture et la livraison d’une plateforme microservices sécurisée et événementielle, intégrée aux systèmes internes de l’administration et à des services tiers.

Un objectif clé était de migrer les données de frais en production depuis l’ancien système sans interruption. J’ai conçu et piloté la stratégie de migration de bout en bout, avec validation intégrée, pistes d’audit et retour arrière.

Nous avons automatisé la CI/CD, l’infrastructure as code et la supervision sur tous les environnements pour garantir stabilité et traçabilité.

## Résultat

Le programme a basculé vers une plateforme moderne et résiliente sans aucune interruption de service.

Elle traite des milliers de demandes par jour, avec un traitement plus rapide, une meilleure visibilité pour les agents et des données plus fiables sur tout le parcours.

---