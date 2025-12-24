La modélisation des données de l’application **ShipMate** vise à représenter de manière structurée et cohérente les informations manipulées par la plateforme, tout en garantissant l’intégrité des données, la clarté des relations et l’évolutivité du système. Elle constitue un socle essentiel pour la logique métier, la persistance des informations et la mise en œuvre des mécanismes de sécurité.

Le modèle de données a été conçu en cohérence avec l’architecture applicative retenue et avec les besoins fonctionnels identifiés, notamment la gestion des utilisateurs, des expéditions, des réservations, des paiements et des échanges entre les acteurs.

---

## Principes généraux de modélisation

La modélisation repose sur une approche relationnelle dans laquelle chaque entité correspond à un concept métier clairement identifié. Les relations entre entités traduisent les interactions réelles entre les différents objets du système et permettent d’exprimer les règles de gestion de manière explicite.

Plusieurs principes ont guidé la conception du modèle :

* la séparation claire des responsabilités entre les entités,
* la limitation des redondances de données,
* l’intégration des règles métier dès la conception,
* la capacité à faire évoluer le modèle sans remise en cause globale du système.

Les entités définies dans le modèle sont exclusivement utilisées au sein du backend. Elles ne sont jamais exposées directement au frontend, conformément aux choix architecturaux visant à préserver l’encapsulation du domaine et la sécurité des échanges.

---

## Utilisateurs et profils

L’entité **Utilisateur** constitue le point d’entrée principal du système et représente toute personne inscrite sur la plateforme. Elle centralise les informations nécessaires à l’identification, à l’authentification et à la gestion des rôles.

Le modèle permet de distinguer les responsabilités fonctionnelles des utilisateurs, notamment les rôles d’expéditeur et de conducteur, tout en conservant une base utilisateur unique. Lorsque cela est nécessaire, des entités complémentaires permettent d’associer des informations spécifiques à certains rôles, par exemple pour représenter les caractéristiques propres aux conducteurs.

Cette organisation évite la duplication des données communes et garantit une gestion cohérente des permissions et des accès.

---

## Expéditions et cycle de vie

L’expédition constitue l’entité centrale du modèle métier. Elle représente un colis à transporter ainsi que l’ensemble des informations nécessaires à l’organisation de la livraison, telles que les lieux de départ et d’arrivée, les contraintes logistiques et les informations de valorisation du colis.

Chaque expédition suit un cycle de vie structuré, depuis sa création jusqu’à sa validation finale. Les différents états possibles sont intégrés au modèle afin de refléter l’avancement réel du processus et de conditionner les actions autorisées à chaque étape.

Cette modélisation permet de garantir la cohérence des opérations et d’éviter toute action incompatible avec l’état courant d’une expédition.

---

## Réservations et attribution des livraisons

Le processus de réservation permet d’associer une ou plusieurs expéditions à un conducteur. Cette relation est modélisée par une entité dédiée, représentant l’engagement du conducteur à effectuer la livraison.

La réservation joue un rôle central dans l’organisation du transport : elle permet de regrouper des expéditions, de suivre l’état global de la livraison et de gérer les informations financières associées. En isolant cette responsabilité dans une entité spécifique, le modèle reste lisible et évite de surcharger les entités principales.

---

## Paiements et transactions

Les aspects financiers sont modélisés de manière indépendante afin de séparer clairement la logique métier des mécanismes de paiement. Les transactions représentent les opérations financières associées aux réservations et permettent de suivre l’état des paiements, les montants concernés et les éventuels échecs ou remboursements.

Dans le cadre du projet, les paiements sont simulés via un service externe utilisé en mode test. Le modèle de données reflète cette approche en stockant uniquement les informations nécessaires au suivi des transactions, sans jamais conserver de données bancaires sensibles.

Cette séparation contribue à renforcer la sécurité globale du système et à clarifier les responsabilités de chaque composant.

---

## Messagerie, notifications et interactions

Le modèle intègre des entités dédiées à la gestion des échanges entre utilisateurs, notamment via un système de messagerie lié au contexte des réservations. Chaque message est associé à un expéditeur, un destinataire et un contexte précis, garantissant la pertinence et la traçabilité des communications.

Les notifications sont modélisées séparément afin de permettre l’envoi d’informations système ou fonctionnelles aux utilisateurs, sans interférer avec la logique métier principale. Cette distinction facilite la gestion des alertes, des mises à jour d’état et des événements importants de la plateforme.

---

## Gestion de l’authentification et des refresh tokens

Bien que l’application repose sur une architecture **stateless** basée sur des tokens, la modélisation des données prend en compte la gestion du renouvellement de l’authentification. Les mécanismes de rafraîchissement des accès sont représentés par une entité dédiée aux **refresh tokens**, associée à un utilisateur.

Les refresh tokens permettent de renouveler les droits d’accès sans recourir à une session serveur, tout en offrant la possibilité de révoquer ou de faire expirer un accès de manière contrôlée. Les tokens sont stockés de façon sécurisée, sous une forme non exploitable en clair, et leur cycle de vie est intégré au modèle.

Cette approche assure une cohérence totale entre la modélisation des données, l’architecture applicative et les mécanismes de sécurité décrits dans les sections précédentes.

---

## Intégrité des données et cohérence métier

Le modèle de données intègre des relations et des contraintes logiques permettant de garantir l’intégrité des informations stockées. Les dépendances entre entités assurent la cohérence des processus métier, notamment lors des changements d’état des expéditions, des réservations ou des paiements.

Cette structuration permet de limiter les incohérences fonctionnelles et de faciliter la validation des opérations effectuées par les utilisateurs.

---

## Anticipation des schémas de données (MLD)

> *[MLD](https://dbdiagram.io/d/ShipMate-68ac46461e7a6119677694e7)*

<img width="590" height="380" alt="ShipMate(2)" src="https://github.com/user-attachments/assets/0ea1ce3e-2378-4c0c-bddf-8d1ad77b94c5" />
