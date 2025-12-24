Cette section décrit de manière détaillée le fonctionnement de la plateforme ShipMate d’un point de vue fonctionnel. Elle présente les comportements attendus du système, les règles de gestion appliquées ainsi que les interactions possibles entre les différents rôles utilisateurs, sans entrer dans les considérations techniques d’implémentation.

Les spécifications fonctionnelles constituent un document de référence permettant de comprendre comment la plateforme répond aux besoins métier identifiés et comment les différentes fonctionnalités s’articulent entre elles tout au long du cycle de vie d’une expédition.

---

## Présentation générale du périmètre fonctionnel

ShipMate est une plateforme de crowd-shipping destinée à mettre en relation des expéditeurs souhaitant envoyer un colis et des conducteurs disposés à effectuer une livraison dans le cadre de leurs trajets existants. La plateforme couvre l’ensemble des étapes nécessaires à ce type de service, depuis la création d’une expédition jusqu’à la validation finale de la livraison et le traitement du paiement.

Le périmètre fonctionnel comprend notamment la gestion des utilisateurs, la création et la publication d’expéditions, la recherche et l’acceptation par des conducteurs, le suivi de la livraison, la gestion des incidents, la messagerie entre utilisateurs, les notifications automatiques ainsi que les outils de supervision administrative.

---

## Gestion des utilisateurs et accès à la plateforme

L’accès à la plateforme ShipMate est réservé aux utilisateurs disposant d’un compte actif. Lors de la création d’un compte, l’utilisateur fournit les informations nécessaires à son identification et à son utilisation de la plateforme. Une fois authentifié, l’utilisateur accède à un espace personnel lui permettant d’interagir avec les fonctionnalités proposées en fonction de son rôle actif.

Un même utilisateur peut être amené à agir en tant qu’expéditeur ou en tant que conducteur selon le contexte d’utilisation. Le système adapte alors les fonctionnalités accessibles et les actions autorisées en fonction du rôle exercé à un instant donné. Les règles de gestion liées à l’authentification, aux sessions et à la sécurité des accès sont détaillées dans une section dédiée à la sécurité de l’application.

---

## Création et gestion des expéditions (rôle Expéditeur)

L’expéditeur est à l’origine du processus de livraison. Il dispose de la possibilité de créer une expédition en renseignant l’ensemble des informations nécessaires au transport du colis, telles que les lieux de départ et d’arrivée, les caractéristiques du colis et les éventuelles contraintes spécifiques.

Une expédition nouvellement créée n’est pas immédiatement visible par les autres utilisateurs. Elle reste dans un état préparatoire tant que l’expéditeur ne décide pas de la publier. Cette phase permet à l’expéditeur de vérifier et, si nécessaire, de modifier les informations saisies avant de rendre l’annonce accessible aux conducteurs.

Lorsque l’expédition est publiée, elle devient consultable et recherchable par les conducteurs. Tant qu’aucun conducteur ne l’a acceptée, l’expéditeur conserve la possibilité de modifier certaines informations ou de retirer l’annonce de la plateforme. Une fois l’expédition acceptée, ces possibilités sont restreintes afin de garantir la cohérence du processus.

---

## Recherche et acceptation des expéditions (rôle Conducteur)

Le conducteur accède à une interface lui permettant de consulter les expéditions disponibles. La recherche peut être affinée à l’aide de différents critères afin de faciliter l’identification d’expéditions compatibles avec ses trajets ou ses contraintes personnelles.

La consultation des annonces n’entraîne aucune modification de l’état des expéditions. Elle permet uniquement au conducteur de prendre connaissance des informations fournies par l’expéditeur. Lorsqu’un conducteur décide d’accepter une expédition, celle-ci lui est alors attribuée de manière exclusive.

L’acceptation constitue une étape clé du processus, car elle engage le conducteur à effectuer la livraison. À partir de ce moment, l’expédition n’est plus visible pour les autres conducteurs et le processus de livraison peut débuter.

