# Utilisation avancée de JSim Forest

## Changer les informations de base de données dans le logiciel
Si vous souhaitez adapter le logiciel à votre base de données il vous faudra récupérer le ce dépôt git, installer les dépendances _Maven_ puis modifier le fichier suivant.

`~/jsimforest/src/main/java/resources/config.properties`.

Entrez les informations que vous souhaitez dans la base de données, puis lancez la commande suivante dans un terminal.

```bash
mvn clean compile assembly:single
```

Vous pourrez alors lancer le fichier `*.jar` qui aura été buildé. Il se trouve dans le dossier `~/jsimforest/target`.