# ChatBot

Chatbot de culture générale en Java, en ligne de commande.

## Lancer

Il faut un JDK. Depuis la racine du projet :

```sh
javac -encoding UTF-8 -d out src/*.java
java -cp out Chatbot
```

Le programme lit les fichiers `.txt` dans le dossier courant : il faut donc le lancer depuis la racine.

## Utilisation

- Pose une question, par exemple `Qui a inventé le téléphone ?`
- Relance avec une question courte comme `Quand ?` pour rester sur le même sujet.
- Si le chatbot répond `Je ne sais pas.`, tape `Je vais te l'apprendre.` puis la réponse. Elle est ajoutée à `reponses.txt` et `questions-reponses.txt`.
- `Au revoir.` pour quitter.
