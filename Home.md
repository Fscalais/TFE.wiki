# Cahier des charges – Application de matchmaking pour jeux en ligne
## 1. Contexte et Objectifs
### Contexte
L’industrie du jeu en ligne est en pleine croissance, et les joueurs cherchent de plus en plus à former des équipes pour maximiser leur expérience de jeu et leur performance. Les outils de matchmaking actuels manquent souvent d’ergonomie ou sont externes aux jeux eux-mêmes. Mon projet propose une solution de matchmaking complétement personnalisable et facile d'utilisation pour aider les utilisateurs à trouver des partenaires de jeu en fonction de critères personnalisés (statistiques, niveau, rôle, etc.). L'intérêt étant de trouver des coéquipiers avant de lancer une partie pour profiter pleinement du jeu d'équipe. 

### Objectifs  
* Réaliser une étude préalable auprès de la communauté cible via un sondage pour identifier les critères essentiels du matchmaking.  

* Créer un site web capable de faire matchmaking pour les jeux en ligne.

* Permettre aux utilisateurs de trouver des partenaires de jeu en fonction de leurs préférences.

* Fournir une interface inspirée des réseaux sociaux pour renforcer l'aspect communautaire et encourager les interactions.

* Proposer un système d'évaluation de la fiabilité des joueurs (points de confiance donnés par la communauté).  
## 2. Fonctionnalités Principales
### 2.1 Système de Profil Utilisateur
Description : Permettre aux joueurs de créer et personnaliser leur profil, incluant leurs préférences de jeu, niveau de compétence, rôle, etc.  
Objectif : Faciliter le matchmaking en regroupant des joueurs aux compétences et intérêts similaires.
### 2.2 Recherche et Matchmaking
Description : Intégrer un système de matchmaking qui recommande des partenaires potentiels basés sur des critères tels que le niveau de compétence, le rang, et les préférences de jeu. Ce sera un matchmaking en temps-réel et basé sur des critères ou pas (aux choix).    
Objectif : Améliorer la précision du matchmaking et optimiser l’expérience des utilisateurs.
### 2.3 Statistiques de Jeu en Temps Réel
Description : Récupérer et afficher les statistiques des joueurs grâce à une intégration avec l’API officielle de Riot Games ou d’autres sources de données tierces (ex : Valorant Tracker). Les statistiques seront mises à jour toutes les heures.    
Objectif : Fournir aux utilisateurs des informations précises sur les performances potentielles de leurs partenaires de jeu.
### 2.4 Notifications et Invitations
Description : Notifier les utilisateurs lorsque de nouveaux partenaires sont trouvés ou lorsqu’ils reçoivent une invitation à rejoindre une partie.  
Objectif : Assurer une communication fluide et en temps réel pour une meilleure coordination des équipes.  
### 2.5 Système de confiance et chat intégré  

Description : Ajouter un système de points de confiance basé sur les évaluations des joueurs après une partie. Intégrer un chat interne pour échanger avec les coéquipiers potentiels.    
## 2.6 Ajout d'un Discord  
Description : Suite au match sur un matchmaking, un lien discord sera généré pour que les mêmes personnes du matchmaking puissent se rejoindre en vocale et en chat textuel, qui sera évidemment privé.  
Objectif : Assurer la communication entre les gens sans essayer de concurrencer Discord.
## 3. Technologies et Outils
Front-end
Technologie : React  
Description : Utilisation de React pour développer une interface utilisateur dynamique et interactive qui s’intègre bien avec les exigences visuelles modernes et ergonomiques.
Back-end
Technologie : Node.js avec Express.js  
Description : Mise en place d’une API pour gérer les fonctionnalités de matchmaking, de profil utilisateur, et de statistiques de jeu en temps réel.
Base de Données  
Technologie : MongoDB  
Description : MongoDB pour un stockage flexible et non structuré des profils utilisateur et des historiques de matchmaking.
Intégration API  
API : API officielle de Riot Games et/ou API Valorant Tracker  
Description : Récupération des statistiques et performances des joueurs pour enrichir l’expérience de matchmaking.  
API : API officielle de Discord et développement d'un BOT.  
Description : Un BOT et une utilisation de l'API Discord sera nécessaire pour pouvoir créer des chats automatiques et envoyer les liens sur le site.  
## 4. Architecture de l’Application
Front-end (React) : L’interface utilisateur sera conçue pour être fluide et responsive, inspirée des réseaux sociaux. Les composants incluront :

Un espace profil pour chaque joueur.
Un tableau de bord de matchmaking.
Une section pour les statistiques et les détails des partenaires potentiels.  
Un espace pour les équipes  
Un espace pour pouvoir organiser des rencontres d'équipe.  

Back-end (Node.js / Express.js) :

Les requêtes de matchmaking et les profils seront gérés par une API centralisée.
Les données de matchmaking et les statistiques des joueurs seront récupérées dynamiquement.
Base de Données (MongoDB) :

Les informations des utilisateurs (profils, historique de matchmaking) seront stockées de manière sécurisée et optimisée pour un accès rapide.
## 5. Modalités de Livraison
Phases du Projet  
Phase 1 : Étude de Faisabilité – Analyse des jeux compatibles, tests d’API, et étude de l’interface overlay.  
Phase 2 : Développement Front-end et Back-end – Création de l'interface utilisateur et des services backend pour gérer le matchmaking.  
Phase 3 : Intégration des Statistiques de Jeu – Liaison avec les API de statistiques pour enrichir les profils.  
Phase 4 : Tests et Déploiement – Tests d’utilisabilité et correction des bugs, avant le déploiement final.  
Livrables  
Prototype fonctionnel : Matchmaking fonctionnel
Documentation : Explication des choix technologiques, guide d'installation, et manuel utilisateur.  
Rapport final : Rapport complet détaillant les étapes, les résultats, et les potentielles améliorations.  
## 6. Contraintes et Limitations
Disponibilité des API : La récupération des données de performance dépend de l'accès aux API de jeu (Riot Games, Valorant Tracker, etc.).   
Confidentialité des Données : La gestion des données utilisateur devra respecter les standards de sécurité et de confidentialité.  
## 7. Conclusion
Ce projet vise à créer une application de matchmaking pour les joueurs en ligne, offrant une expérience utilisateur fluide et communautaire, et facilitant la recherche de partenaires de jeu. L’intégration des statistiques en temps réel enrichira la précision des recommandations et optimisera la création d’équipes équilibrées.
