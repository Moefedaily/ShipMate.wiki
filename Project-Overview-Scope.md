Cette section présente le contexte global du projet ShipMate, ses objectifs, son périmètre fonctionnel ainsi que les contraintes et hypothèses associées.
Elle définit le cadre dans lequel l’application opère et sert de base aux spécifications fonctionnelles et techniques détaillées dans les sections suivantes.

---

## 1. Contexte du projet

ShipMate est une plateforme de crowd-shipping conçue pour faciliter l’envoi de colis entre particuliers en s’appuyant sur des trajets déjà existants.
Le projet répond à une problématique de sous-utilisation des capacités de transport individuelles et à la nécessité de proposer des solutions de livraison plus flexibles.

L’enjeu principal ne se limite pas au transport, mais concerne également :

* la structuration des échanges entre utilisateurs,
* la gestion des responsabilités,
* la traçabilité des opérations,
* et la sécurisation des interactions et des paiements.

---

## 2. Objectifs du projet

L’objectif principal de ShipMate est de fournir une plateforme permettant de gérer l’ensemble du cycle de vie d’une expédition, depuis sa création jusqu’à sa livraison finale.

Les objectifs fonctionnels incluent notamment :

* permettre aux expéditeurs de créer et suivre des expéditions,
* permettre aux conducteurs de rechercher et accepter des livraisons,
* structurer les interactions via des rôles clairement définis,
* assurer un suivi précis des statuts de livraison,
* intégrer une communication directe entre utilisateurs,
* centraliser la supervision via des outils d’administration.

---

## 3. Cas d’usage couverts

Le périmètre fonctionnel du projet couvre les scénarios principaux suivants :

* Création d’un compte utilisateur
* Création et publication d’une expédition
* Recherche d’expéditions par un conducteur
* Acceptation d’une expédition (booking)
* Suivi de la livraison via des statuts
* Échanges via messagerie intégrée
* Validation de la livraison
* Supervision administrative

###### Ces scénarios constituent la base des parcours utilisateurs décrits dans les sections fonctionnelles.

---

## 4. Périmètre fonctionnel (In Scope)

Les fonctionnalités prises en charge par ShipMate incluent :

* Authentification et gestion des utilisateurs
* Gestion des rôles (expéditeur, conducteur, administrateur)
* Création, modification et consultation des expéditions
* Recherche et filtrage des expéditions disponibles
* Système de réservation et d’affectation
* Gestion des statuts de livraison
* Messagerie et notifications
* Gestion des paiements et commissions
* Outils d’administration et de supervision

---

## 5. Hors périmètre (Out of Scope)

Les éléments suivants ne sont pas inclus dans le périmètre fonctionnel actuel :

* Suivi GPS en temps réel des conducteurs
* Gestion contractuelle d’assurances
* Optimisation automatique des itinéraires
* Intégration avec des transporteurs tiers
* Applications mobiles natives

###### Ces fonctionnalités pourront faire l’objet d’évolutions ultérieures.

---

## 6. Rôles et responsabilités

L’application repose sur trois rôles distincts :

* **Expéditeur** : crée des expéditions, suit les livraisons, communique avec les conducteurs
* **Conducteur** : consulte, accepte et réalise les livraisons
* **Administrateur** : supervise les utilisateurs, les expéditions et l’activité globale

###### Chaque rôle dispose de permissions spécifiques afin de garantir la cohérence et la sécurité des opérations.

---

## 7. Contraintes opérationnelles

Le projet est soumis aux contraintes suivantes :

* Application web accessible via navigateur
* Architecture orientée services
* Stockage relationnel des données
* Dépendance à des services externes (paiement, géolocalisation)
* Interactions asynchrones entre utilisateurs

###### Ces contraintes influencent directement les choix techniques et architecturaux.

---

## 8. Hypothèses de fonctionnement

Le fonctionnement de ShipMate repose sur les hypothèses suivantes :

* Les conducteurs effectuent les livraisons lors de trajets déjà planifiés
* Les utilisateurs disposent d’un accès réseau stable
* Les litiges sont traités via une supervision administrative
* Les interactions reposent sur une utilisation responsable de la plateforme

---

## 9. Diagramme de flux fonctionnel global

Ce diagramme illustre le cycle de vie complet d’une expédition au sein de la plateforme.

**Éléments représentés :**

* Création d’une expédition
* Publication et disponibilité
* Recherche et acceptation par un conducteur
* Livraison
* Validation finale

<img width="593" height="395" alt="Diagramme de flux" src="https://github.com/user-attachments/assets/b6bbd62b-fa23-4bd5-9a4b-8fcdd377b5eb" />


###### Ce flux fonctionnel décrit le cycle nominal d’une expédition et ne représente pas les cas d’annulation volontaire avant acceptation par un conducteur

---

## 10. Diagramme d’interactions utilisateurs

Ce diagramme présente les interactions de haut niveau entre les différents rôles et le système.

**Rôles concernés :**

* Expéditeur
* Conducteur
* Administrateur
* Système ShipMate

<img width="593" height="395" alt="Diagramme d’interactions utilisateurs" src="https://github.com/user-attachments/assets/4a8e677e-5acf-4b52-880f-5a93d27a4f64" />


---

## 11. Parcours utilisateurs – Captures d’écran

Les captures d’écran suivantes illustrent les principaux parcours fonctionnels de l’application.

 **Parcours Expéditeur**

- Figure 1 – Création d’une expédition (capture d’écran à insérer)
- Figure 2 – Suivi du statut de livraison (capture d’écran à insérer)


 **Parcours Conducteur**

- Figure 3 – Consultation des expéditions disponibles (capture d’écran à insérer)
- Figure 4 – Acceptation d’une expédition (capture d’écran à insérer)
- Figure 5 – Mise à jour du statut de livraison (capture d’écran à insérer)


 **Parcours Administrateur**

- Figure 6 – Tableau de bord de supervision (capture d’écran à insérer)

---

## 12. Synthèse

Cette section définit le cadre global du projet ShipMate en décrivant son contexte, ses objectifs et son périmètre fonctionnel.
Elle constitue une référence pour l’ensemble des sections suivantes, qui détaillent les aspects fonctionnels, techniques et organisationnels de l’application.

---
