## Objectifs
Introduire les étudiants au refactoring avec NetBeans

## Exercices
Les exercices porteront sur le projet NetBeans [Refactor](https://github.com/semiria/Refactor). Les manipulations à effectuer sont indiquées en commentaire (notation **TODO**):

````
    void superType(){
        Professeur professeur = new Professeur();//TODO: Utiliser la classe parent
    }
````

Les diverses méthodes de refactoring offertes par NetBeans seront couvertes en laboratoire.

### Renommer
Pour renommer une classe, une méthode ou un package:
![Renommer](http://wiki.netbeans.org/wiki/images/1/18/Rename1_Refactoring.jpg). Voir les commentaires Renommer.

1. Sélectionner l'item désiré 
1. Accéder au menu contextuel (right click)
1. Sélectionner Refactor > Rename...
1. Inscrire le nouveau nom et cliquer sur Refactor

### Extraire une méthode 
1. Sélectionner les lignes des codes qui serviront à votre nouvelle méthode
1. Accéder au menu contextuel (right click)
1. Sélectionner Refactor > Introduce > Method...
1. Inscrire le nouveau nom et cliquer sur Refactor

### Déplacer une méthode d'une classe à une autre
1. Sélectionner la méthode
1. Accéder au menu contextuel
1. Sélectionner Refactor > Move...
1. Sélectionner le projet, le dossier, le package et la classe où la méthode sera déplacée et cliquer sur Refactor

## Solutionnaire
Le résultat des manipulations se trouve dans le dépôt distant [RefactoringCorrige](https://github.com/semiria/RefactorCorrige)
## Références
[Article sur le refactoring](http://wiki.netbeans.org/Refactoring) (anglais)