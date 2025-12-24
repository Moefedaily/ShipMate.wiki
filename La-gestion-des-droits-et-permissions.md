Cette section décrit la manière dont les droits et permissions sont définis et appliqués au sein de la plateforme ShipMate. Elle explique comment le système contrôle l’accès aux fonctionnalités, garantit la cohérence des actions et empêche les comportements non autorisés, tout en s’adaptant aux différents rôles utilisateurs.

La gestion des droits constitue un élément central de la conception de l’application, car elle conditionne à la fois la sécurité du système, la fiabilité des processus métier et la confiance entre les utilisateurs.

---

## Principes généraux de gestion des accès

L’accès aux fonctionnalités de ShipMate repose sur une combinaison de plusieurs critères. Le premier critère est le rôle fonctionnel de l’utilisateur, qui détermine le type d’actions qu’il est autorisé à effectuer. Le second critère est le contexte dans lequel l’action est réalisée, notamment l’état de l’expédition concernée. Enfin, certaines actions dépendent de la relation entre l’utilisateur et les données manipulées, par exemple le fait d’être l’expéditeur ou le conducteur associé à une expédition donnée.

Ces principes permettent au système de contrôler finement les autorisations et d’éviter toute action incohérente ou non légitime.

> *Un diagramme synthétique des rôles et des permissions pourra être intégré ultérieurement afin de faciliter la visualisation des règles d’accès décrites dans cette section.*

---

## Droits liés au rôle d’Expéditeur

Le rôle d’expéditeur confère à l’utilisateur la responsabilité de créer et de gérer des expéditions. À ce titre, l’expéditeur est autorisé à créer une expédition, à la modifier tant qu’elle n’a pas été acceptée, puis à la publier afin de la rendre visible aux conducteurs.

Une fois l’expédition acceptée par un conducteur, les droits de modification de l’expéditeur sont volontairement restreints. Cette limitation permet de préserver la cohérence des informations transmises au conducteur et d’éviter toute modification susceptible d’impacter le déroulement de la livraison.

L’expéditeur conserve néanmoins des droits essentiels, tels que le suivi de l’état de la livraison, la communication avec le conducteur via la messagerie intégrée et la validation finale de la réception du colis. En cas de problème, il est également habilité à signaler un incident, déclenchant ainsi une procédure de gestion spécifique.

---

## Droits liés au rôle de Conducteur

Le conducteur dispose de droits orientés vers l’exécution de la livraison. Il peut consulter les expéditions disponibles, accéder aux détails des annonces publiées et accepter une expédition lorsqu’il souhaite en assurer le transport.

L’acceptation d’une expédition constitue un engagement fort. À partir de ce moment, le conducteur devient alors le seul utilisateur autorisé à intervenir sur les actions liées à la livraison concernée. Il peut mettre à jour les statuts de livraison afin de refléter l’avancement réel du transport et informer l’expéditeur de toute évolution significative.

Le conducteur n’est en revanche pas autorisé à modifier les informations initiales de l’expédition ni à intervenir sur les aspects financiers ou administratifs. Comme l’expéditeur, il dispose de la possibilité de signaler un problème si une difficulté survient au cours de la livraison.

---

## Droits liés au rôle d’Administrateur

Le rôle d’administrateur est conçu comme un rôle de supervision et de régulation. L’administrateur n’intervient pas dans le déroulement normal des expéditions, mais dispose de droits étendus lui permettant d’assurer le bon fonctionnement global de la plateforme.

Il peut accéder aux comptes utilisateurs afin de gérer leur statut, intervenir sur des expéditions signalées et traiter les litiges opposant expéditeurs et conducteurs. Ces droits sont strictement encadrés et réservés aux situations nécessitant une intervention humaine afin de préserver l’équité et la sécurité du service.

---

## Permissions dépendantes de l’état des expéditions

Au-delà du rôle utilisateur, les permissions dépendent fortement de l’état de l’expédition. Une même action peut être autorisée ou interdite selon que l’expédition est en cours de création, publiée, acceptée, en cours de livraison ou validée.

Par exemple, une expédition publiée peut être modifiée par l’expéditeur tant qu’elle n’a pas été acceptée. En revanche, dès qu’un conducteur l’accepte, certaines actions deviennent impossibles afin d’éviter toute incohérence. De la même manière, le paiement ne peut être déclenché que lorsque la livraison a été validée et qu’aucun litige n’est en cours.

Cette gestion contextuelle des permissions garantit la fluidité du processus tout en renforçant la sécurité fonctionnelle du système.

---

## Contrôle des actions et prévention des abus

Chaque action sensible effectuée sur la plateforme est contrôlée par le système avant d’être exécutée. Le système vérifie systématiquement que l’utilisateur dispose des droits nécessaires et que l’action est cohérente avec l’état courant des données concernées.

Ce contrôle permet de prévenir les abus, tels que la modification d’une expédition par un utilisateur non autorisé ou l’exécution d’actions incompatibles avec le cycle de vie défini. Les actions critiques peuvent être journalisées afin d’assurer une traçabilité complète et de faciliter l’analyse en cas de problème.

---

## Articulation avec la sécurité et les interfaces

La gestion des droits et permissions est étroitement liée aux mécanismes de sécurité de l’application ainsi qu’à la conception des interfaces utilisateur. Les interfaces sont conçues de manière à ne présenter à l’utilisateur que les actions qu’il est réellement autorisé à effectuer, réduisant ainsi les risques d’erreur ou de tentative d’accès non légitime.

Les aspects techniques liés à l’authentification, à la gestion des sessions et au contrôle d’accès sont détaillés dans la section dédiée à la sécurité de l’application.

---

## Conclusion de la section

La gestion des droits et permissions dans ShipMate repose sur une combinaison de rôles, de règles contextuelles et de contrôles systématiques. Cette approche permet d’assurer la cohérence fonctionnelle de la plateforme, de sécuriser les interactions et de garantir un cadre de confiance pour l’ensemble des utilisateurs.

Cette section constitue une base essentielle pour la compréhension des choix effectués en matière de [La conception des interfaces](La-conception-des-interfaces-utilisateur) et de [sécurité](Security).
