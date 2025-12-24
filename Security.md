La sécurité constitue un axe central de la conception de l’application **ShipMate**, dans la mesure où la plateforme manipule des données sensibles telles que les informations personnelles des utilisateurs, les échanges entre expéditeurs et transporteurs, ainsi que des flux de paiement simulés. L’architecture de sécurité mise en place vise à garantir la confidentialité, l’intégrité et la disponibilité des données, tout en respectant les bonnes pratiques actuelles du développement d’applications web.

---

## Authentification et gestion des tokens

L’authentification des utilisateurs repose sur un mécanisme basé sur des **tokens**, largement utilisé dans les architectures modernes orientées API. Lorsqu’un utilisateur s’authentifie, un **access token** à durée de vie limitée est émis. Ce token est utilisé pour accéder aux ressources protégées de l’application et est transmis à chaque requête nécessitant une authentification.

Afin de renforcer la sécurité globale du système, l’access token possède volontairement une durée de validité courte. Cette approche permet de limiter l’impact potentiel d’un vol de token, puisqu’un token compromis devient rapidement inutilisable.

---

## Gestion des refresh tokens

En complément de l’access token, l’application utilise un **refresh token**, dont le rôle est de permettre le renouvellement de l’authentification sans imposer à l’utilisateur de se reconnecter systématiquement. Ce mécanisme contribue à maintenir un équilibre entre sécurité et confort d’utilisation.

Le refresh token est utilisé exclusivement pour obtenir un nouvel access token lorsque ce dernier arrive à expiration. Il n’est jamais employé pour accéder directement aux ressources de l’application, ce qui limite son exposition et réduit les risques en cas de compromission.

---

## Rotation des refresh tokens

Le système met en œuvre un principe de **rotation des refresh tokens** afin de renforcer la sécurité du mécanisme d’authentification. À chaque demande de renouvellement de l’access token, un nouveau refresh token est généré et l’ancien est automatiquement invalidé.

Cette stratégie permet de réduire significativement les risques liés aux attaques par rejeu (replay attacks) ou à l’utilisation frauduleuse d’un refresh token compromis. Ainsi, même si un refresh token venait à être intercepté, son exploitation serait limitée dans le temps et rapidement rendue impossible dès qu’un nouveau cycle de rafraîchissement est déclenché.

> *Cette partie pourra être complétée ultérieurement par un schéma synthétique illustrant le cycle de vie des access tokens et des refresh tokens.*
---

## Protection des identifiants et des données sensibles

Les mots de passe des utilisateurs ne sont jamais stockés en clair au sein de l’application. Ils sont systématiquement protégés à l’aide de l’algorithme de hachage **Argon2**, reconnu comme l’un des standards les plus robustes actuellement pour la protection des identifiants.

Argon2 est spécifiquement conçu pour résister aux attaques par force brute et par dictionnaire, notamment grâce à son caractère *memory-hard*, qui limite l’efficacité des attaques menées à l’aide de matériel spécialisé. Ce choix permet de renforcer significativement la sécurité des comptes utilisateurs, même en cas de compromission partielle de la base de données.

Cette approche s’inscrit dans une logique de **sécurité par conception**, en garantissant que les informations d’authentification restent inexploitables en dehors du contexte légitime de l’application.

---

## Gestion des droits et contrôle des accès

L’accès aux fonctionnalités de l’application est strictement contrôlé en fonction du rôle de l’utilisateur. Chaque action sensible est protégée par des règles d’autorisation empêchant tout accès non légitime. Un utilisateur ne peut interagir qu’avec ses propres ressources, tandis que certaines opérations sont réservées à des profils spécifiques, comme les administrateurs.

Cette séparation claire des droits permet de limiter les abus, d’éviter les escalades de privilèges et de renforcer la sécurité globale du système.


> *Un diagramme simplifié des rôles et des permissions pourra être intégré afin de faciliter la visualisation des droits associés à chaque profil utilisateur.*
---

## Sécurité des échanges et fonctionnalités temps réel

Les communications entre le client et le serveur s’effectuent exclusivement via des canaux sécurisés. Les fonctionnalités temps réel, telles que la messagerie et les notifications, respectent les mêmes règles d’authentification et d’autorisation que les API classiques. Chaque connexion est associée à un utilisateur authentifié, garantissant que seuls les participants légitimes peuvent accéder aux échanges.

---

## Sécurité des paiements et utilisation de Stripe

Le système de paiement de l’application s’appuie sur **Stripe**, utilisé **exclusivement en mode test** dans le cadre de ce projet. Aucun paiement réel n’est effectué et aucune donnée bancaire réelle n’est stockée ou traitée par l’application.

La gestion des informations sensibles liées aux paiements est entièrement déléguée à l’infrastructure sécurisée de Stripe, ce qui permet de respecter les standards de sécurité du domaine sans exposer l’application à des risques inutiles. Cette approche illustre la séparation des responsabilités entre la plateforme et un prestataire de paiement spécialisé.

---

## Approche globale et objectifs de sécurité

L’ensemble des mécanismes mis en place s’inscrit dans une démarche globale de **sécurité par conception**. Même si l’application reste un prototype, les choix réalisés reflètent des pratiques professionnelles adaptées à une application réelle. L’objectif n’est pas uniquement de protéger le système contre les attaques courantes, mais également de démontrer une compréhension approfondie des enjeux de sécurité propres aux applications web modernes.

---

> *Dans une version finalisée du projet, cette section pourra être enrichie par des éléments visuels complémentaires, tels que des schémas conceptuels ou des illustrations fonctionnelles, sans modifier les principes de sécurité décrits ci-dessus.*