---

## Livraison et suivi de l’expédition

Après acceptation, l’expédition passe à l’état « en cours de livraison ». Durant cette phase, le conducteur est responsable de l’exécution effective du transport du colis. Il peut mettre à jour l’état de la livraison afin d’informer l’expéditeur de l’avancement du processus.

Chaque changement de statut est enregistré par le système et communiqué aux parties concernées. Ces mises à jour permettent d’assurer la traçabilité de la livraison et d’offrir une visibilité continue sur son déroulement.

---

## Validation finale et gestion des incidents

À l’issue de la livraison, l’expéditeur est invité à valider la réception du colis. Cette validation finale constitue une décision fonctionnelle majeure, car elle marque la conformité de la livraison par rapport aux conditions définies initialement.

Dans le cas où un problème est constaté, l’expéditeur ou le conducteur peut signaler un incident. Le signalement d’un problème entraîne la mise en pause du processus de validation et ouvre une phase de traitement spécifique. L’administrateur de la plateforme peut alors intervenir afin d’analyser la situation et de prendre les décisions nécessaires à la résolution du litige.

---

## Paiement et clôture du processus

Le traitement du paiement intervient uniquement après la validation finale de la livraison et en l’absence de litige actif. Le paiement est géré automatiquement par le système, conformément aux règles définies par la plateforme, notamment en ce qui concerne l’application d’éventuelles commissions.

Le paiement marque la clôture du cycle de vie de l’expédition sur le plan fonctionnel. Les informations relatives à la transaction sont conservées à des fins de traçabilité et de consultation ultérieure par les parties concernées.

---

## Messagerie entre utilisateurs

Afin de faciliter la communication, ShipMate intègre un système de messagerie permettant aux utilisateurs impliqués dans une même expédition d’échanger directement via la plateforme. La messagerie est contextualisée et associée à une expédition donnée, ce qui permet de conserver l’historique des échanges liés à une livraison spécifique.

Les messages sont stockés et horodatés, garantissant une traçabilité complète des communications. Des mécanismes de modération peuvent être mis en place afin de signaler et traiter les contenus inappropriés.

---

## Notifications et alertes

La plateforme informe les utilisateurs des événements importants au moyen de notifications et d’alertes. Ces notifications peuvent concerner, par exemple, l’acceptation d’une expédition, un changement de statut, la réception d’un message ou le signalement d’un incident.

Les notifications jouent un rôle essentiel dans l’expérience utilisateur en assurant une communication réactive et en limitant les risques d’oubli ou d’incompréhension au cours du processus.

---

## Administration et supervision

Le rôle d’administrateur permet d’assurer le bon fonctionnement global de la plateforme. L’administrateur dispose d’outils lui permettant de gérer les utilisateurs, de modérer les expéditions, de traiter les litiges et de superviser l’activité générale.

L’intervention administrative est principalement limitée aux situations exceptionnelles, afin de ne pas perturber le déroulement normal des livraisons tout en garantissant un cadre sécurisé et contrôlé.

---

## Diagramme des interactions utilisateurs

Le diagramme suivant illustre les interactions de haut niveau entre les différents rôles et la plateforme ShipMate.


<img width="580" height="350" alt="ChatGPT Image 23 déc  2025, 19_37_28" src="https://github.com/user-attachments/assets/a23228e1-47a0-449a-b458-b307e115d386" />


Ce diagramme complète le flux fonctionnel global en montrant **qui interagit avec le système**, sans détailler les états internes des expéditions.

---

## Conclusion de la section

Les spécifications fonctionnelles décrivent l’ensemble des comportements attendus de la plateforme ShipMate et les règles qui encadrent les interactions entre utilisateurs. Elles constituent une base essentielle pour les sections suivantes, notamment celles dédiées à la gestion des droits et permissions, à la conception des interfaces et à la sécurité de l’application.
