##Objectifs
* Manipuler les commandes principales de Git avec NetBeans
* Manipuler un dépôt distant sur github

##Prérequis
* [Compte sur github.com](http://github.com/)
* Dépôt distant pour les exercices
* NetBeans 7.1

##Introduction
Sans contrôle de version, une méthode pour géré les changements est de se créer ses propres répertoires ou ses propres fichiers en laissant une trace de la date ou de la personne qui est responsable des changements.

````
projetSansCVS/
└── src
    └── org
        └── uqam
            └── sguilber
                ├── mathematiques
                │   ├── division.java
                │   ├── multiplication.java
                │   ├── somme.java
                │   └── soustraction.java
                ├── mongodb
                │   └── mongodbCommand.java
                ├── mssql
                │   └── mssqlCommand.java
                ├── mysql
                │   └── mysqlCommand.java
                ├── soumissionAssurance
                │   ├── moto.java
                │   ├── vehicule.java
                │   ├── vehiculeRecreatif.java
                │   └── voiture.java
````

Mais ce n'est pas bien long après le début du développement d'arriver à un point où nous ne savons plus où nous en sommes... 
````
projetSansCVS/
└── src
    └── org
        └── uqam
            └── sguilber
                ├── mathematiques
                │   ├── division.java
                │   ├── division_20140921-2.java
                │   ├── division_20140921.java
                │   ├── division_20140922.java
                │   ├── division_bak.java
                │   ├── multiplication-2.java
                │   ├── multiplication-fuuuu.java
                │   ├── multiplication.java
                │   ├── somme.java
                │   └── soustraction.java
                ├── mongodb
                │   └── mongodbCommand.java
                ├── mssql
                │   └── mssqlCommand.java
                ├── mysql
                │   └── mysqlCommand.java
                ├── soumissionAssurance
                │   ├── moto.java
                │   ├── moto_FINAL2.java
                │   ├── moto_final.java
                │   ├── moto_new.java
                │   ├── vehicule.java
                │   ├── vehiculeRecreatif.java
                │   └── voiture.java
                └── soumissionAssurance_pstlouis
                    ├── moto.java
                    ├── vehicule.java
                    ├── vehiculeRecreatif.java
                    └── voiture.java
````

##Exercices
L'ensemble de ces exercices permettront de simuler les actions les plus fréquentes lors de l'utilisation de _Git_ pendant le développement logiciel en équipe. Durant les exercices, deux instances du même dépôt distant seront créées et utilisées à différentes étapes pour mieux représenter la simulation. 
L'instance du projet sur lequel les exercices devront être faits sera indiquée dans le titre.

###Créer un nouveau dépôt (instance 1)
Pour cet exercice, le nouveau projet sera l'**instance 1**

1. Créer un nouveau dépôt distant sur github
1. Créer un nouveau projet dans NetBeans
1. Compiler et exécuter le projet
1. Initialiser le dépôt _Git_ sur le projet NetBeans
    - Clique-droit sur le projet à initialiser
    - Dans le sous-menu _Versioning_, sélectionner _Initialize Git Repository_
    - Vérifier que _Root path_ correspond à l'emplacement physique du projet NetBeans
    - Cliquer sur _Ok_
1. Faire le _Commit_
    - Clique-droit sur le projet
    - Dans le sous-menu _Git_, sélectionner _Commit..._
    - Entrer un message dans la boîte _Commit Message:_
    - Sélectionner les fichiers pour le _commit_ dans la section _Files to Commit:_ **Attention de pas inclure le dossier nbproject/private, sinon le prochain exercice ne pourra pas être complété**
    - Cliquer sur _Commit_
1. Pousser le dépôt local au dépôt distant
    - Clique-droit sur le projet
    - Dans le sous-menu _Git_, sélectionner _Remote_, puis _Push..._
    - Configurer le dépôt distant lors de la première utilisation
        - Sélectionner _Specify Git Repository Location_
        - _Remote Name_ : origin
        - Cocher _Persist Remote_
        - _Repository URL_ : Récupérer le lien HTTPS disponible à partir de votre dépôt distant sur github
        - _User_ & _Password_: Les accès de votre compte github
    - Cliquer sur _Next_
    - Sélectionner les branches de votre dépôt local qui seront utilisées pour le _Push_
    - Cliquer sur _Next_
    - Sélectionner les branches du dépôt distant qui seront mises à jour
    - _Finish_
1. Admirer votre nouveau projet sur github

###Ignorer des fichiers et répertoires
Pour éviter que des fichiers soient mis sous contrôle de version, nous pouvons indiquer à git d'ignorer certains fichiers ou dossiers. Par défaut, NetBeans ignore certains dossiers (_/dist_, _/build_), mais conserve _nbproject/private_ sous contrôle de version, ce qui pourrait être un enjeu lors du travail en équipe. Dans cet exercice, nous allons indiquer à _Git_ d'ignore le répertoire _nbproject/private_.

1. Dans la vue _Files_ de NetBeans, clique-droit sur le dossier _nbproject/private_
1. Dans le sous-menu _Git_, sélectionner _Ignore_ puis _Ignore_
1. Dans une fenêtre explorateur, remarquer la création d'un fichier .gitignore. Ce fichier indique à _Git_ les dossiers et fichiers à ignorer
1. Faire un _commit_ 
1. Pousser la modification sur le dépôt distant

###Importer un dépôt existant (instance 2)
Vous devrez importer le projet que vous avez créé lors de l'exercice précédant de manière à avoir deux copies distinctes du projet sur votre ordinateur. La copie nouvellement importée sera référée par le nom **instance 2** dans les exercices.

1. Dans le menu principal de NetBeans, sélectionner _Team_
1. Sélectionner _Remote_, puis _Clone..._
1. De la fenêtre _Remote Repository_
    - _Repository URL_ : Récupérer le lien HTTPS disponible à partir du dépôt distant sur github
    - _User_ & _Password_: Vos accès sur github
    - Cliquer sur _Next_
1. De la fenêtre _Remote branches_
    - Sélectionner la branche à importer dans le dépôt local
    - Cliquer sur _Next_
1. Configurer _Destination Directory_
    - _Parent Directory_ : Emplacement physique où importer le projet
    - _Clone Name_ : Nom du dossier qui contiendra le projet importé
    - _Checkout Branch_ : Branche à importer
    - _Remote Name_ : origin
    - Cliquer sur _Finish_
1. Une fenêtre s'ouvrira à la fin de l'importation pour inviter à créer un projet NetBeans à partir des sources importées. Refusez, et créer un nouveau projet en spécifiant "Java with existing sources"

###Modifier le dépôt distant (instance 2)
1. Modifier et sauvegarder un fichier de votre projet nouvellement configuré pour _Git_
1. Ajouter le fichier modifié à l'index (_add_)
1. Faire le _commit_
1. Pousser les modifications sur le dépôt distant
1. Admirer la contribution au projet sur github

###Mettre à jour un dépôt local (instance 1)
Pour finaliser la simulation du travail en équipe, vous devrez mettre à jour le dépôt local de votre **instance 1**. À la fin de cette simulation, les deux copies seront identiques sans avoir eu à écrire le code deux fois.

1. Importer la dernière version disponible sur le dépôt distant
    - Clique-droit sur le projet
    - Dans le sous-menu _Git_, sélectionner _Remote_, puis _Pull_
    - Sélectionner la bonne configuration _Git_
    - Cliquer sur _Next_
    - Sélectionner la branche master
    - Cliquer sur _Next_
    - Sélectionner la branche master
    - Cliquer sur _Finish_

###Modifier le _commit_ précédant (instance 1)

1. Clique-droit sur une classe du projet
    - Dans le sous-menu _Git_, cliquer sur _Show History_
    - Remarquer le message du _commit_ le plus récent...
    - Fermer la fenêtre
1. Modifier et sauvegarder la même classe dont vous avez consulté l'historique
1. Ajouter la classe modifiée à l'index (_add_)
1. Faire le _Commit_
    - Dans la fenêtre de dialogue, cocher _Amend Last Commit_
    - Entrer un nouveau message
    - Cliquer sur _Commit_
1. Répéter la première étape et remarquer que le message de _commit_ est différent
1. Pousser les modifications sur le dépôt distant
1. Sur _github_, remarquer que l'historique de _commit_ contient seulement votre dernier _commit_

###Régler un conflit de _merge_
Un conflit peut survenir entre autre lorsque les mêmes lignes d'un même fichier ont été modifiés dans deux dépôts locaux différents. À ce moment, il faudra régler le conflit avant de poursuivre le développement. Dans cet exercice, nous allons simuler un conflit et le régler.

1. Mettre à jour **instance 1** et **instance 2** avec le dépôt distant (_Pull_)
1. Modifier une ligne de l'**instance 1** dans une classe
1. Ajouter la classe modifiée à l'index (_add_)
1. Faire le _commit_
1. Pousser la modification sur le dépôt distant
1. Dans **instance 2**, modifier exactement la même ligne de la même classe
1. Ajouter la classe modifiée à l'index (_add_)
1. Faire le _commit_
1. Pousser la modification sur le dépôt distant
1. NetBeans indiquera qu'il y a un conflit, pour le régler, cliquer sur _Merge_
1. NetBeans indiquera que Git n'a pas réussi son merge, cliquer sur _Resolve_
1. Résoudre le conflit en sélectionnant les modifications du dépôt local ou du dépôt distant et confirmer le résultat
1. Une fois le conflit résolu, il faut ajouter les modifications à l'index (_add_) et faire le _commit_

###Revenir à un _commit_ précédant sur le dépôt distant (_Revert_)
Nous allons créer trois _commit_ insignifiants, pousser les changements sur le dépôt distant et revenir au premier _commit_ de la série. À ce point-ci des exercices, nous n'avons plus besoin de travailler avec une instance spécifique.

1. Ajouter une nouvelle méthode dans le projet
1. Ajouter la classe modifiée à l'index (_add_)
1. Faire le _commit_ et identifier le nombre du _commit_ dans le message (Commit 1, Commit 2, Commit 3...)
1. Répéter les étapes 1 à 3 encore 2 deux
1. Pousser la modification sur le dépôt distant
1. Dans le menu principal, cliquer sur _Team_, sélectionner _Revert/Recover..._ puis _Revert Commit_...
1. Dans la fenêtre _Revert Commit_, cliquer sur _Select_
1. Sélectionner le premier des 3 _commits_ (Commit 1)
1. Sélectionner _Commit Revert Changes_ pour automatiquer _commiter_ le _revert_
1. Pousser la modification sur le dépôt distant

##Solutionnaire
Aucun solutionnaire ne sera disponible à la fin de cette démonstration

##Références
* [Documentation officielle de git (anglais)](http://git-scm.com/documentation)
* [Livre Git Pro](http://git-scm.com/book/fr)
* [Documentation Git pour NetBeans (anglais)](https://netbeans.org/kb/docs/ide/git.html)
* [Git CheatSheet (français et anglais)](http://ndpsoftware.com/git-cheatsheet.html#loc=index;)
* [Configuration de NetBeans 7.1 pour utilisation avec github.com (Jacques Berger)](http://jberger.org/inf2015/material/github-netbeans.pdf)