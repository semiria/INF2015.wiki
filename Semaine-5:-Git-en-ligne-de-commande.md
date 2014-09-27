##Note
_Git Bash_ est déjà installé sur les postes des laboratoires de l'UQAM. Pour installer _Git Bash_ à la maison, [consultez les références](https://github.com/semiria/INF2015/wiki/Semaine-4:-Git-avec-NetBeans#r%C3%A9f%C3%A9rences).

##Objectifs
* Manipuler les commandes principales de Git à la console
* Manipuler un dépôt distant sur github

##Prérequis
* Git

##Exercices
Les exercices sont une reprise du [laboratoire précédant](https://github.com/semiria/INF2015/wiki/Semaine-4:-Git-avec-NetBeans). Le déroulement sera similaire, la seule différence étant que les actions (_clone_, _add_, _push_, etc.) seront exécutées en ligne de commande. 

###Configurer _Git_
_Git_ utilisera ces préférences pour les _log_. C'est ce que vous verrez apparaître lorsque vous consulterez les _logs_ sur _Github_ ou en ligne de commande.

1. Ouvrir _Git Bash_
1. Changer le nom utilisateur
    - ````git config --global user.name "[Nom]"````
1. Changer l'adresse courriel
    - ````git config --global user.email "[Adresse courriel]"````

###Créer un nouveau dépôt (instance 1)
1. Créer un nouveau dépôt distant sur [_Github_](http://github.com/)
1. Ouvrir NetBeans et créer un nouveau projet appelé instance1
1. Compiler et exécuter le projet
1. Ouvrir _Git Bash_
1. Rejoindre l'emplacement de la racine du nouveau projet
    - ````cd Documents/demo/inf2015/instance1````
1. Initialiser le projet _Git_
    - ````git init````
1. Ajouter le dépôt distant
    - ````git remote add origin https://github.com/semiria/semaine5.git````
1. Ajouter tous les fichiers du projet à l'exception des dossiers nbproject/private/, build/ et dist/
    - ````git add src/*````
    - ````git add build.xml````
    - ````git add manifest.mf````
    - ````git add nbproject/*.*````
1. Vérifier l'état de l'index et s'assurer que les dosssiers nbproject/private/, build/ et dist/ ne sont pas inclut dans ````Changes to be committed````
    ````
    Stephanies-MacBook-Air:instance1 mimac$ git status
    On branch master
    
    Initial commit
    
    Changes to be committed:
      (use "git rm --cached <file>..." to unstage)
    
    	new file:   build.xml
    	new file:   manifest.mf
    	new file:   nbproject/build-impl.xml
    	new file:   nbproject/genfiles.properties
    	new file:   nbproject/project.properties
    	new file:   nbproject/project.xml
    	new file:   src/instance1/Instance1.java
    
    Untracked files:
      (use "git add <file>..." to include in what will be committed)
    
    	build/
    	dist/
    	nbproject/private/
    ````
1. Faire le _commit_
    - ````git commit -m "Commit initial du projet"````
1. Pousser les modifications sur le dépôt distant
    - ````git push origin master````

###Ignorer des fichiers (instance 1)
1. Créer le fichier .gitignore à la racine du projet
    - ````touch .gitignore````
1. Ouvrir le fichier .gitignore
    - ````vim .gitignore````
1. Ajouter les fichiers à ignorer
    - Taper le caractère `i` pour passer en mode édition
    - Ajouter tous les fichiers et dossiers à ignorer (voir exemple d'un .gitignore plus bas)
    - Taper la touche `escape` pour sortir du mode édition
    - Taper `:wq` pour quitter le mode _VIM_ en sauvegardant les modifications
1. Ajouter le fichier .gitignore à l'index
1. Faire le _commit_
1. Pousser les modifications sur le dépôt distant

````
#Exemple .gitignore pour NetBeans
# NetBeans #
nbproject/private/
build/
dist/
````

###Importer un dépôt distant existant (instance 2)
1. Rejoindre l'emplacement où le projet sera cloner (bureau)
    - ````cd C:\Users\[ddXXXXXX]\Desktop\"````
1. Cloner le dépôt distant
    - Récupérer l'URL https du dépôt distant créé précédemment
    - ````git clone [URL] instance2```` _Noter que instance2 correspond au nom du répertoire dans lequel le projet sera cloné_
1. Dans NetBeans, créer un nouveau projet java en utilisant _Java Project with Existing Sources_ pour importer les sources qui ont été clonés à l'étape précédente

###Modifier le dépôt distant (instance 2)
1. Dans NetBeans, modifier la méthode _main_
1. En ligne de commande, rejoindre l'emplacement de l'instance 2
1. Ajouter le fichier modifié à l'index
1. Faire le _commit_
1. Pousser les modifications sur le dépôt distant
    - ````git push origin master````

###Mettre à jour le dépôt local (instance 1)
1. En ligne de commande, rejoindre l'emplacement de l'instance 1
1. Télécharger la dernière version du dépôt distant
    - ````git pull origin master```` 

###Modifier le _commit_ précédant (instance 1)
1. Dans NetBeans, modifier la méthode _main_
1. En ligne de commande, rejoindre l'emplacement de l'instance 1
1. Ajouter le fichier modifié à l'index
1. Faire le _commit_
1. Afficher les _logs_
    - ````git log````
    - Remarquer le dernier message de _commit_
    - Entrer ````q```` pour quitter les _logs_
1. Répéter les étapes 1 à 3
1. Faire le _commit amend_
    - ````git commit --amend -m "[Message]"````
1. Afficher les _logs_ et remarquer que le _commit_ de l'étape 2 a été changé pour le _commit_ de l'étape 5
1. Pousser les modifications sur le dépôt distant

###Régler un conflit de _merge_ (instance 2)
1. Dans NetBeans, modifier la méthode _main_ à la même ligne que l'exercice précédant
1. En ligne de commande, rejoindre l'emplacement de l'instance 2
1. Ajouter le fichier modifié à l'index
1. Faire le _commit_
1. Télécharger la dernière version du dépôt distant. _Git_ indiquera qu'il y a eu des conflits et qu'ils doivent être résolus
1. Obtenir la liste des fichiers en conflits
    - ````git status````
1. Ouvrir chacun des fichiers en conflits
1. Modifier le fichier de telle sorte que le conflit soit réglé
1. Sauvegarder
1. Ajouter le fichier modifié à l'index
1. Faire le _commit_
1. Pousser les modifications sur le dépôt distant

###Annuler un commit (_Revert_)
1. Identifier le SHA du commit à annuler (_Revert_). Le SHA peut être trouvé en faisant la commande git log, ou dans la liste des commits sur _gitHub_
1. En ligne de commande, rejoindre l'emplacement de l'instance 2
1. Faire la commande de revert
    - ````git revert [SHA]````
1. Des conflits peuvent survenir, il faudra les régler.
1. Pousser les modifications sur le dépôt distant

##Solutionnaire
Aucun solutionnaire ne sera fournit à la fin de cette démonstration.

##Références
* [Télécharger Git (Windows, Mac, Linux, Solaris)](http://git-scm.com/downloads)
* [Commandes utiles (Windows & Mac)](https://github.com/semiria/semaine2/wiki/Semaine-2#wiki-commandes-utiles) (Utiliser les commandes Mac/Linux pour Git Bash)
* [Références de la semaine précédente](https://github.com/semiria/semaine4/wiki/Semaine-4#wiki-r%C3%A9f%C3%A9rences)