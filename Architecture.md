L’architecture de l’application **ShipMate** repose sur une organisation claire et structurée, visant à garantir la lisibilité du code, la séparation des responsabilités et la maintenabilité du système. Les choix architecturaux ont été réalisés afin de construire une application cohérente, évolutive et conforme aux bonnes pratiques de développement d’applications web modernes.

L’architecture globale s’appuie sur une séparation nette entre le frontend et le backend, chacun étant structuré selon des principes adaptés à son rôle et à ses contraintes propres.

---

## Vue d’ensemble de l’architecture

ShipMate est conçue comme une application web full-stack reposant sur une communication entre une interface utilisateur et une API backend dédiée à la logique métier. Le frontend est responsable de la présentation des données et de l’interaction avec l’utilisateur, tandis que le backend centralise le traitement des règles métier, la gestion des données et la sécurisation des échanges.

Cette séparation permet de limiter les dépendances entre les différentes parties du système et de faire évoluer chaque couche de manière indépendante, dans le respect des responsabilités qui lui sont attribuées.

*Un schéma d’architecture globale pourra être intégré ultérieurement afin d’illustrer l’organisation des principales couches applicatives et les flux d’échange entre le frontend et le backend.*

---

## Architecture du backend

Le backend est organisé selon une architecture en couches, dans laquelle chaque niveau remplit un rôle précis et clairement défini. Cette structuration vise à éviter les dépendances directes entre les couches qui ne devraient pas interagir entre elles.

La couche de présentation est chargée de recevoir les requêtes provenant du frontend et de retourner des réponses adaptées. Elle ne contient aucune logique métier et ne communique jamais directement avec la couche de persistance.

La logique métier est centralisée dans une couche de services. Cette couche constitue le cœur fonctionnel de l’application et encapsule l’ensemble des règles métier. Les services sont définis à travers des interfaces jouant le rôle de contrats fonctionnels, tandis que leurs implémentations sont isolées afin de faciliter l’évolution du système et de limiter les couplages.

La couche de persistance est responsable de l’accès aux données et de leur stockage. Elle est strictement dédiée aux interactions avec la base de données et n’est jamais exposée directement aux couches supérieures. Cette organisation garantit une séparation claire entre la logique métier et la gestion des données.

---

## Gestion des flux de données et encapsulation

Afin de préserver l’intégrité du domaine et de limiter les dépendances, les échanges de données entre les différentes couches reposent sur des objets dédiés aux entrées et aux sorties, communément appelés DTO (Data Transfer Objects). Les données reçues depuis le frontend sont traitées sous une forme adaptée à la couche de présentation, puis transformées pour être exploitées par la logique métier.

Les entités représentant le modèle de données interne ne sont jamais exposées directement vers l’extérieur. Elles restent confinées aux couches métier et de persistance. Les transformations entre DTO et entités sont assurées par des mécanismes de mapping dédiés, garantissant une séparation claire entre les représentations internes et les données échangées avec le frontend.

Cette approche permet de renforcer la sécurité, de limiter les effets de bord et de faciliter les évolutions futures du modèle de données sans impacter les interfaces publiques de l’application.

---

## Architecture du frontend

Le frontend est organisé de manière modulaire afin de refléter les différents domaines fonctionnels de l’application. Cette organisation favorise la lisibilité du projet et permet d’isoler les responsabilités liées à chaque fonctionnalité.

Une couche centrale regroupe les éléments transversaux à l’ensemble de l’application, tels que les mécanismes de sécurité, les contrôles d’accès, la gestion des échanges avec le backend et les services partagés. Cette couche est conçue pour être réutilisée par l’ensemble des fonctionnalités sans duplication.

Les fonctionnalités métiers sont regroupées par domaine, chacune disposant de ses propres composants et de sa logique associée. Cette approche facilite la maintenance et permet de faire évoluer une fonctionnalité sans impacter les autres parties de l’application.

Les éléments graphiques réutilisables et les composants communs sont centralisés dans une couche partagée, afin d’assurer une cohérence visuelle et fonctionnelle sur l’ensemble de l’interface utilisateur.

---

## Communication entre le frontend et le backend

Les échanges entre le frontend et le backend reposent sur une communication structurée, dans laquelle chaque requête et chaque réponse respecte un format clairement défini. Le frontend ne manipule jamais directement les données internes du backend, mais uniquement les informations qui lui sont explicitement exposées.

Cette communication encadrée permet de renforcer la sécurité du système, de garantir la cohérence des données échangées et de faciliter l’évolution indépendante des deux parties de l’application.