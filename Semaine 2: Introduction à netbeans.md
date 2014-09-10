#Introduction à Netbeans

## Objectifs
* Apprendre le fonctionnement de Netbeans
* Ajouter un .jar dans un projet java

## Exercices
### Créer un projet java
1. Ouvrir l'application Netbeans
1. Sélectionner _File_ -> _New Project..._
    1. _Categories_: Java, _Projects_: Java Application
    1. _Project Name_: Nom de votre projet
    1. _Project Location_: Emplacement où votre projet java sera sauvegardé
    1. _Project Folder_: Emplacement où vos fichiers relatifs au projet Netbeans seront sauvegardés
    1. _Create main class_: Nom de la classe qui contiendra la méthode main. Laissez-le coché avec sa valeur par défaut.
1. Créer un nouveau _package_ 
1. Créer une nouvelle classe dans le _package_
1. Créer une nouvelle méthode publique dans la classe
1. Modifier la méthode main afin d'utiliser la nouvelle méthode
1. Tester la modification en appuyant sur le bouton _Run_
1. Compiler le projet en appuyant sur _Build_

### Ouvrir un projet Netbeans existant
1. [Télécharger les fichiers sources](https://github.com/semiria/DemoInclusionLibrairie/archive/master.zip)
1. Décompresser l'archive
1. Dans l'application Netbeans, sélectionner _File_ -> _Open Project..._
1. Indiquer l'emplacement où vous avez décompressé les fichiers sources et choisir le projet DemoInclusionLibrairie
1. Cliquer sur _Open Project_
1. Cliquer sur le bouton _Run_

**Résultat attendus**
````
5 + 1000000 = 
5 - 7 = 
````

### Ajouter une librairie externe à un projet java

Vous devrez inclure votre projet java de l'exercice **Créer un projet java** dans le projet **DemoInclusionLibrairie**

1. Cliquer du bouton droit sur le projet DemoInclusionLibrairie, puis _Properties_
1. Sélectionner _Libraries_ dans le menu de gauche
1. Cliquer sur _Add JAR/Folder_
1. Sélectionner le fichier jar créé lors du premier exercice, puis OK
1. Modifier la méthode main pour utiliser une méthode de la librairie
1. Tester l'application

### Exécuter un fichier compilé en ligne de commande
2. Ouvrir le terminal ou le _command prompt_
3. Rejoindre l'emplacement du fichier jar, par défaut dans le dossier dist de votre projet
4. Entrer la commande suivante `java -jar DemoInclusionLibrairie.jar`

## Références
### Documentation
* [http://netbeans.developpez.com/faq/](http://netbeans.developpez.com/faq/)
* [https://netbeans.org/kb/docs/java/quickstart.html](https://netbeans.org/kb/docs/java/quickstart.html) (anglais)