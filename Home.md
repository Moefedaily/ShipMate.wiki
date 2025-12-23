# ShipMate – Home

Helllloos sur la **documentation officielle du projet ShipMate**.

ShipMate est une plateforme de **crowd-shipping** permettant de mettre en relation des expéditeurs souhaitant envoyer des colis avec des conducteurs effectuant déjà des trajets compatibles.
Le projet vise à exploiter des déplacements existants afin de proposer une solution de livraison flexible, efficace et structurée.

Cette documentation constitue la **référence centrale** du projet et décrit sa conception fonctionnelle, technique et organisationnelle.

---

## Project Purpose

Concevoir et développer une plateforme web permettant la gestion complète de livraisons de colis entre particuliers, depuis la création d’une expédition jusqu’à la livraison finale, en intégrant la communication, le suivi et les paiements.

ShipMate répond notamment aux enjeux suivants :

* Optimisation des trajets existants
* Réduction des coûts de livraison
* Structuration claire des rôles et responsabilités
* Sécurisation des échanges et des transactions
* Traçabilité des opérations

---

## Project Overview

| Element            | Description                  |
| ------------------ | ---------------------------- |
| Project name       | ShipMate                     |
| Project type       | Crowd-shipping web platform  |
| Status             | In active development        |
| Architecture       | Full-stack web application   |
| Primary goal       | Peer-to-peer parcel delivery |
| Documentation type | Internal project wiki        |

---

## User Roles

La plateforme repose sur trois rôles principaux :

| Role          | Description                                                 |
| ------------- | ----------------------------------------------------------- |
| Sender        | Crée des expéditions et suit les livraisons                 |
| Driver        | Accepte et réalise les livraisons lors de trajets existants |
| Administrator | Supervise les utilisateurs, expéditions et opérations       |

Les permissions et responsabilités associées à chaque rôle sont détaillées dans les sections dédiées.

---

## Core Functional Areas

Le projet est structuré autour des fonctionnalités principales suivantes :

* Gestion des utilisateurs et des rôles
* Création et gestion des expéditions
* Recherche et matching des livraisons
* Système de réservation (booking)
* Suivi des statuts de livraison
* Messagerie et notifications en temps réel
* Paiements et gestion des commissions
* Supervision et administration

Ces fonctionnalités sont développées progressivement selon une roadmap définie.

---

## Technical Orientation

ShipMate repose sur une architecture moderne et modulaire intégrant :

* Une API backend dédiée à la logique métier
* Une application frontend orientée expérience utilisateur
* Une base de données relationnelle
* Des mécanismes temps réel pour la communication
* Des services externes pour le paiement et la géolocalisation
* Des outils d’automatisation et de déploiement

Les choix techniques et l’architecture détaillée sont documentés dans les sections correspondantes.

---

## Purpose of This Wiki

Cette documentation a pour objectifs de :

* Décrire la conception fonctionnelle du projet
* Documenter les choix techniques et architecturaux
* Servir de référence pour le développement
* Centraliser les informations liées à l’organisation du projet

Elle décrit la conception prévue de l’application.
Des schémas, captures d’écran et détails d’implémentation seront ajoutés ou mis à jour au fil de l’avancement.

---

## Documentation Navigation

### Functional documentation

* [Project Overview & Scope](Project-Overview-Scope)
* [Users & Roles](Users-Roles)
* [Functional Specifications](Functional-Specifications)
* [UX / UI & User Journeys](UX-UI)

### Technical documentation

* [Technical Stack & Choices](Technical-Stack)
* [Application Architecture](Architecture)
* [Data Modeling](Data-Model)
* [Security & Access Management](Security)

### Project organization

* [Development Organization](Development-Organization)
* [Roadmap & Phases](Roadmap-Phases)
* [Testing & Quality Assurance](Testing)
* [Deployment & DevOps](Deployment)

---

## Document Status

Cette documentation est un document vivant.
Elle évolue avec le projet tout en conservant une structure stable et cohérente.

---

## Repository

GitHub repository:
[https://github.com/Moefedaily/ShipMate](https://github.com/Moefedaily/ShipMate)

---
