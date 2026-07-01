# Rapport de stage - Mini ERP 2NGE

## 1. Présentation de l'entreprise 2NGE

2NGE est une entreprise spécialisée dans la conception électrique, l'intégration, les systèmes de contrôle industriels et les panneaux électriques. Elle intervient dans un domaine technique où la rigueur, le suivi des tâches, la gestion des documents et la communication interne sont essentiels.

Dans ce contexte, l'entreprise utilise et fait évoluer un mini ERP interne afin de mieux organiser ses opérations : suivi des projets, gestion des tâches, production de documents, facturation, suivi des employés et amélioration de l'interface utilisée par les équipes.

## 2. Contexte du stage

Mon stage ne consistait pas à développer entièrement le SaaS mini ERP à partir de zéro. Le mini ERP existait déjà comme projet interne, et mon rôle était de participer à son amélioration à travers des tâches spécifiques confiées par l'entreprise.

Suite à une réunion de suivi, les fonctionnalités du mini ERP ont été présentées, ainsi que les démarches suivies pour les tâches réalisées et à réaliser. Il a été convenu que mon travail commencerait principalement par le design de l'application, afin de faciliter ensuite le développement et l'intégration des autres fonctionnalités.

Les points abordés pendant cette réunion étaient les suivants :

- mise en place d'un système de suivi du temps des tâches ;
- affichage d'un indicateur en rouge en cas de dépassement du temps prévu ;
- ajout d'un système de notification à la fin d'un projet ;
- intégration d'une liaison avec les courriels ;
- amélioration du design du mini ERP ;
- création de factures en PDF avec possibilité de personnalisation.

Le stage s'inscrit donc dans une logique de contribution progressive à un outil existant, avec des missions ciblées, utiles pour l'organisation interne de 2NGE.

## 3. Objectif du stage

L'objectif de mon stage est de contribuer à l'amélioration du mini ERP de 2NGE en travaillant sur des fonctionnalités précises demandées par l'entreprise.

Les objectifs principaux sont :

1. améliorer l'ergonomie et le design de l'interface ;
2. faciliter le suivi du temps passé sur les tâches ;
3. rendre visibles les dépassements de temps grâce à un indicateur rouge ;
4. ajouter des notifications lorsque les projets arrivent à leur fin ;
5. préparer une liaison avec les courriels pour améliorer la communication ;
6. permettre la génération de factures PDF personnalisables.

Ces objectifs visent à rendre l'application plus pratique pour les employés et plus adaptée aux besoins opérationnels de l'entreprise.

## 4. Description générale du mini ERP

Le mini ERP 2NGE est une application web interne composée d'un frontend et d'un backend. Il regroupe plusieurs modules nécessaires au fonctionnement de l'entreprise : clients, projets, soumissions, stock, ordres de fabrication, employés, fournisseurs, bons de commande, bons de livraison et factures.

Dans le cadre de mon stage, je ne présente pas ces modules comme un travail réalisé entièrement par moi, mais comme l'environnement technique et fonctionnel dans lequel mes tâches s'intègrent.

Le frontend est l'interface utilisée par les employés. Il permet de naviguer entre les pages du mini ERP et de consulter ou modifier les données selon le rôle de l'utilisateur.

Le backend expose une API REST qui gère les données, les opérations métier, l'authentification, la génération de documents et la base SQLite.

## 5. Besoins fonctionnels liés à mon stage

Les besoins fonctionnels directement liés à mon stage sont les suivants :

- proposer une interface plus claire, plus cohérente et plus facile à utiliser ;
- rendre les écrans du mini ERP plus lisibles pour les employés ;
- suivre le temps prévu et le temps réel des tâches ;
- afficher visuellement les tâches en dépassement ;
- prévenir l'utilisateur lorsqu'un projet est terminé ou arrive à une étape importante ;
- intégrer une liaison avec les courriels afin de faciliter les échanges ;
- générer des factures PDF propres et personnalisables ;
- garder une cohérence entre les données du projet, du client et de la facture ;
- préparer les fonctionnalités de façon progressive pour ne pas perturber l'existant.

Ces besoins sont centrés sur l'amélioration de l'expérience utilisateur, la communication, la traçabilité et la génération documentaire.

## 6. Architecture technique du projet

Le mini ERP repose sur une architecture client-serveur en trois couches.

### Couche présentation

La couche présentation est développée avec Vue 3 et Vite. Elle se trouve dans le dossier `mini_erp_frontend`.

Éléments principaux :

- `src/views` : pages fonctionnelles de l'application ;
- `src/components` : composants communs comme la barre latérale et la barre supérieure ;
- `src/router/index.js` : routes de l'application et restrictions par rôle ;
- `src/composables/useAuth.js` : gestion de l'authentification côté frontend.

Cette couche est particulièrement importante pour mon stage, car le design et l'ergonomie font partie des premières tâches confiées.

### Couche application

La couche application est développée avec FastAPI dans le dossier `mini_erp_backend`.

Éléments principaux :

