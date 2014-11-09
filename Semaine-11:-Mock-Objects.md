##Objectifs
* Expérimenter l'injection de dépendance
* Expérimenter les mock objects

##Exercices
_ScoreBoard_ est un petit programme servant à enregistrer des scores dans un fichier.

La classe principale, PanneauScore, est responsable de savoir quel est le score actuel et délègue l'écriture du score à l'objet de type EcriveurPanneau.

**PanneauScore**

    public class PanneauScore {
    
        final private String EMPLACEMENT = "./";
        final private String NOM_FICHIER = "scoreboard.txt";
        final private String ENCODAGE = "utf-8";
    
        private int score = 0;
        private EcriveurPanneau panneau;
    
        public PanneauScore () throws UnsupportedEncodingException, FileNotFoundException {
            panneau = new EcriveurPanneau(EMPLACEMENT + NOM_FICHIER, ENCODAGE);
        }
    
        public void inscrireScore(int resultat) throws FileNotFoundException, IOException {
            this.score = this.score + resultat;
    
            panneau.ecrireDansFichier(Integer.toString(resultat));
        }
    
        public int getScore() {
            return score;
        }
    
    }

La classe EcriveurPanneau est responsable d'écrire le score dans un fichier déterminé par son appelant.

**EcriveurPanneau.java**

    
    public class EcriveurPanneau {
    
        Writer writer;
    
        public EcriveurPanneau (String fileName, String encoding) throws UnsupportedEncodingException, FileNotFoundException {
            writer = new BufferedWriter(new OutputStreamWriter(new FileOutputStream(fileName), encoding));
        }
    
        public void ecrireDansFichier (String message) throws UnsupportedEncodingException, FileNotFoundException, IOException {
            writer.write(message);
        }
    
        public void fermerPanneau () throws IOException {
            writer.close();
        }
    }

Et la classe PanneauScoreTest teste si PanneauScore enregistre les bons scores selon deux scénarios déterminés.

**PanneauScoreTest**

    public class PanneauScoreTest {
        int pointage = 5;
    
        //Quand nous commençons une partie
        //Lorsqu'on enregistre un premier pointage
        //Alors le panneau possède le nouveau pointage
        @Test
        public void testNouvellePartieQuandOnScoreAlorsLePointageAugmente() throws IOException, Throwable {
            PanneauScore leaderboard = new PanneauScore();
    
            leaderboard.inscrireScore(pointage);
    
            int nouveauPointage = leaderboard.getScore();
            assertEquals(pointage, nouveauPointage);
        }
    
        //Quand nous avons une partie commencée
        //Et qu'il y a déjà un score d'inscrit
        //Lorsqu'on enregistre un nouveau pointage
        //Alors le panneau possède le nouveau pointage
        @Test
        public void testPartieExistanteQuandOnScoreAlorsLePointageAugmente() throws IOException, Throwable {
            PanneauScore leaderboard = new PanneauScore();
            leaderboard.inscrireScore(pointage);
    
            leaderboard.inscrireScore(pointage);
    
            int nouveauPointage = leaderboard.getScore();
            assertEquals(pointage*2, nouveauPointage);
        }
    }


###Injection de dépendance
Nous remarquons que la classe PanneauScore créé elle-même un nouvel objet de type EcriveurPanneau, qui lui créé automatiquement un fichier sur le disque dur. Conséquemment, les tests vont créer un fichier sur le disque dur.

````
public PanneauScore () throws UnsupportedEncodingException, FileNotFoundException {
    panneau = new EcriveurPanneau(EMPLACEMENT + NOM_FICHIER, ENCODAGE);
}
````

Nous voulons éviter ce comportement. Les tests unitaires sur la classe PanneauScore devraient seulement se préoccuper de tester les responsabilités de la classe, c'est-à-dire si elle envoie le bon score ou non à l'objet EcriveurPanneau.

La première modification à faire sera d'extraire la création de l'objet EcriveurPanneau de la classe PanneauScore en passant l'objet en paramètre. 

````
public PanneauScore (EcriveurPanneau panneau) throws UnsupportedEncodingException, FileNotFoundException {
    this.panneau = panneau;
}
````

_D'autres modifications seront nécessaires afin de faire compiler le code. N'oubliez pas d'ajuster aussi les tests unitaires!_

Étant donné que la connaissance de l'emplacement et du nom du fichier de score est connu de la classe PanneauScore, nous devons modifier la classe EcriveurPanneau afin de permettre de pareamétriser l'emplacement de sauvegarde et le nom après la création de l'objet.

