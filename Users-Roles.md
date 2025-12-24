Cette section présente les différents rôles utilisateurs de la plateforme ShipMate, leurs responsabilités respectives ainsi que leur positionnement fonctionnel au sein du système. Elle permet de comprendre comment les utilisateurs interagissent avec la plateforme et comment leurs actions s’inscrivent dans le fonctionnement global du service.

La définition claire des rôles constitue un élément central de la conception de ShipMate, car elle conditionne la gestion des droits, la sécurité des actions et la cohérence du cycle de vie des expéditions.

---

## Présentation générale des rôles

ShipMate repose sur un modèle d’utilisateurs authentifiés auxquels sont associés des rôles fonctionnels distincts. Chaque rôle correspond à un ensemble précis de responsabilités et d’actions autorisées. Un même utilisateur peut être amené à exercer différents rôles selon le contexte, notamment en agissant tantôt comme expéditeur, tantôt comme conducteur.

Au-delà des rôles opérationnels, la plateforme intègre également un rôle administratif chargé de la supervision et de la gestion des situations exceptionnelles.

---

## L’utilisateur comme entité centrale

Tout accès à la plateforme ShipMate nécessite la création d’un compte utilisateur. L’utilisateur représente l’entité centrale du système, à partir de laquelle s’articulent les différents rôles fonctionnels. Une fois authentifié, l’utilisateur accède à l’interface de la plateforme et interagit avec les fonctionnalités disponibles selon son rôle actif.

Le rôle d’utilisateur ne correspond pas à une fonction métier spécifique, mais constitue une base commune permettant d’assurer l’authentification, la gestion des sessions et la traçabilité des actions effectuées sur la plateforme.

---

## Le rôle d’Expéditeur

L’expéditeur est l’utilisateur à l’origine d’une expédition. Il utilise la plateforme afin de publier une annonce correspondant à un besoin de livraison et d’en assurer le suivi jusqu’à sa finalisation.

Dans ce rôle, l’utilisateur est responsable de la création de l’expédition et de la fourniture des informations nécessaires à son bon déroulement. Il définit les caractéristiques du colis, les lieux de collecte et de livraison, ainsi que les éventuelles contraintes associées. Une fois l’expédition publiée, l’expéditeur peut suivre son avancement à travers les différents statuts communiqués par le système.

À l’issue de la livraison, l’expéditeur joue un rôle déterminant en validant la réception du colis. Cette validation marque la conformité de la livraison et permet la poursuite du processus vers le traitement du paiement. En cas de problème, l’expéditeur dispose également de la possibilité de signaler un incident, déclenchant alors une procédure de traitement spécifique.

---

## Le rôle de Conducteur

Le conducteur est l’utilisateur qui accepte de réaliser une livraison dans le cadre de ses déplacements. Il intervient après la publication d’une expédition par un expéditeur et agit principalement dans la phase opérationnelle du processus.

Dans ce rôle, l’utilisateur consulte les expéditions disponibles sur la plateforme et sélectionne celles qu’il souhaite prendre en charge. L’acceptation d’une expédition engage le conducteur à effectuer la livraison conformément aux informations fournies. Une fois l’expédition acceptée, le conducteur est responsable de son exécution et de la mise à jour de l’état de livraison.

Tout au long du transport, le conducteur peut communiquer avec l’expéditeur via la messagerie intégrée et signaler tout problème susceptible d’affecter la livraison. Son rôle est essentiel pour assurer la bonne exécution du service et la fiabilité de la plateforme.

---

## Le rôle d’Administrateur

L’administrateur occupe une position particulière au sein de ShipMate. Contrairement aux rôles d’expéditeur et de conducteur, il n’intervient pas dans le déroulement normal des livraisons. Son rôle est principalement axé sur la supervision, la modération et la gestion des situations exceptionnelles.

L’administrateur dispose d’outils lui permettant de gérer les comptes utilisateurs, de modérer les expéditions et de traiter les litiges signalés. Il peut intervenir lorsqu’un problème est déclaré afin d’analyser la situation et de prendre les décisions nécessaires à la résolution du conflit.

Ce rôle garantit le respect des règles de la plateforme et contribue à instaurer un climat de confiance entre les utilisateurs.

---

## Interaction entre les rôles et la plateforme

Les interactions entre les différents rôles sont toujours médiées par la plateforme ShipMate. Les utilisateurs ne communiquent jamais directement entre eux en dehors des mécanismes prévus par le système, tels que la messagerie intégrée ou les notifications automatiques.

Cette approche permet de centraliser les échanges, d’assurer la traçabilité des actions et de renforcer la sécurité globale de l’application. Le diagramme d’interactions utilisateurs illustre ces échanges de haut niveau et complète la compréhension des rôles décrits dans cette section.

---

## Importance de la séparation des rôles

La séparation claire des rôles au sein de ShipMate permet de garantir la cohérence fonctionnelle du système. Elle facilite la mise en place de règles de gestion précises, limite les risques d’actions non autorisées et simplifie le traitement des incidents.

Cette organisation constitue également une base solide pour la définition des droits et permissions, la conception des interfaces adaptées à chaque rôle et la mise en œuvre des mécanismes de sécurité.

---

##  Diagramme des interactions utilisateurs

Le diagramme suivant illustre les interactions de haut niveau entre les différents rôles et la plateforme ShipMate.


<img width="580" height="350" alt="ChatGPT Image 23 déc  2025, 19_37_28" src="https://github.com/user-attachments/assets/a23228e1-47a0-449a-b458-b307e115d386" />


Ce diagramme complète le flux fonctionnel global en montrant **qui interagit avec le système**, sans détailler les états internes des expéditions.

---

## Conclusion de la section

La définition des rôles utilisateurs dans ShipMate permet de structurer les interactions et de clarifier les responsabilités de chacun. Cette section fournit une vision globale du positionnement des acteurs au sein de la plateforme.
Elle constitue une base essentielle pour :

* [Les spécifications fonctionnelles](functional-specifications)
* [La gestion des droits et permissions](La-gestion-des-droits-et-permissions)
* [La conception des interfaces](La-conception-des-interfaces-utilisateur)
* [La sécurité de l’application](Security)