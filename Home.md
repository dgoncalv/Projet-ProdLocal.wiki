**IUT La Rochelle**   
**Département Informatique**   
**2020-2021**   
**AppModules**

# Introduction

Suite à la demande du Directeur des Études du Département informatique de l’Institut Universitaire de Technologie de La Rochelle, Monsieur Sylvain Marchand, nous allons réaliser une application web afin de permettre à tous les enseignants de l'IUT ainsi qu'à notre client, une meilleure visualisation de l’organisation des modules.

En effet, la gestion des modules était fastidieuse du fait d’une visualisation difficile à cause de l’outil utilisé pour transcrire cette dernière, le DDE disposait de fichiers .csv. Ces fichiers sont des fichiers informatiques de type tableur, dont les valeurs sont organisées et séparées selon un schéma précis.

Cette application permettra aussi aux responsables de modules de gérer leurs modules en partenariat avec la direction des études.

# I - Etat du produit

Le développement du produit a commencé en 2018 et a été conduit par une équipe de cinq étudiants en deuxième année de DUT Informatique.

A l’issue de leur développement, l’application web permet bien la visualisation de la maquette d’enseignement. Elle affiche dans sa page d’accueil, l’organisation des modules du premier semestre sous forme d’un tableau. La navigation entre chaque semestre peut se faire grâce à une liste déroulante se trouvant au-dessus du tableau. De cette page d’accueil, l’utilisateur peut accéder à une fiche module en sélectionnant le module souhaité dans le tableau. Il peut aussi y accéder directement en tapant correctement le sigle de l’intitulé du module souhaité dans la barre de recherche située en haut à droite. Une fois sur la fiche d’un module, si l'utilisateur souhaite consulter un autre module, il doit répéter les étapes mentionnées précédemment et donc, il doit d’abord retourner à la page d’accueil. Et pour cela, il doit sélectionner dans la barre de menu soit “AppModule”, soit “Accueil”.

La barre de menu propose deux fonctionnalités. La première “Importer CSV” ne permet pas véritablement l’importation de fichier csv, elle ne fait que peupler la base de données à partir de fichiers csv se trouvant dans le code. La deuxième fonctionnalité permet à l’utilisateur d’exporter les données de l’organisation des modules dans un fichier excel. A noter que cette fonctionnalité a été pointée non nécessaire par le client. 

Il est important de savoir que le déploiement de l’application a été impossible pour le client. En effet, l’équipe n’a pas pris en compte la version des outils dont le directeur des études du département informatique dispose. Nous avons aussi rencontré des complications dans le déploiement. Le guide établi n’a pas été d’une grande aide et l’intervention du tuteur a été nécessaire.

# II - Périmètre du projet
La demande du client peut être divisée en plusieurs objectifs principaux:

- Permettre à l’ensemble du personnel enseignant de visualiser tous les modules avec le nombre d’heures attribuées, par semestre (Vue Direction) et qui ressemble au fichier.CSV “Organisation Modules”. 

- Permettre aux enseignants responsables de gérer leurs modules en attribuant des créneaux aux enseignants et intervenants extérieurs pouvant effectuer des cours pour leur module.

- Permettre à la direction des études de gérer toute la maquette d'enseignement

Ce projet fait l'objet de plusieurs enjeux au sein du département informatique :
 
- Réduire le temps de travail du DDE et des autres enseignants pour l’attribution des créneaux horaires afin qu' ils puissent se concentrer sur d’autres tâches hors périmètre du projet. 

- Améliorer les relations entre DDE et enseignants en proposant une application qui permet à chacun de visualiser le nombre d'heures de cours de chaque enseignant et de s’adapter si nécessaire. 

