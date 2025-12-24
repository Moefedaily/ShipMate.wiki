L’organisation du développement du projet **ShipMate** repose sur une méthodologie structurée visant à garantir la clarté des tâches, la traçabilité des décisions et la progression cohérente du projet dans le temps. Cette organisation a été pensée afin de s’adapter à un projet mené de manière individuelle, tout en s’appuyant sur des pratiques professionnelles couramment utilisées dans le développement logiciel collaboratif.

L’objectif principal de cette organisation est de maintenir une vision claire de l’avancement du projet, de faciliter la gestion des priorités et d’assurer une séparation nette entre les phases de conception, de développement et de validation.

---

## Utilisation de GitHub comme outil central

GitHub constitue le point central de l’organisation du projet. Il est utilisé à la fois comme plateforme de gestion du code source, de suivi des tâches et de documentation.

Le dépôt GitHub centralise l’ensemble du projet, incluant le code backend, le code frontend ainsi que la documentation associée. Cette centralisation permet de garantir la cohérence globale du projet et de faciliter le suivi des évolutions.

Le Wiki GitHub est utilisé comme **référence documentaire principale**. Il regroupe l’ensemble des spécifications fonctionnelles, des choix techniques et des éléments d’architecture, et évolue progressivement en parallèle du développement.

---

## Gestion des tâches avec GitHub Issues

Les fonctionnalités et travaux à réaliser sont formalisés sous forme de **GitHub Issues**. Chaque issue correspond à une tâche clairement identifiée, pouvant représenter une fonctionnalité, une amélioration, une correction ou un travail de documentation.

Les issues sont rédigées de manière à décrire :

* l’objectif de la tâche,
* le périmètre fonctionnel concerné,
* les critères de complétion attendus.

Cette approche permet de découper le projet en unités de travail maîtrisables et d’assurer une traçabilité claire entre les besoins fonctionnels, les choix techniques et les développements réalisés.

>*Des captures d’écran illustrant l’organisation des issues et leur répartition pourront être ajoutées ultérieurement afin de visualiser la gestion des tâches.*

---

## Organisation par milestones et roadmap

Le projet est structuré autour de [**milestones**](Roadmap-Phases), chacune représentant une étape majeure du développement. Chaque milestone regroupe un ensemble cohérent d’issues correspondant à un objectif fonctionnel précis, par exemple l’authentification, la gestion des expéditions ou les fonctionnalités temps réel.

Cette organisation permet de définir une **roadmap claire**, facilitant la planification du travail et l’évaluation de l’avancement du projet. Les milestones servent également de repères pour valider progressivement les fonctionnalités clés de l’application.

>*Une illustration de la roadmap et des milestones pourra être intégrée afin de représenter visuellement les différentes phases du projet.*

---

## Stratégie de branches et gestion du code source

Le développement du projet s’appuie sur une stratégie de branches simple et structurée. La branche **main** représente la version stable du projet, correspondant à un état fonctionnel validé.

Une branche **dev** est utilisée comme branche d’intégration, dans laquelle sont regroupées les évolutions en cours de développement. Chaque nouvelle fonctionnalité ou correction est développée dans une **branche dédiée**, créée à partir de la branche dev et associée à une issue spécifique.

Cette organisation permet de :

* isoler les développements en cours,
* limiter les risques de régression,
* maintenir une branche principale stable.

Une fois le travail terminé et validé, la branche de fonctionnalité est fusionnée dans la branche dev, puis intégrée dans la branche main lorsque l’ensemble des fonctionnalités associées à un milestone est considéré comme stable.

>*Un schéma illustrant la stratégie de branches (main, dev, branches de fonctionnalités) pourra être ajouté afin de clarifier ce fonctionnement.*

---

## Traçabilité et suivi de l’avancement

Chaque évolution du projet est liée à une issue identifiée, ce qui permet de conserver une trace claire des décisions prises et des fonctionnalités implémentées. Cette traçabilité facilite la compréhension du projet, tant pour le suivi personnel que pour l’évaluation du travail réalisé.

Les commits sont réalisés de manière régulière et associés aux tâches correspondantes, assurant une continuité entre la planification, le développement et la documentation.