- `main.py` : routes principales de l'API ;
- `auth.py` et `auth_routes.py` : authentification, rôles et utilisateurs ;
- `models.py` : modèles de base de données ;
- `schemas.py` : schémas de validation ;
- `pdf_templates_2nge.py` et `generer_soumission.py` : génération de documents ;
- `api.py` et `rag_2nge.py` : logique liée au chatbot et au RAG.

### Couche données

La base de données utilisée est SQLite avec SQLAlchemy. Le fichier principal est :

```text
mini_erp_backend/mini_erp.db
```

La configuration se trouve dans :

```text
mini_erp_backend/db.py
```

Les données du mini ERP servent de base aux fonctionnalités de suivi, de facturation, de notification et de génération documentaire.

## 7. Tâches spécifiques du stage

### Design du mini ERP

La première tâche retenue consiste à travailler sur le design du mini ERP. L'objectif est de rendre l'interface plus claire, plus moderne et plus simple à utiliser.

Ce travail peut inclure :

- amélioration de la disposition des pages ;
- meilleure hiérarchie visuelle ;
- cohérence des couleurs, boutons et tableaux ;
- amélioration de la lisibilité des informations importantes ;
- adaptation de l'interface aux usages réels des employés.

Cette étape est importante, car une interface bien structurée facilite ensuite l'intégration des autres fonctionnalités.

### Suivi du temps des tâches

Une autre tâche importante est la mise en place d'un système de suivi du temps. Le principe est de comparer le temps prévu pour une tâche avec le temps réellement consommé.

Le système doit permettre :

- d'indiquer un temps estimé ;
- de suivre le temps réalisé ;
- de détecter un dépassement ;
- d'aider le responsable à mieux comprendre l'avancement du travail.

### Indicateur rouge en cas de dépassement

Lorsqu'une tâche dépasse le temps prévu, l'interface doit afficher un indicateur visuel en rouge. Cela permet d'attirer rapidement l'attention de l'utilisateur sur un retard ou un risque.

Cette fonctionnalité améliore la lisibilité du suivi de projet, car l'utilisateur peut identifier les problèmes sans devoir analyser tous les détails manuellement.

### Notification à la fin d'un projet

Le mini ERP doit aussi intégrer un système de notification lorsqu'un projet est terminé ou atteint une étape finale.

L'objectif est de prévenir les personnes concernées afin de faciliter la suite du processus : vérification, livraison, facturation ou archivage.

### Liaison avec les courriels

L'intégration d'une liaison avec les courriels vise à améliorer la communication autour des projets. Cette fonctionnalité peut servir à envoyer des notifications, transmettre des documents ou informer les personnes concernées d'un changement important.

Cette tâche nécessite de bien réfléchir aux informations envoyées, aux destinataires et aux moments où les courriels doivent être déclenchés.

### Factures PDF personnalisables

La création de factures en PDF avec personnalisation est une fonctionnalité importante pour la partie administrative. Elle permet de produire des documents professionnels adaptés à l'identité et aux besoins de 2NGE.

Les éléments concernés peuvent être :

- informations du client ;
- informations du projet ;
- lignes de facturation ;
- montant total ;
- logo ou en-tête de l'entreprise ;
- mise en page claire et imprimable.

## 8. Travail réalisé et démarche suivie

La démarche suivie pendant le stage repose sur une progression par étapes :

1. compréhension du mini ERP existant ;
2. analyse des modules déjà présents ;
3. identification des tâches confiées pendant la réunion ;
4. démarrage par le design de l'application ;
5. préparation des améliorations fonctionnelles ;
6. documentation des choix techniques et fonctionnels ;
7. validation progressive avec l'encadrant.

Cette démarche permet d'éviter de modifier trop rapidement l'existant et de construire les améliorations de manière sûre.

## 9. Travail restant

Les tâches à poursuivre ou finaliser sont :

- compléter le design des pages principales ;
- définir précisément les écrans concernés par le suivi du temps ;
- intégrer l'indicateur rouge sur les tâches en dépassement ;
- définir les règles de déclenchement des notifications de fin de projet ;
- préciser le fonctionnement de la liaison avec les courriels ;
- finaliser le modèle de facture PDF personnalisable ;
- tester les fonctionnalités avec des cas réels ;
- documenter les étapes d'utilisation pour les employés ;
- vérifier que les nouvelles fonctionnalités ne perturbent pas les modules existants.

## 10. Conclusion

Ce stage chez 2NGE s'inscrit dans un projet concret d'amélioration d'un mini ERP interne. Mon rôle n'est pas de présenter le SaaS comme un projet entièrement réalisé par moi, mais de montrer ma contribution à travers des tâches spécifiques confiées par l'entreprise.

Les missions principales concernent le design de l'application, le suivi du temps des tâches, l'affichage des dépassements, les notifications de fin de projet, la liaison avec les courriels et la génération de factures PDF personnalisables.

Ces travaux permettent d'améliorer progressivement l'outil utilisé par l'entreprise, en le rendant plus clair, plus pratique et mieux adapté aux besoins quotidiens des employés.