[Fiche de présentation du projet AppModule](https://moodle.univ-lr.fr/2020/pluginfile.php/162893/mod_folder/content/0/09-IUTLR-INFO-Projet-Tut-2020-2021-IUTLR-AppModules.pdf?forcedownload=1)

# III - Gestion de projet

## A - Présentation de l’équipe

| Membre                | Rôle                  | Responsabilité          | Mail                         |
| --------------------- | --------------------- | ----------------------- |------------------------------|
| Goncalves Denis       | Développeur           |                         |dgoncalv@etudiant.univ-lr.fr  |
| Lebreton Maxime       | Développeur           | Chef de projet          |mlebre03@etudiant.univ-lr.fr  |
| Lebrun Lucia          | Développeur           |                         |llebrun@etudiant.univ-lr.fr   |
| Pan Sophie            | Développeur           |                         |span@etudiant.univ-lr.fr      |

## B - Méthodologie de projet

### 1 - Méthodologie agile : Scrum

Pour ce projet, nous avons décidé d'appliquer une méthodologie agile, plus précisément la méthodologie Scrum. Cette méthode nous permettra de livrer au client, un produit viable et opérationnel régulièrement, donnant ainsi la possibilité de recueillir ses différents feedbacks. Le traitement de ces derniers permettra ainsi de satisfaire au mieux le client.

Une livraison régulière du produit s'explique par le fait que Scrum s'appuie sur un découpage de projet en Sprints. Un Sprint est une itération pendant laquelle une version terminée et utilisable du produit est réalisée.

A l'issue d'un Sprint, un bilan sur ce dernier est effectué avec la présence du client et éventuellement, des utilisateurs. On parle de revue de Sprint. Lors de ce type de réunion, nous présentons les fonctionnalités terminées et où nous recueillons les feedbacks du client et des utilisateurs.

Cette méthodologie présente aussi un grand avantage pour nous, l'équipe de développement. En effet, nous permet d'améliorer en continu notre processus de développement, par le biais de réunions de rétrospectives.

### 2 - Management visuel

En accompagnement de la méthodologie Scrum, nous mettons aussi en place un management visuel. Ce dernier a pour objectifs de fluidifier la communication entre les membres de l'équipes ainsi qu'avec les parties prenantes, stimuler la créativité de l'équipe pour générer plus d'idées et accélérer le traitement des informations.

Toujours dans la logique Scrum, un [Product Vision Board](https://forge.iut-larochelle.fr/llebrun/2020-2021-info2-pts-konji_kondo/-/wikis/Cahier-des-Charges/Cahier-des-Charges-%231#1-product-vision-board) est établi pour faire émerger les besoins du client. Nous mettrons aussi en place le Product Backlog sous forme de [Story Mapping](https://forge.iut-larochelle.fr/llebrun/2020-2021-info2-pts-konji_kondo/-/wikis/Cahier-des-Charges/Cahier-des-Charges-%231#3-story-mapping), une technique pour organiser et prioriser les exigences du client et/ou des utilisateurs. Le management visuel présente aussi une grande aide dans l'étude d'une fonctionnalité. Le développeur en charge de concevoir cette dernière aura, à l'issue de l'étude, une compréhension claire du besoin de l'utilisateur.

Dans l'objectif de visualiser de manière claire l’ensemble de la chaîne de production et l’avancement des tâches, nous avons appliqué le tableau de la méthode Kanban dans lequel nous avons identifié les processus de développement qui suit :

| Etape | Règles de passage |
| ------ | ------ |
| US prête pour l’étude | L'US a été suffisamment découpée en sous tâche, elle possède une valeur de vélocité établie et est acceptée par tout le monde comme pertinente pour l'itération à venir. |
| En étude | L'US est claire pour tous grâce à l'élaboration d'un _Example Mapping_ par US, accompagné de maquettes. Celui qui est en charge saura exactement ce qu'il a à faire une fois les _Example Mapping_ réalisés, il connait les adhérences. On y étudie aussi les critères d'acceptations ainsi que la définition du terminé fonctionnelle. | 
| En conception | Les vues, routes et les schémas de base de données pour les annotations ORM ont été décidés à l'avance. Des modèles de conception tel qu'un diagramme de classe a été mis en place. On a étudié une définition du terminé technique. |
| En fabrication | L'US peut être programmée. Si une modification est à apporter au vue des éléments déterminés précédemment, il faut voir avec les autres membres de l'équipe pour sa validation ou non. <br/> On respecte les règles de [bonnes pratiques de codages] que l’équipe s’est donnée (en matière de nom de variables, de commentaires, de découplage du domaine etc...). |
| En mise en place de test | Les tests créés sont réfléchis, clairs et pertinents concernant le travail réalisé et permettent de vérifier que tout marche. <br/> Des tests sur les routes doivent être systématiquement effectués pour chaque nouvelle page créée et pour chaque fonction créée dans un repository. Le développeur doit aussi s'assurer que les données soient bien retransmises sur la page associée. |
| A qualifier | L'US est testée par un membre de l'équipe autre que celui qui l'a développé. Ce dernier observe aussi si l'US fonctionne selon les spécifications initiales en suivant les scénarios précisés lors de l'étude et qu'elle soit déployable et présentable pour la prochaine revue. |
| Prête pour la livraison | L'US respecte la définition du terminé établie lors de l'étude et de la conception |

## C - Outils de suivi de projet

### 1 - Outils de communications

| Outil   | Objectifs d’utilisation        | Modalités d’usage              |
| ------- | ------------------------------ | ------------------------------ |
| Discord | Partage des informations et organisation des tâches | Channels textuels et vocaux dédiés pour le partage des documents et pour la communication entre les membres de l’équipe |
| Mail    | Communication entre chef de projet, tuteur et client pour obtenir des informations ou bien, organiser une réunion | Sous la responsabilité du chef de projet |

### 2 - Stockage partage de documents et travail collaboratif

| Outil  | Objectifs d’utilisation   | Modalités d’usage             | Lien    |
| ------ | ------------------------- | ----------------------------- | ------- |
| Wiki   | Partager les documents liés au projets (rétrospectives, cahier des charges,..) | Ne pas éparpiller les documents en les stockant avec des noms cohérents | [Accéder](https://forge.iut-larochelle.fr/llebrun/2020-2021-info2-pts-konji_kondo/-/wikis) |
| Gitlab | Travailler en collaboration avec d’autres membres de l’équipe sur le même projet/code | Une branche doit être créée pour chaque début de tâche celle-ci doit être de préférence marquée comme suis: #US_nom_de_la_branche. Une fois toutes les fonctionnalités ajoutées celles-ci peuvent-être merge tout en vérifiant au préalable que la branche soit synchronisée avec la branche master avec un `git pull origin master`. | [Accéder](https://forge.iut-larochelle.fr/llebrun/2020-2021-info2-pts-konji_kondo/) |

### 3 - Pilotage suivi/avancement projet

| Outil  | Objectifs d’utilisation | Modalités d’usage | Lien   |
| ------ | ----------------------- | ----------------- | ------ |
| Miro   | Management visuel permettant de piloter le projet, dynamiser l'équipe de développement et bien sûr, manager le projet | Faciliter la transmission d’informations en évitant au maximum la surinformation et en mettant le moins de texte possible. Ce dernier doit être court et seulement renforcer l’information portée | [Accéder](https://miro.com/app/board/o9J_lfP86tI=/) |
| Trello | Permet de fixer les rôles et objectifs de chacun dans un temps donné. | Appliquer la méthode kanban | [Accéder](https://trello.com/b/tOpyihn0/pts3) |

## D - Répartition du travail

Dans la logique d'une méthodologie Scrum, le projet est découpé en sous-projet dans lequel l'équipe développe et livre un produit viable et opérationnel. La répartition du travail entre membre se fait donc pendant la préparation d'un Sprint. Chaque membre de l'équipe choisi une ou plusieurs User Story à embarquer dans l'itération. Il devra donc être en charge de les développer.

## E - Planning

| Semaines | Objectifs                                                        |
| :------: | ---------------------------------------------------------------- |
| S40      | Constitution des équipes et début de la réalisation du cahier des charges |
| S40 - S3 | a. Rédaction du cahier des charges <br/> b. Analyse et conception <br/> c. Suivi du projet par des réunions du comité de pilotage |
| S3       | Soutenance et livraison intermédiaires                           |
| S4 - S14 | a. Prototypage <br/> b. Formation des utilisateurs/clients <br/> c. Suivi du projet par des réunions sous forme de revue de sprint |
| S15      | Soutenance et livraison finale                                   |

# IV - Réalisation du produit

## A - Préparation

### 1 - Product Vision Board

Le Product Vision Board est une étude d'opportunités qui fait émerger les besoins et objectifs. Son élaboration par tous les membres de l'équipe permet d'aligner la vision et la direction de chacun sur le produit. Ainsi, le développeur saura être autonome tout en délivrant un travail cohérent avec celui des autres.

![product_vision_board](./ressources/Vision.PNG)

### 2 - Persona

Un persona désigne un utilisateur de référence représentant un groupe cible déterminé lors de l'élaboration d'un [Product Vision Board](https://forge.iut-larochelle.fr/llebrun/2020-2021-info2-pts-konji_kondo/-/wikis/Cahier-des-Charges/Cahier-des-Charges-%231#1-product-vision-board). On identifie donc 4 personas.

![PersonaDDE](./ressources/DDE.PNG)

![PersonaRespModule](./ressources/Responsable.PNG)

![PersonaEnseignant](./ressources/Enseignant.PNG)

![PersonaEtudiant](./ressources/Etudiant.PNG)

### 3 - Story Mapping

Un Product Backlog est un référentiel regroupant l’ensemble des besoins/exigences ou des livrables à réaliser. Il assure une compréhension partagée par tous pour ce qu’il faut produire et l’ordre dans lequel l'on produit.

Un Product Backlog peut être formalisé sous forme de Story Mapping qui est une technique pour organiser et prioriser les exigences. L'identification des éléments permettent à l'équipe de mieux comprendre les attentes de chacun
Les discussions permettent de mieux comprendre les attentes.

#### Directeur des Etudes de Départements

![StoryMappingDDE](./ressources/USDDE.PNG)

#### Responsable de module

![StoryMappingRespModule](./ressources/USResponsable.PNG)

#### Enseignant/Intervenant

![StoryMappingEnseignant](./ressources/USEnseignant.PNG)

## B - Etude

### 1 - Release 1

![Release1](./ressources/iteration1.PNG)

## C - Conception

### Diagramme de conception

![UMLconception](./ressources/Conception.PNG)

