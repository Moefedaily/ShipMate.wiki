Le développement de **ShipMate** s'organise autour d'une feuille de route structurée divisée en phases claires. Cette feuille de route définit la progression logique du projet, depuis la mise en place technique initiale jusqu'à l'implémentation des fonctionnalités avancées et la validation finale.

L'objectif de cette approche par phases est de garantir un développement incrémental, une validation continue des fonctionnalités et une séparation claire entre les fonctionnalités principales et les composants avancés ou optionnels.

---

## Principes de la feuille de route

La feuille de route repose sur les principes suivants :

* Implémentation progressive des fonctionnalités, des composants fondamentaux aux fonctionnalités avancées
* Priorisation claire des fonctionnalités critiques nécessaires au flux de travail principal
* Alignement entre les spécifications fonctionnelles, l'implémentation technique et la documentation
* Validation continue à la fin de chaque phase

Chaque phase correspond à un **jalon** (milestone) dans GitHub et regroupe un ensemble cohérent d'issues représentant un objectif fonctionnel.

---

## Phase 1 – Fondation et configuration du projet

La première phase se concentre sur l'établissement d'une base technique et organisationnelle solide pour le projet. Cette phase comprend l'initialisation du dépôt, la configuration de l'environnement de développement et la mise en place de la structure principale du projet.

Durant cette phase, l'objectif n'est pas d'implémenter la logique métier, mais de s'assurer que le projet est prêt à évoluer de manière propre et maintenable. La documentation est également initiée dès le départ via le Wiki GitHub, permettant aux spécifications d'évoluer parallèlement au code source.

>*Une illustration des jalons initiaux et des issues fondamentales pourra être ajoutée pour visualiser cette phase.*

---

## Phase 2 – Authentification et gestion des utilisateurs

Cette phase introduit les mécanismes d'authentification et les fonctionnalités de gestion des utilisateurs. Elle comprend l'inscription des utilisateurs, la connexion, la gestion des rôles et l'implémentation du contrôle d'accès sécurisé.

Une attention particulière est accordée aux principes de sécurité, tels que l'authentification sans état (stateless), l'accès basé sur les tokens et la gestion des tokens de rafraîchissement. À la fin de cette phase, l'application est capable d'identifier les utilisateurs, de gérer les rôles et de protéger les ressources restreintes.

Cette phase représente un jalon critique, car elle conditionne la sécurité et l'intégrité de toutes les fonctionnalités suivantes.

---

## Phase 3 – Fonctionnalités métier principales

La troisième phase se concentre sur les fonctionnalités principales de la plateforme. Cela inclut la création et la gestion des expéditions, le processus de réservation et l'association entre expéditeurs et chauffeurs.

À ce stade, les flux de travail métier principaux sont implémentés et validés. L'objectif est de s'assurer que le processus de livraison de bout en bout est fonctionnel, cohérent et aligné avec les spécifications fonctionnelles définies précédemment.

Cette phase établit la colonne vertébrale de l'application.

---

## Phase 4 – Communication et fonctionnalités temps réel

Cette phase introduit les fonctionnalités liées à la communication, telles que la messagerie et les notifications. Ces composants sont conçus pour améliorer l'interaction utilisateur et fournir des retours en temps réel sur les événements importants, tels que les mises à jour de réservation ou les changements de statut de livraison.

L'intégration de mécanismes temps réel améliore l'expérience utilisateur tout en respectant les règles de sécurité et de contrôle d'accès définies dans les phases précédentes.

---

## Phase 5 – Paiements et fonctionnalités avancées

La cinquième phase couvre les fonctionnalités liées aux paiements et les fonctionnalités complémentaires. Elle inclut l'intégration d'un fournisseur de paiement en mode test, la gestion des états de transaction et le calcul des commissions de la plateforme.

Des fonctionnalités supplémentaires, telles que les avis, les réclamations d'assurance et les outils administratifs, sont également introduites progressivement durant cette phase.

---

## Phase 6 – Tests, validation et stabilisation

Cette phase est dédiée aux tests, à l'assurance qualité et à la stabilisation globale de l'application. Des tests fonctionnels, la validation des règles métier et la vérification des mécanismes de sécurité sont effectués pour s'assurer que le système se comporte comme prévu.

L'objectif est d'identifier et de corriger les problèmes, d'améliorer la robustesse et de préparer le projet pour l'évaluation finale.

---

## Phase 7 – Finalisation et documentation

La phase finale se concentre sur la finalisation de la documentation et la préparation du projet pour la présentation et l'évaluation. Le Wiki GitHub est finalisé, des diagrammes et illustrations sont ajoutés, et la cohérence globale entre le code source et la documentation est vérifiée.

Cette phase garantit que le projet n'est pas seulement fonctionnel, mais aussi bien documenté, compréhensible et présenté de manière professionnelle.

---

## Relation avec les jalons et issues GitHub

Chaque phase de la feuille de route se reflète directement dans GitHub via les jalons (milestones) et les issues associées. Cette organisation assure la traçabilité entre la planification, l'implémentation et la validation.

Les issues sont regroupées par phase, permettant une visibilité claire sur l'avancement et facilitant le suivi des tâches complétées et en attente tout au long du cycle de vie du projet.

>*Vue d'ensemble des jalons GitHub représentant la feuille de route du projet et les phases de développement.*