# LesLog

# Challenge : Analyse des logs Apache

## Installation du serveur web

Apache a été installé sur la machine Linux et configuré pour enregistrer les accès et les erreurs.

Les fichiers de logs utilisés sont :

* `/var/log/apache2/access.log`
* `/var/log/apache2/error.log`
* 
![https://github.com/Shaukau/LesLog/blob/main/Capture%20d'%C3%A9cran%202026-05-30%20102532.png](https://github.com/Shaukau/LesLog/blob/main/Capture%20d'%C3%A9cran%202026-05-30%20102532.png)

## Génération de trafic

Des requêtes HTTP ont été générées à l'aide de la commande :

```bash
curl http://localhost
```

Une erreur 404 a également été provoquée :

```bash
curl http://localhost/page404
```

## Analyse des logs

### Requête réussie (HTTP 200)

Exemple trouvé dans `access.log` :

```text
127.0.0.1 - - [30/May/2026:10:14:55 +0200] "GET / HTTP/1.1" 200 1176 "-" "curl/8.14.1"
```

Le code HTTP 200 indique que la page a été trouvée et envoyée correctement au client.

### Erreur 404

Exemple trouvé dans `access.log` :

```text
127.0.0.1 - - [30/May/2026:10:17:59 +0200] "GET /page404 HTTP/1.1" 404 472 "-" "curl/8.14.1"
```

Le code HTTP 404 indique que la ressource demandée n'existe pas sur le serveur.

### Adresse IP la plus fréquente

L'adresse IP la plus présente dans les logs est :

```text
127.0.0.1
```

Cette adresse correspond à la machine locale qui a généré les requêtes avec `curl`.

## Structure d'un log Apache

Exemple :

```text
127.0.0.1 - - [30/May/2026:10:14:55 +0200] "GET / HTTP/1.1" 200 1176
```

Décomposition :

* `127.0.0.1` : adresse IP du client
* `30/May/2026:10:14:55 +0200` : date et heure de la requête
* `GET` : méthode HTTP utilisée
* `/` : ressource demandée
* `HTTP/1.1` : version du protocole HTTP
* `200` : code de réponse HTTP
* `1176` : taille de la réponse en octets

## Conclusion

Les logs Apache permettent de suivre l'activité du serveur web, d'identifier les requêtes réussies, les erreurs et les adresses IP des visiteurs. Ils constituent un outil essentiel pour le dépannage, la supervision et la sécurité d'un système.


Capture d'écrans a l'appuie 
