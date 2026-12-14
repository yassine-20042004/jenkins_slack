# mon-projet-slack2

Petit projet Maven servant à démontrer :

- le déclenchement automatique d’un build Jenkins par un `git push` GitHub ;
- l’exposition de Jenkins via ngrok ;
- l’envoi d’une notification Slack à chaque build.

## Prérequis locaux

- JDK 17
- Maven 3.9+

## Commandes locales

```bash
mvn -B clean verify
mvn -B package
java -jar target/mon-projet-slack-1.0.0.jar
```
