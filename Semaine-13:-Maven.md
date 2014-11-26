##Objectifs
* Manipuler Maven
* Gérer les dépendances d'un projet avec Maven
* Convertir un projet existant pour utiliser Maven

##Prérequis
* Maven 3
* NetBeans 8.0
* Git

##Exercices

###Convertir _JSON_ en projet Maven
Les noms et emplacements des répertoires font partis des standards de Maven. Dans le cadre de ce laboratoire, nous changerons l'emplacement des répertoires des fichiers sources pour correspondre aux standards et nous conserverons cette conversion sous contrôle de version.

Afin d'éviter les conflits de détection avec NetBeans, il est important de fermer le projet, puis de fermer l'application avant de commencer la conversion.

1. Cloner la dernière version du projet [_JSON_](https://github.com/semiria/JSON)
1. Pointer vers la branche "correction"
1. Créer un nouveau fichier pom.xml à la racine du projet

    ````
    ├── README.md
    ├── pom.xml
    ├── build
    │   └── classes
    │       └── json
    │           ├── FileReader.class
    │           └── JSON.class
    ├── build.xml
    ├── json
    │   ├── jours.json
    │   ├── oeuvres.json
    │   └── personnages.json
    ├── lib
    │   ├── commons-beanutils-1.8.0.jar
    │   ├── commons-collections-3.2.1.jar
    │   ├── commons-io-2.4.jar
    │   ├── commons-lang-2.5.jar
    │   ├── commons-logging-1.1.1.jar
    │   ├── ezmorph-1.0.6.jar
    │   └── json-lib-2.4-jdk15.jar
    ├── manifest.mf
    ├── nbproject
    │   ├── build-impl.xml
    │   ├── genfiles.properties
    │   ├── private
    │   │   ├── config.properties
    │   │   ├── private.properties
    │   │   └── private.xml
    │   ├── project.properties
    │   └── project.xml
    └── src
        └── json
            ├── FileReader.java
            └── JSON.java
    ````

1. Éditer le fichier pom.xml pour y inclure ce code en modifiant le groupId, artifactId, et name pour refléter le projet JSON.

    ````
    <project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
      <modelVersion>4.0.0</modelVersion>
    
      <groupId>com.mycompany.app</groupId>
      <artifactId>my-app</artifactId>
      <version>1.0-SNAPSHOT</version>
      <packaging>jar</packaging>
    
      <name>Maven Quick Start Archetype</name>
      <url>http://maven.apache.org</url>
    </project>
    ````

1. Restructurer le projet pour respecter les standards Maven
    1. Dans le répertoire _src_ du projet, créer des nouveaux répertoires _main/java_ et _/test/java_ 

    ````
    └── src
        ├── json
        │   ├── FileReader.java
        │   └── JSON.java
        ├── main
        │   └── java
        └── test
            └── java
    ````

    1. Déplacer les packages de code dans le nouveau répertoire _src/main/java_. *Si vous utilisez git à la ligne de commande, vous remarquerez que `git log src/main/java/json/JSON.java` retournera les commits seulement depuis le déplacement du fichier. Pour obtenir les logs précédants, utilisez l'option `--follow`, c'est-à-dire `git log src/main/java/json/JSON.java`*

    ````
    └── src
        ├── main
        │   └── java
        │       └── json
        │           ├── FileReader.java
        │           └── JSON.java
        └── test
            └── java
    ````

1. Supprimer les fichiers et répertoires propres à Ant
    1. nbproject/
    1. build.xml
    1. dist *
    1. build *
    1. * Les répertoires dist et build sont à retirer si vous avez compilé et exécuter le projet au préalable. Le projet JSON de base, tel que versionné actuellement, ne possède pas ces répertoires.
1. Ouvrir le projet dans NetBeans (Open project). Vous remarquerez que l'icône du projet sera changée.

Procéder de cette façon permettra de conserver l'historique de la conversion ainsi que tous les autres _commits_ précédents. C'est la façon recommandée de faire, mais il est probable qu'elle ne s'applique pas à tous les projets. Il est possible de configurer le pom.xml afin de conserver l'emplacement des répertoires actuels, mais il est déconseillé de faire ainsi puisque c'est contre les standards.

###Ajouter les librairies json-lib, commons.io.IOUtils et junit 4
Vous remarquerez que le projet ne compile pas puisque les librairies nécessaires n'ont pas été inclut dans le projet. Il existe plusieurs méthodes pour installer des dépendances.

####Modifier le fichier pom.xml pour inclure la librairie json-lib 2.4
1. Rechercher le plugin json-lib sur [mvnrepository](http://mvnrepository.com/) et choisir la version 2.4
1. Copier la node _dependancy_ de Maven
1. Ouvrir le fichier pom.xml et ajouter une node `<dependencies></dependencies>`
1. Coller la node que vous avez copier plus tôt à l'intérieur de la node _dependencies_
1. Ajouter la node `<classifier>jdk15</classifier>` à votre dépendance (valide pour json-lib seulement)

_Notez que si vous passez par NetBeans pour ajouter la librairie json-lib, NetBeans ajoutera automatiquement la node classifier. Par contre, la version sera jdk13, qui n'est pas adéquate pour l'exercice._

####Utiliser l'aide de NetBans pour ajouter la librairie commons.io.IOUtils
Il manque la librairie commons.io.IOUtils nécessaire à la classe FileReader. 

1. Rendez-vous à la classe FileReader
1. Cliquez sur l'icône d'aide NetBeans (la petite ampoule à gauche de la fenêtre de code)
1. Cliquez sur _Search Depency at Maven Repository for org.apache.commons.io.IOUtils_
1. Sélectionnez la librairie commons-io: commons-io et cliquez sur _Add_
1. Remarquez que NetBeans a automatiquement modifié fichier pom.xml en incluant la nouvelle librairie.
1. Compilez et exécutez le projet.

####Faire une recherche dans le Maven Repository à partir de NetBeans
1. Dans la vue _Projects_, faites un clique-droit sur le répertoire `Dependancies`
1. Cliquez sur _Add Dependancy_
1. Dans le champs _Query_, faites une recherche pour JUnit4
1. Choisissez la librairie junit: junit, la version 4.11, et cliquez sur Add

##Solutionnaire
[Branche Maven du projet JSON](https://github.com/semiria/JSON/tree/maven)

##Références
* [Screencast illustrant la conversion d'un projet NetBeans vers un projet Maven](http://moka.labunix.uqam.ca/~berger_j/TraductionProjetNetBeansVersMaven.mov)
* [Screencast illustrant comment calculer la couverture de tests d'un projet Maven avec Cobertura](http://moka.labunix.uqam.ca/~berger_j/CouvertureDeTestsAvecMavenEtCobertura.mov)
* Structure d’un projet Maven: ![Structure d'un projet Maven](http://upload.wikimedia.org/wikipedia/commons/thumb/c/cf/Maven_CoC.svg/220px-Maven_CoC.svg.png)
* Structure d’un fichier pom.xml (tiré de [_Maven in 5 minutes_](http://maven.apache.org/guides/getting-started/maven-in-five-minutes.html)):  
    
    ````
    <project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
      <modelVersion>4.0.0</modelVersion>
    
      <groupId>com.mycompany.app</groupId>
      <artifactId>my-app</artifactId>
      <version>1.0-SNAPSHOT</version>
      <packaging>jar</packaging>
    
      <name>Maven Quick Start Archetype</name>
      <url>http://maven.apache.org</url>
    </project>
    ````
* Cobertura:

    ````
    <dependency>
        <groupId>net.sourceforge.cobertura</groupId>
        <artifactId>cobertura</artifactId>
        <version>2.0.3</version>
    </dependency>
    ....
    <reporting>
        <plugins>
            <plugin>
                <groupId>org.codehaus.mojo</groupId>
                <artifactId>cobertura-maven-plugin</artifactId>
                <version>2.6</version>
                <configuration>
                    <format>html</format>
                </configuration>
            </plugin>
        </plugins>
    </reporting>
    ````

* [Article Apache Maven Wikipedia](http://en.wikipedia.org/wiki/Apache_Maven)
* [Documentation sur le pom](http://www.tutorialspoint.com/maven/maven_pom.htm)
* [Maven Repository](http://mvnrepository.com/)
* [Installer Maven](http://maven.apache.org/guides/getting-started/maven-in-five-minutes.html)