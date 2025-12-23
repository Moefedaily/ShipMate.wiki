Cette section décrit les différents types d’utilisateurs de la plateforme ShipMate, leurs responsabilités respectives ainsi que les interactions autorisées avec le système.
Elle permet de clarifier les droits, les limites et les rôles fonctionnels de chaque acteur intervenant dans le cycle de vie d’une expédition.

---

## 1. Vue d’ensemble des rôles

ShipMate repose sur une gestion des accès basée sur des rôles distincts.
Chaque rôle correspond à un ensemble précis de responsabilités et d’actions autorisées au sein de la plateforme.

Les rôles principaux sont :

* **Utilisateur** (rôle générique)
* **Expéditeur**
* **Conducteur**
* **Administrateur**

Le rôle *Utilisateur* représente un compte authentifié sur la plateforme.
Selon le contexte d’utilisation, un utilisateur peut agir en tant qu’expéditeur ou conducteur.

---

## 2. Utilisateur (rôle générique)

### Description

Un **Utilisateur** est toute personne disposant d’un compte actif sur la plateforme ShipMate.
Ce rôle constitue la base commune à tous les profils fonctionnels.

### Capacités générales

Un utilisateur peut :

* créer et gérer son compte
* s’authentifier sur la plateforme
* accéder à l’interface utilisateur
* interagir avec les fonctionnalités selon son rôle actif

Le rôle *Utilisateur* ne définit pas une fonction métier spécifique, mais sert de socle aux rôles spécialisés.

---

## 3. Expéditeur

### Description

L’**Expéditeur** est un utilisateur qui souhaite envoyer un colis via la plateforme.
Il est à l’origine de la création des expéditions et en définit les caractéristiques.

### Responsabilités

L’expéditeur est responsable de :

* la création d’une expédition
* la définition des informations de livraison (lieux, dimensions, contraintes)
* la publication de l’annonce
* le suivi de l’état de livraison
* la validation finale de la livraison
* le signalement d’un problème le cas échéant

### Actions autorisées

* Créer une expédition
* Modifier une expédition avant acceptation
* Publier ou retirer une annonce
* Consulter l’état d’avancement d’une livraison
* Valider la livraison
* Signaler un incident
* Communiquer avec le conducteur via la messagerie

---

## 4. Conducteur

### Description

Le **Conducteur** est un utilisateur proposant de transporter une ou plusieurs expéditions lors de ses trajets.
Il intervient après la publication d’une annonce.

### Responsabilités

Le conducteur est responsable de :

* la recherche d’expéditions disponibles
* l’acceptation d’une expédition
* l’exécution de la livraison
* la mise à jour de l’état de livraison
* la communication avec l’expéditeur

### Actions autorisées

* Rechercher des expéditions
* Consulter les détails d’une annonce
* Accepter une expédition
* Mettre à jour le statut de livraison
* Signaler un problème en cours de livraison
* Échanger via la messagerie intégrée

---

## 5. Administrateur

### Description

L’**Administrateur** est un rôle de supervision.
Il n’intervient pas dans le déroulement normal des livraisons, mais agit en cas d’exception ou pour assurer le bon fonctionnement de la plateforme.

### Responsabilités

L’administrateur est responsable de :

* la gestion des utilisateurs
* la modération des expéditions
* le traitement des litiges
* la supervision globale de l’activité
* la gestion des situations exceptionnelles

### Actions autorisées

* Consulter et gérer les comptes utilisateurs
* Suspendre ou restreindre des comptes
* Intervenir sur des expéditions signalées
* Traiter les litiges
* Accéder aux outils de supervision

---

## 6. Séparation des responsabilités

La séparation claire des rôles permet de garantir :

* la cohérence fonctionnelle du système
* la sécurité des opérations
* la traçabilité des actions
* une meilleure gestion des litiges

Chaque action est contrôlée par le système en fonction du rôle actif de l’utilisateur.

---

## 7. Diagramme des interactions utilisateurs

Le diagramme suivant illustre les interactions de haut niveau entre les différents rôles et la plateforme ShipMate.


<img width="580" height="350" alt="ChatGPT Image 23 déc  2025, 19_37_28" src="https://github.com/user-attachments/assets/a23228e1-47a0-449a-b458-b307e115d386" />


Ce diagramme complète le flux fonctionnel global en montrant **qui interagit avec le système**, sans détailler les états internes des expéditions.

---

## 8. Synthèse

Cette section définit clairement les rôles et responsabilités au sein de ShipMate.
Elle constitue une base essentielle pour :

* [Les spécifications fonctionnelles](functional-specifications)
* [La gestion des droits et permissions](la-gestion-des-droits-et-permissions)
* [La conception des interfaces](interface-design)
* [La sécurité de l’application](application-security)
